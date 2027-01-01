# Module 17: Is everything from yesterday up?

> **Ticket LF-117** · from: the internal auditor
> "Before we start: is everything from yesterday up? Show me, do not tell me."
> **Done when:** all containers and what they depend on are up, and your smoke test passes (Exercises 1 and 2).

**Time:** 0.5 hours · **Day 5, session 1** · Today you are the operations team. The guides say less; the fixes are folded away. Try first.

## Where you are

The whole portal as it will stand at the end of the week. **Amber** is what you work on in this module, blue is there already, grey comes later.

```mermaid
%%{init: {"flowchart": {"htmlLabels": false}, "themeVariables": {"fontFamily": "arial"}}}%%
flowchart LR
  B([Browser])
  PX["portal-proxy<br/>container<br/>· port 443"]
  T1["portal1<br/>container"]
  T2["portal2<br/>container"]
  LDAP[("portal-ldap<br/>directory")]
  DB[("Oracle<br/>database")]
  MQ[["ActiveMQ<br/>broker"]]
  W["payroll's<br/>worker"]
  B --> PX
  PX --> T1
  PX --> T2
  T1 --> LDAP
  T1 --> DB
  T1 --> MQ
  T2 --> DB
  MQ --> W
  class PX,T1,T2,LDAP today
  class DB,MQ,W there
  class B later
  classDef today fill:#FEF3C7,stroke:#F59E0B,color:#1B1444
  classDef there fill:#E0E7FF,stroke:#4F46E5,color:#1B1444
  classDef later fill:#F8FAFC,stroke:#CBD5E1,color:#94A3B8,stroke-dasharray:4
  classDef bad fill:#FEE2E2,stroke:#DC2626,color:#1B1444
  classDef good fill:#DCFCE7,stroke:#16A34A,color:#1B1444
```

*In words: everything of the portal that is yours runs in four containers now. This morning's question is whether they all came back after a night with the machine off, and how you prove it.*


## Your route

```mermaid
%%{init: {"flowchart": {"htmlLabels": false}, "themeVariables": {"fontFamily": "arial"}}}%%
flowchart LR
  E1["1 · What<br/>came back,<br/>and why"] --> E2["2 · A smoke test<br/>(then a<br/>colleague<br/>tidies up)"]
  class E1 there
  class E2 bad
  classDef today fill:#FEF3C7,stroke:#F59E0B,color:#1B1444
  classDef there fill:#E0E7FF,stroke:#4F46E5,color:#1B1444
  classDef later fill:#F8FAFC,stroke:#CBD5E1,color:#94A3B8,stroke-dasharray:4
  classDef bad fill:#FEE2E2,stroke:#DC2626,color:#1B1444
  classDef good fill:#DCFCE7,stroke:#16A34A,color:#1B1444
```


The red step is where something breaks on purpose.

Where you see **Predict first**, say your answer aloud or write it down *before* you run the command. Being wrong first is how this sticks.

## Objectives
- Know what started the stack this morning, and what would not have.
- Write a smoke test: five minutes of work that answers "is it up?" for the rest of the portal's life.
- Start the folder of evidence you hand over this afternoon.

## Starting state
Day 4 is done, and the machine was stopped overnight.

```bash
uptime -s
lab status
```

**Expected:** a start time of this morning, and five lines `running`, Tomcat as `(containers: portal1 portal2)`.

## Exercise 1: What came back, and why

`Exercise 1 of 2` ●○

> **Predict first.** The machine was off overnight, and nobody has signed in since it started. Are your containers running?

```mermaid
%%{init: {"flowchart": {"htmlLabels": false}, "themeVariables": {"fontFamily": "arial"}}}%%
flowchart LR
  A["each container:<br/>restart policy<br/>always"] --> UP
  B["the service<br/>podman-restart:<br/>starts such<br/>containers"] --> UP
  C["student lingers:<br/>that user's<br/>services start<br/>with the<br/>machine"] --> UP
  UP(["four<br/>containers up,<br/>and nobody<br/>signed in"])
  class A,B,C today
  class UP good
  classDef today fill:#FEF3C7,stroke:#F59E0B,color:#1B1444
  classDef there fill:#E0E7FF,stroke:#4F46E5,color:#1B1444
  classDef later fill:#F8FAFC,stroke:#CBD5E1,color:#94A3B8,stroke-dasharray:4
  classDef bad fill:#FEE2E2,stroke:#DC2626,color:#1B1444
  classDef good fill:#DCFCE7,stroke:#16A34A,color:#1B1444
```

*In words: three things together bring the containers back after a restart of the machine. Take any one of them away and they wait for a person.*


```bash
podman ps -a --format '{{.Names}}  {{.Status}}' | sort
loginctl show-user student -p Linger
XDG_RUNTIME_DIR=/run/user/$(id -u) systemctl --user is-enabled podman-restart.service
podman inspect portal1 portal2 portal-proxy portal-ldap --format '{{.Name}}: restart {{.HostConfig.RestartPolicy.Name}}'
systemctl is-enabled activemq
sysctl net.ipv4.ip_unprivileged_port_start
```

**Expected:** four containers `Up`, the two nodes `(healthy)`; `Linger=yes`; `enabled`; `restart always` four times; `enabled`; `443`.

Nobody signed in to start them. Three things did it together: each container has the policy `always`; the service `podman-restart` starts such containers; and because `student` *lingers*, that user's services start with the machine, not with a sign-in. Take one of the three away and the portal stays down after a restart. The port setting is still 443 because you wrote it to a file on day 4.

## Exercise 2: A smoke test

`Exercise 2 of 2` ●●

"Up" is five different things here. Write them down once, as a script.

```bash
mkdir -p ~/handover && chmod 700 ~/handover
cat > ~/handover/smoke.sh <<'SMOKE'
#!/bin/bash
# Smoke test of the portal: is everything up, and does one person get through? It changes nothing.
bad=0; say() { if [ "$2" = ok ]; then echo "PASS  $1"; else echo "FAIL  $1"; bad=$((bad+1)); fi; }
[ "$(lab status | grep -c '^  running')" = 5 ] && r=ok || r=no; say "five services run (lab status)" $r
for c in portal1 portal2; do podman healthcheck run $c >/dev/null 2>&1 </dev/null && r=ok || r=no; say "$c is healthy" $r; done
J=$(mktemp); U=https://localhost/requests
curl -sk -m 10 -c $J -b $J -o /dev/null $U/portal/home
c=$(curl -sk -m 10 -c $J -b $J -o /dev/null -w '%{http_code}' --data-urlencode j_username=alice --data-urlencode "j_password@$HOME/perf/alice.pass" $U/j_security_check)
[ "$c" = 302 ] && r=ok || r=no; say "alice signs in (proxy, node, directory)" $r
p=$(curl -sk -m 10 -c $J -b $J $U/portal/home | grep -c 'My requests'); [ "$p" = 1 ] && r=ok || r=no; say "her page shows her requests (database)" $r
S=$(awk '$6=="JSESSIONID"{print $7}' $J); H=${S##*.}; [ "$H" = portal1 ] && O=portal2 || O=portal1
k=$(podman exec $O curl -s -m 10 -H "Cookie: JSESSIONID=$S" http://localhost:8080/requests/portal/home 2>/dev/null </dev/null | grep -c 'My requests')
[ "$k" = 1 ] && r=ok || r=no; say "the other node knows her session (cluster)" $r
rm -f $J; echo
if [ $bad = 0 ]; then echo "PASS  smoke test, $(date '+%F %H:%M'): the portal is up"; else echo "FAIL  smoke test, $(date '+%F %H:%M'): $bad line(s)"; fi
[ $bad = 0 ]
SMOKE
sed -i '1{/^$/d}' ~/handover/smoke.sh
chmod 700 ~/handover/smoke.sh
~/handover/smoke.sh
```

**Expected:** six lines `PASS`, then `PASS  smoke test, <date and time>: the portal is up`.

### Break-fix challenge
A colleague "tidied up" before you came in:

> **Predict first.** The portal will answer `200`. Is "the portal answers" the same as "everything is up"?

```bash
podman stop -t 5 portal2 >/dev/null
lab status | grep -c running
curl -sk -o /dev/null -w 'the portal: %{http_code}\n' https://localhost/requests/
~/handover/smoke.sh || true
```

**Expected:** `5`, and `the portal: 200`: at first sight all is well. The smoke test says otherwise (on the two test runs in 2 and in 4 lines: it depends on which node the proxy picks for the test's own requests). Find what is wrong and put it right before you open the fix.

**The case file.** Fill in the last line before you open the fix.

| | What you have |
|---|---|
| **The symptom** | at first sight none: the portal answers `200` |
| **What the smoke test says** | some lines fail, and not the same ones on every run |
| **What changed** | a colleague "tidied up" |
| **Where to look** | `podman ps -a`. Read the **first** word of each status |
| **Your suspect** | ................................................ |

<details><summary>The fix</summary>

```bash
podman ps -a --filter name=portal2 --format '{{.Names}}  {{.Status}}'
podman start portal2 >/dev/null; sleep 30
~/handover/smoke.sh
```

**Expected:** `portal2  Exited (143) ...`, and after the start the smoke test passes.

(In `podman ps -a` the stopped node still carried the word `(healthy)`: that is its last answer before it stopped. Read the first word, `Exited`.)

The policy `always` brings a container back after a crash and after a restart of the machine. It does not undo a person's `podman stop`: that is taken as intended. The portal answered all the while on one node, which is exactly why nobody would have noticed until that node stopped too.
</details>

Keep the result. It is the first page of your evidence:

```bash
~/handover/smoke.sh > ~/handover/01-baseline.txt; tail -1 ~/handover/01-baseline.txt
```

**Expected:** `PASS  smoke test, ...`.

## The workshop
From here to the end of the day the tickets come from six people, one after another. After every module: run `~/handover/smoke.sh`, and save what the module asks for in `~/handover/`. The auditor reads that folder at four o'clock.

## Ticket LF-117: what you showed

| The auditor asked | You showed |
|---|---|
| "is everything from yesterday up?" | four containers `Up`, the two nodes `(healthy)`, and what they depend on `running` |
| "show me, do not tell me" | `~/handover/smoke.sh`: six lines `PASS`, with the date and time |
| why it came back by itself | restart policy `always`, the service `podman-restart`, and a user who lingers |
| what the policy does **not** do | undo a person's `podman stop` |

## Before you move on

Answer from memory first. Then open the answers.

1. Name the three things that brought the containers back without anyone signing in.
2. A stopped container still shows the word `(healthy)`. What do you read instead?
3. Why did the portal answer `200` although one node was stopped?

<details><summary>Answers</summary>

1. The restart policy `always` on each container, the service `podman-restart`, and lingering for the user `student`.
2. The first word of its status: `Exited`. `(healthy)` is its last answer before it stopped.
3. The other node served. That is exactly why nobody would have noticed until that node stopped too.

</details>

## Check your work

```bash
lab check m17
```

**Expected:** `PASS  module 17: every check passed`.

## Clean-up
Nothing to remove.

## Troubleshooting
| Symptom | Cause | Fix |
|---|---|---|
| a container is `Exited` after the night | it was stopped by hand before the machine stopped | `podman start NAME` (the directory first, then the nodes one at a time, then the proxy) |
| the proxy is `Exited`: privileged port | the setting of module 16 is missing | module 16, Exercise 1 |
| the smoke test fails only on "the other node knows her session" | both nodes started at the same moment | restart one: `podman restart portal2`, wait 30 seconds |
| `alice signs in` fails, everything else passes | the directory is not ready | `lab ldap start` |

---

[← Module 16](../m16/README.md) · [All modules](../README.md) · [Module 18 →](../m18/README.md)
