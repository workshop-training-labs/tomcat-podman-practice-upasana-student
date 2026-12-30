# Module 17: Is everything from yesterday up?

> **Ticket LF-117** · from: the internal auditor
> "Before we start: is everything from yesterday up? Show me, do not tell me."
> **Done when:** all containers and what they depend on are up, and your smoke test passes (Exercises 1 and 2).

**Time:** 0.5 hours · **Day 5, session 1** · Today you are the operations team. The guides say less; the fixes are folded away. Try first.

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
chmod 700 ~/handover/smoke.sh
~/handover/smoke.sh
```

**Expected:** six lines `PASS`, then `PASS  smoke test, <date and time>: the portal is up`.

### Break-fix challenge
A colleague "tidied up" before you came in:

```bash
podman stop -t 5 portal2 >/dev/null
lab status | grep -c running
curl -sk -o /dev/null -w 'the portal: %{http_code}\n' https://localhost/requests/
~/handover/smoke.sh || true
```

**Expected:** `5`, and `the portal: 200`: at first sight all is well. The smoke test says otherwise (on the two test runs in 2 and in 4 lines: it depends on which node the proxy picks for the test's own requests). Find what is wrong and put it right before you open the fix.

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
