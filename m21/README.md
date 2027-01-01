# Module 21: One change, one node at a time

> **Ticket LF-121** · from: the on-call engineer
> "Change one thing, one replica at a time, with people signed in. And when a node stops at night, nobody should wait."
> **Done when:** both nodes run with the change, a session survived the roll-out and the stop of a node, and the way back is written down (Exercises 1 to 4).

**Time:** 1.5 hours · **Day 5, session 5**

## Where you are

The whole portal as it will stand at the end of the week. **Amber** is what you work on in this module, blue is there already, grey comes later.

```mermaid
%%{init: {"flowchart": {"htmlLabels": false}, "themeVariables": {"fontFamily": "arial"}}}%%
flowchart LR
  B([Browser])
  PX["portal-proxy<br/>container"]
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
  class T1,T2,PX today
  class LDAP,DB,MQ,W there
  class B later
  classDef today fill:#FEF3C7,stroke:#F59E0B,color:#1B1444
  classDef there fill:#E0E7FF,stroke:#4F46E5,color:#1B1444
  classDef later fill:#F8FAFC,stroke:#CBD5E1,color:#94A3B8,stroke-dasharray:4
  classDef bad fill:#FEE2E2,stroke:#DC2626,color:#1B1444
  classDef good fill:#DCFCE7,stroke:#16A34A,color:#1B1444
```

*In words: today one setting of the nodes changes, one node at a time, while a person stays signed in. Then a node stops, and the proxy learns not to wait for it.*


## Your route

```mermaid
%%{init: {"flowchart": {"htmlLabels": false}, "themeVariables": {"fontFamily": "arial"}}}%%
flowchart LR
  E1["1 · The change,<br/>and a person<br/>who must<br/>not notice"] --> E2["2 · The<br/>second node,<br/>with alice on it"] --> E3["3 · A node stops<br/>at night"] --> E4["4 · The<br/>way back,<br/>written down"]
  class E2,E3,E4 there
  class E1 bad
  classDef today fill:#FEF3C7,stroke:#F59E0B,color:#1B1444
  classDef there fill:#E0E7FF,stroke:#4F46E5,color:#1B1444
  classDef later fill:#F8FAFC,stroke:#CBD5E1,color:#94A3B8,stroke-dasharray:4
  classDef bad fill:#FEE2E2,stroke:#DC2626,color:#1B1444
  classDef good fill:#DCFCE7,stroke:#16A34A,color:#1B1444
```


The red step is where something breaks on purpose.

Where you see **Predict first**, say your answer aloud or write it down *before* you run the command. Being wrong first is how this sticks.

## Objectives
- Roll one JVM setting out to two nodes without interrupting a signed-in person.
- Catch a bad setting on the first node, while the second still serves.
- Measure what a stopped container costs a visitor, and shorten it.
- Leave a roll-back that is two commands long.

## Starting state

```bash
lab check m20 | tail -1
~/handover/smoke.sh | tail -1
```

**Expected:** `PASS  module 20: every check passed` and `PASS  smoke test, ...`.

## Exercise 1: The change, and a person who must not notice

`Exercise 1 of 4` ●○○○

```mermaid
%%{init: {"flowchart": {"htmlLabels": false}, "themeVariables": {"fontFamily": "arial"}}}%%
flowchart LR
  A["alice signs in<br/>and stays<br/>signed in"] --> B["the change<br/>goes to<br/>the node<br/>alice is NOT on"]
  B --> C{"that node<br/>healthy?"}
  C -->|"no"| S["stop. Nobody<br/>was hurt:<br/>it served no one"]
  C -->|"yes"| D["now the node<br/>alice IS on"] --> E{"alice's page<br/>still 200?"}
  class B,D today
  class S bad
  class E good
  classDef today fill:#FEF3C7,stroke:#F59E0B,color:#1B1444
  classDef there fill:#E0E7FF,stroke:#4F46E5,color:#1B1444
  classDef later fill:#F8FAFC,stroke:#CBD5E1,color:#94A3B8,stroke-dasharray:4
  classDef bad fill:#FEE2E2,stroke:#DC2626,color:#1B1444
  classDef good fill:#DCFCE7,stroke:#16A34A,color:#1B1444
```

*In words: alice is the measuring instrument. The change goes first to the node she is not on; only when that node is healthy does her own node follow, and her page must answer all the while.*


The change for today: give the JVM its whole heap at the start (`-Xms512m`, equal to `-Xmx512m`), so that it never has to grow under load. The current settings stay as they are, in `portal.env`: that file is the way back. The new ones go into a second file.

```bash
sed 's/-Xms256m/-Xms512/' ~/portal-stack/portal.env > ~/portal-stack/portal-b.env
grep -o '\-Xm[sx][0-9a-z]*' ~/portal-stack/portal.env ~/portal-stack/portal-b.env
NET=$(podman network inspect portal-net --format '{{(index .Subnets 0).Subnet}}' | cut -d. -f1-3)
hnode() { podman rm -f $1 >/dev/null 2>&1
  local run=(podman run -d --name $1 --hostname $1 --network portal-net --ip $NET.$2 --restart=always
    --env-file $3 -e JVM_ROUTE=$1
    --secret db-password,type=env,target=DB_PASSWORD
    --secret ldap-reader-password,type=env,target=LDAP_READER_PASSWORD
    --secret mq-password,type=env,target=MQ_PASSWORD
    -v ~/portal-stack/conf/server.xml:/usr/local/tomcat/conf/server.xml:ro,z
    -v ~/portal-stack/conf/requests.xml:/usr/local/tomcat/conf/Catalina/localhost/requests.xml:ro,z
    -v $1-logs:/usr/local/tomcat/logs
    --read-only --tmpfs /tmp --tmpfs /usr/local/tomcat/temp --tmpfs /usr/local/tomcat/work
    --cap-drop=ALL --security-opt no-new-privileges
    --memory 768m --pids-limit 256
    --health-cmd 'curl -fs -o /dev/null http://localhost:8080/requests/ || exit 1' --health-interval 10s --health-retries 3 --health-start-period 20s
    localhost/portal:known-good)
  "${run[@]}"; }
J=~/perf/stack.jar; U=https://localhost/requests; rm -f $J
curl -sk -c $J -b $J -o /dev/null $U/portal/home
curl -sk -c $J -b $J -o /dev/null -w 'alice signs in: %{http_code}\n' --data-urlencode j_username=alice --data-urlencode "j_password@$HOME/perf/alice.pass" $U/j_security_check
alice() { echo "alice's page: $(curl -sk -c $J -b $J -o /dev/null -w '%{http_code}' $U/portal/home), on $(awk '$6=="JSESSIONID"{print $7}' $J | sed 's/.*\.//')"; }
alice
```

**Expected:** the two files, differing in `-Xms`; `alice signs in: 302`; `alice's page: 200, on portal1` (or `portal2`). Alice stays signed in for the whole module. She is your measuring instrument.

### Break-fix challenge
Roll the change out to the node alice is **not** on:

```bash
HERE=$(awk '$6=="JSESSIONID"{print $7}' $J | sed 's/.*\.//'); [ "$HERE" = portal1 ] && { FIRST=portal2; F=102; SECOND=portal1; S=101; } || { FIRST=portal1; F=101; SECOND=portal2; S=102; }
echo "first $FIRST, then $SECOND"
hnode $FIRST $F ~/portal-stack/portal-b.env; sleep 30
podman ps -a --filter name=$FIRST --format '{{.Names}}  {{.Status}}'
alice
```

**Expected:** the first node is not `(healthy)`: it shows `Exited (1) Less than a second ago`, however often you look. And `alice's page: 200`. Find the reason in the node's own words before you open the fix.

**The case file.** Fill in the last line before you open the fix.

| | What you have |
|---|---|
| **The symptom** | the changed node shows `Exited (1) Less than a second ago`, however often you look |
| **What still works** | `alice's page: 200` |
| **What changed** | one settings file, one value: `-Xms` |
| **Where to look** | the node's own words: its log |
| **Your suspect** | ................................................ |

<details><summary>The fix</summary>

```bash
podman logs $FIRST 2>&1 | grep -iE 'heap|error' | sort | uniq -c | head -3
grep -o '\-Xms[0-9a-z]*' ~/portal-stack/portal-b.env
```

**Expected:** `Too small initial heap` and `Error occurred during initialization of VM`, many times (159 times in 30 seconds on the test run); and `-Xms512`. Without the `m` that is 512 bytes. The JVM refuses to start, the policy `always` starts it again, and so on for ever.

Nobody was hurt, because the change went to one node and that node was not serving anyone: the proxy got no answer from it and used the other. Had you changed the file both nodes share and restarted them, the portal would be down now. Correct the file and roll out again:

```bash
sed -i 's/-Xms512 /-Xms512m /' ~/portal-stack/portal-b.env
grep -o '\-Xm[sx][0-9a-z]*' ~/portal-stack/portal-b.env | tr '\n' ' '; echo
hnode $FIRST $F ~/portal-stack/portal-b.env; sleep 40
podman ps -a --filter name=$FIRST --format '{{.Names}}  {{.Status}}'
podman exec $FIRST sh -c 'tr "\0" " " < /proc/1/cmdline' | grep -o '\-Xms[0-9a-z]*'
alice
```

**Expected:** `-Xms512m -Xmx512m`; the node `(healthy)`; `-Xms512m` in the running JVM; `alice's page: 200`, still on her node.
</details>

## Exercise 2: The second node, with alice on it

`Exercise 2 of 4` ●●○○

> **Predict first.** Now the node alice is on is replaced. Will she have to sign in again?

```bash
hnode $SECOND $S ~/portal-stack/portal-b.env; sleep 5
alice
sleep 40
podman ps --filter name=portal --format '{{.Names}}  {{.Status}}' | sort
for c in portal1 portal2; do echo "$c: $(podman exec $c sh -c 'tr "\0" " " < /proc/1/cmdline' | grep -o '\-Xms[0-9a-z]*')"; done
alice
```

**Expected:** five seconds after her node was replaced: `alice's page: 200`. She did not sign in again. Either the proxy sent her to the other node, which had a copy of her session; or, as on the test run, the new container was up within those seconds, fetched the sessions from its partner while starting, and answered under the old name. Both are the cluster working. Then both nodes `(healthy)`, both with `-Xms512m`, and alice still `200`.

## Exercise 3: A node stops at night

`Exercise 3 of 4` ●●●○

> **Predict first.** In module 12 a stopped Tomcat cost the visitors nothing: the proxy moved on at once. A stopped *container*: the same?

```mermaid
%%{init: {"flowchart": {"htmlLabels": false}, "themeVariables": {"fontFamily": "arial"}}}%%
flowchart TB
  subgraph M12["module 12 · a stopped Tomcat<br/>service"]
    direction LR
    P1["proxy"] -->|"connect"| H1["the machine<br/>answers:<br/>connection<br/>refused"] --> N1["the proxy<br/>moves on<br/>at once"]
  end
  subgraph M21["today · a stopped container"]
    direction LR
    P2["proxy"] -->|"connect"| H2["the address<br/>is gone:<br/>nothing<br/>answers,<br/>not even no"] --> N2["the proxy<br/>waits until<br/>its patience<br/>runs out"]
  end
  M12 ~~~ M21
  class N1 good
  class N2 bad
  classDef today fill:#FEF3C7,stroke:#F59E0B,color:#1B1444
  classDef there fill:#E0E7FF,stroke:#4F46E5,color:#1B1444
  classDef later fill:#F8FAFC,stroke:#CBD5E1,color:#94A3B8,stroke-dasharray:4
  classDef bad fill:#FEE2E2,stroke:#DC2626,color:#1B1444
  classDef good fill:#DCFCE7,stroke:#16A34A,color:#1B1444
```

*In words: a refusal is fast and silence is slow. A stopped service still has a machine that says no; a stopped container has no address left, so the proxy must be told how long to wait.*


Stop a node and be eight visitors:

```bash
visitors() { for i in 1 2 3 4 5 6 7 8; do curl -sk -o /dev/null -m 70 -w '%{time_total}s ' https://localhost/requests/; done; echo; }
podman stop -t 5 portal2 >/dev/null
visitors
alice
podman start portal2 >/dev/null; sleep 30
```

**Expected:** eight times, most of them `0.01s`. In some runs one or two visitors wait for seconds: on the test machine the longest wait per run was 0, 6, 6, 17 and once 42 seconds (five runs). Alice's page is `200`.

Why would anyone wait? In module 12 a stopped Tomcat *refused* the connection, and the proxy moved on at once. A stopped container is different: its address is gone from the network, nothing answers, not even "no". The proxy waits until its patience ends, and its patience for a connection is 60 seconds unless you say otherwise. Say otherwise:

```bash
sed -i 's|        proxy_read_timeout 30s;|        proxy_read_timeout 30s;\n        proxy_connect_timeout 2s;|' ~/portal-stack/proxy/portal.conf
grep -c proxy_connect_timeout ~/portal-stack/proxy/portal.conf
podman exec portal-proxy nginx -s reload 2>/dev/null; sleep 2
podman exec portal-proxy grep -c proxy_connect_timeout /etc/nginx/conf.d/default.conf || true
```

**Expected:** `1` in your file, and `0` in the proxy. A reload is not enough here: `sed -i` writes a *new* file under the old name, and the container still holds the old one. A file mounted alone is tied to the file, not to the name. Restart the proxy (a pause of about two seconds) and measure again:

```bash
podman restart portal-proxy >/dev/null; sleep 3
podman exec portal-proxy grep -c proxy_connect_timeout /etc/nginx/conf.d/default.conf
podman stop -t 5 portal2 >/dev/null
visitors
alice
podman start portal2 >/dev/null; sleep 30
~/handover/smoke.sh | tail -1
```

**Expected:** `1`; eight times with none longer than about 3 seconds (test machine, four runs: longest wait 0, 3, 2 and 0 seconds); `alice's page: 200`; the smoke test passes.

Be honest about these numbers when you report them: a few runs on one machine. They show the direction and the size, not a guarantee.

## Exercise 4: The way back, written down

`Exercise 4 of 4` ●●●●

```bash
{ echo "Roll-out, $(date '+%F %H:%M')"
  for c in portal1 portal2; do echo "$c runs: $(podman inspect $c --format '{{range .Config.CreateCommand}}{{.}} {{end}}' | grep -o 'portal[-b]*\.env') $(podman exec $c sh -c 'tr "\0" " " < /proc/1/cmdline' | grep -o '\-Xms[0-9a-z]*') image $(podman inspect $c --format '{{.ImageName}}')"; done
  alice
  echo "The way back: hnode portal2 102 ~/portal-stack/portal.env; wait until healthy; hnode portal1 101 ~/portal-stack/portal.env"
  echo "portal.env is unchanged since the checkpoint of day 4: $(tar -xzOf ~/checkpoints/day4/portal-stack.tgz portal-stack/portal.env | cmp -s - ~/portal-stack/portal.env && echo yes || echo NO)"
  echo "The proxy gives up on a node that does not answer after: $(podman exec portal-proxy grep -o 'proxy_connect_timeout [0-9a-z]*' /etc/nginx/conf.d/default.conf)"
} | tee ~/handover/05-rollout.txt
```

**Expected:** both nodes on `portal-b.env` with `-Xms512m` and the image `localhost/portal:known-good`; alice `200`; `unchanged ...: yes`; `proxy_connect_timeout 2s`.

## Ticket LF-121: what you showed

| The on-call engineer asked | You showed |
|---|---|
| "change one thing" | `-Xms` equal to `-Xmx`, in a second settings file; the first file is the way back |
| "one replica at a time, with people signed in" | alice stayed signed in while both nodes were replaced |
| a faulty change on the way | it hit one node that served nobody; the portal stayed up |
| "when a node stops at night, nobody should wait" | the proxy now gives up on a silent node after 2 seconds. On the test machine the longest wait fell from up to 42 seconds to about 3: a few runs on one machine, a direction and not a guarantee |
| the way back | written down, with both settings files kept |

## Before you move on

Answer from memory first. Then open the answers.

1. `-Xms512` instead of `-Xms512m`. What does the JVM do, and what does the restart policy do with that?
2. Why was nobody hurt by that mistake?
3. You changed the proxy's file with `sed -i` and reloaded. Why did the running proxy not see the change?

<details><summary>Answers</summary>

1. 512 bytes is too small a heap, so the JVM refuses to start. The policy `always` starts it again and again: `Exited (1)` however often you look.
2. The change went to one node, and that node was serving nobody. The proxy got no answer from it and used the other.
3. `sed -i` writes a new file under the old name. A file mounted alone is tied to the file, not to the name: the container still holds the old one until it is restarted.

</details>

## Check your work

```bash
lab check m21
```

**Expected:** `PASS  module 21: every check passed`.

## Clean-up
Nothing to remove. `~/perf/stack.jar` is alice's session; module 22 does not need it.

## Troubleshooting
| Symptom | Cause | Fix |
|---|---|---|
| a node shows `Restarting` or is `Up` for seconds only | the JVM refuses a setting | `podman logs NAME \| tail`; correct the env file; `hnode` again |
| a node ends with status 137 | the heap and the rest of the JVM need more than `--memory` | keep `-Xmx` well below 768 MB |
| `alice's page: 200, on` nothing, or she gets the sign-in form | both nodes were replaced within seconds, so no copy of the session was left | sign her in again; wait until the first node is healthy before the second |
| `502` after the proxy restart | it restarted while a node was starting | wait 20 seconds |
| the proxy does not start after the edit | a typing error in `portal.conf` | `podman logs portal-proxy \| tail -3`; correct; `podman restart portal-proxy` |

---

[← Module 20](../m20/README.md) · [All modules](../README.md) · [Module 22 →](../m22/README.md)
