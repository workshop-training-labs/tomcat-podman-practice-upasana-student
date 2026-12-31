# Module 12: Guided lab: a node stops while people work

> **Ticket LF-112** · from: the HR service desk
> "Show us the failure we fear: one node stops while people work."
> **Done when:** a load test ran through the stop of a node, a signed-in person stayed signed in, and the image is tagged and archived (Exercises 2 to 5).

**Time:** 2 hours · **Day 3, session 4** · guided lab with recap

## Where you are

The whole portal as it will stand at the end of the week. **Amber** is what you work on in this module, blue is there already, grey comes later.

```mermaid
%%{init: {"flowchart": {"htmlLabels": false}, "themeVariables": {"fontFamily": "arial"}}}%%
flowchart LR
  B([Browser])
  PX["Nginx proxy"]
  T1["Tomcat node1"]
  T2["Tomcat node2"]
  LDAP[("directory<br/>(LDAP)")]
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

*In words: no new piece. Today the two nodes and the proxy are put under load, one node is stopped in the middle of it, and the image of module 11 is archived.*


## Your route

```mermaid
%%{init: {"flowchart": {"htmlLabels": false}, "themeVariables": {"fontFamily": "arial"}}}%%
flowchart LR
  E1["1 · The same<br/>Monday,<br/>on two nodes"] --> E2["2 · Stop a node<br/>under load"] --> E3["3 · One person,<br/>seen closely"] --> E4["4 · The image,<br/>known-good"] --> E5["5 · Nothing<br/>delivered<br/>was changed"]
  class E1,E2,E4,E5 there
  class E3 bad
  classDef today fill:#FEF3C7,stroke:#F59E0B,color:#1B1444
  classDef there fill:#E0E7FF,stroke:#4F46E5,color:#1B1444
  classDef later fill:#F8FAFC,stroke:#CBD5E1,color:#94A3B8,stroke-dasharray:4
  classDef bad fill:#FEE2E2,stroke:#DC2626,color:#1B1444
  classDef good fill:#DCFCE7,stroke:#16A34A,color:#1B1444
```


The red step is where something breaks on purpose.

Where you see **Predict first**, say your answer aloud or write it down *before* you run the command. Being wrong first is how this sticks.

## Objectives
- Measure the two-node portal with the same test as in module 09, and compare.
- Stop a node in the middle of a load test and read what the users saw.
- Diagnose a cluster in which sessions are silently not copied.
- Tag the image as known-good and keep it as an archive with a checksum.

## Starting state
Module 11 is done: two nodes behind the proxy, and the image `localhost/portal:1.0`.

```bash
lab check m11 | tail -1
systemctl is-active tomcat tomcat2
```

**Expected:** `PASS  module 11: every check passed`, and `active` twice.

## Exercise 1: The same Monday, on two nodes

`Exercise 1 of 5` ●○○○○

> **Predict first.** Two nodes now do the work of one. Will the load test of module 09 be faster, slower or the same?

```mermaid
%%{init: {"flowchart": {"htmlLabels": false}, "themeVariables": {"fontFamily": "arial"}}}%%
flowchart LR
  A["restart node 1"] --> B{"node 1 answers<br/>again?"} -->|yes| C["restart node 2"] --> D{"node 2 answers<br/>again?"} -->|yes| E["done:<br/>nobody was<br/>signed out"]
  B -->|"not yet"| B
  class A,C today
  class E good
  classDef today fill:#FEF3C7,stroke:#F59E0B,color:#1B1444
  classDef there fill:#E0E7FF,stroke:#4F46E5,color:#1B1444
  classDef later fill:#F8FAFC,stroke:#CBD5E1,color:#94A3B8,stroke-dasharray:4
  classDef bad fill:#FEE2E2,stroke:#DC2626,color:#1B1444
  classDef good fill:#DCFCE7,stroke:#16A34A,color:#1B1444
```

*In words: a cluster is restarted one node at a time, waiting for each to be back, so that one node always holds everybody's sessions.*


Restart the cluster the way a cluster is restarted: one node, wait until it is back, then the other. Then the test of module 09.

```bash
sudo systemctl restart tomcat;  sleep 25
sudo systemctl restart tomcat2; sleep 25
cd ~/perf && rm -f cluster.jtl
jmeter -n -t /opt/lab/jmeter/portal-read.jmx -q load.properties -Jthreads=100 -Jloops=200 -Jramp=10 -l cluster.jtl -j /dev/null | grep '^summary ='
jtl-summary tuned.jtl cluster.jtl
cd ~
```

**Expected:** `errors 0` in both. The response times of `cluster.jtl` are higher than those of `tuned.jtl` (on the test run an average of 10 ms against 3 ms): every change to a session is now copied to the other node before the answer goes out.

**Why it matters.** Two nodes did not make the portal faster. On one machine they share the same eight processor threads, and they add the work of copying sessions. You added a node for the night when one stops, not for speed. Say that to whoever asks for "a cluster for performance".

**Why one node at a time.** On the test machine the same test was also run after `systemctl restart tomcat tomcat2`, both at once. In 3 of 4 such runs about 1 to 3 of 100 requests failed: a few sign-ins hung for 30 seconds, and the nodes logged `Session id mismatch, not executing the delta request`. After a restart of one node at a time: 4 of 4 runs without an error. Two nodes that start together both ask each other for the sessions the other does not have yet. A rolling restart is not a courtesy; it is the only tested way.

## Exercise 2: Stop a node under load

`Exercise 2 of 5` ●●○○○

```mermaid
%%{init: {"flowchart": {"htmlLabels": false}, "themeVariables": {"fontFamily": "arial"}}}%%
flowchart LR
  L(["100 people,<br/>about 10<br/>seconds"]) --> P["proxy"]
  P --> N1["node 1"]
  P --> N2["node 2"]
  N2 --> X(["stops after<br/>5 seconds"])
  X -.->|"requests inside node 2<br/>at that instant may fail"| F["a few errors,<br/>or none"]
  X -->|"everyone else"| N1
  N1 --> OK["answered, with<br/>the copied<br/>sessions"]
  class X bad
  class OK good
  classDef today fill:#FEF3C7,stroke:#F59E0B,color:#1B1444
  classDef there fill:#E0E7FF,stroke:#4F46E5,color:#1B1444
  classDef later fill:#F8FAFC,stroke:#CBD5E1,color:#94A3B8,stroke-dasharray:4
  classDef bad fill:#FEE2E2,stroke:#DC2626,color:#1B1444
  classDef good fill:#DCFCE7,stroke:#16A34A,color:#1B1444
```

*In words: when node 2 stops under load, only requests that were inside it at that instant can fail. Everything after is answered by node 1, which already has the sessions.*


The test runs for about ten seconds. Five seconds in, node 2 stops.

```bash
cd ~/perf && rm -f failover.jtl
jmeter -n -t /opt/lab/jmeter/portal-read.jmx -q load.properties -Jthreads=100 -Jloops=200 -Jramp=10 -l failover.jtl -j /dev/null | grep '^summary =' &
sleep 5
sudo systemctl stop tomcat2
wait
jtl-summary failover.jtl
cd ~
systemctl is-active tomcat tomcat2 || true
```

**Expected:** about 20,000 samples, and few or no errors (on the test run: see the table below). `active` and `inactive`: the portal ran on, on one node, with the people who had been on node 2.

| What the users saw on the test run | |
|---|---|
| samples | 20,400 |
| errors | 0 |

Requests that were inside node 2 at the instant it stopped can fail; everything after is answered by node 1, with the copied sessions. Your count of errors may be a small number and not zero.

## Exercise 3: One person, seen closely

`Exercise 3 of 5` ●●●○○

Start node 2 again, then repeat the test of module 10 in Firefox: sign in as `charlie` at `https://localhost/requests/`, create a request `Hand truck`, and leave the page open.

```bash
sudo systemctl start tomcat2
sleep 25
signin() { J=~/perf/session.jar; rm -f $J
  curl -sk -c $J -b $J -o /dev/null https://localhost/requests/portal/home
  curl -sk -c $J -b $J -o /dev/null -w 'sign-in: %{http_code}\n' --data-urlencode j_username=alice --data-urlencode "j_password@$HOME/perf/alice.pass" https://localhost/requests/j_security_check; }
node()   { awk '$6=="JSESSIONID"{print $7}' ~/perf/session.jar | sed 's/.*\.//'; }
mypage() { curl -sk -c ~/perf/session.jar -b ~/perf/session.jar https://localhost/requests/portal/home | grep -c 'My requests' || true; }
signin; FIRST=$(node); echo "alice is on $FIRST"
[ "$FIRST" = node1 ] && sudo systemctl stop tomcat || sudo systemctl stop tomcat2
sleep 3
mypage; echo "alice is now on $(node)"
[ "$FIRST" = node1 ] && sudo systemctl start tomcat || sudo systemctl start tomcat2
sleep 25
systemctl is-active tomcat tomcat2
```

**Expected:** `1`, and alice on the other node. In Firefox, reload charlie's page at any time during this: he stays signed in, and `Hand truck` is in his list (it is in the database, which was never the problem).

### Break-fix challenge
A colleague redeployed node 2 last night, "from the staging folder, as in the runbook of day 1". This morning everything looks fine: both services are active, the portal answers, every page works.

> **Predict first.** Both services are active and every page works. Is that a test of a cluster? What would be?

```bash
sudo systemctl stop tomcat2
sudo rm -rf /opt/tomcat/base2/webapps/requests /opt/tomcat/base2/webapps/requests.war
sudo install -o tomcat -g tomcat -m 640 /opt/tomcat/staging/requests.war /opt/tomcat/base2/webapps/requests.war
sudo systemctl start tomcat2
sleep 25
systemctl is-active tomcat tomcat2
curl -sk -o /dev/null -w 'the portal: %{http_code}\n' https://localhost/requests/
```

**Expected:** `active`, `active`, `200`. And yet tonight's failure would sign people out. Prove it without stopping anything: sign in on node 1 directly, then show that session's cookie to node 2.

```bash
knows() { J=~/perf/direct.jar; rm -f $J
  curl -s -c $J -b $J -o /dev/null http://127.0.0.1:8080/requests/portal/home
  curl -s -c $J -b $J -o /dev/null -w 'sign-in on node 1: %{http_code}\n' --data-urlencode j_username=alice --data-urlencode "j_password@$HOME/perf/alice.pass" http://127.0.0.1:8080/requests/j_security_check
  S=$(awk '$6=="JSESSIONID"{print $7}' $J); rm -f $J
  echo "node 2 knows this session: $(curl -s -b "JSESSIONID=$S" http://127.0.0.1:8081/requests/portal/home | grep -c 'My requests' || true)  (1 = yes, 0 = no)"; }
knows
```

**Expected:** `sign-in on node 1: 303` and `node 2 knows this session: 0`. Find the reason before you open the fix. Node 2 says something about it, and the two nodes differ in one file.

**The case file.** Fill in the last line before you open the fix.

| | What you have |
|---|---|
| **The symptom** | none. `active`, `active`, `200` |
| **Your proof that something is wrong** | a session made on node 1 is unknown on node 2: `0` |
| **What changed** | node 2 was redeployed last night, "as in the runbook of day 1" |
| **Clues** | node 2 says something in its log; the two nodes differ in one file |
| **Your suspect** | ................................................ |

<details><summary>The fix</summary>

```bash
sudo grep -c "Context manager doesn't exist" /opt/tomcat/base2/logs/catalina.$(date +%F).log || true
for b in base base2; do echo "$b: $(sudo cat /opt/tomcat/$b/webapps/requests.war | sha256sum | cut -c1-16)"; done
echo "delivered: $(sha256sum < /opt/lab/kit/prebuilt/requests.war | cut -c1-16)   cluster: $(sha256sum < /opt/lab/kit/prebuilt/requests-cluster.war | cut -c1-16)"
sudo systemctl stop tomcat2
sudo rm -rf /opt/tomcat/base2/webapps/requests /opt/tomcat/base2/webapps/requests.war
sudo install -o tomcat -g tomcat -m 640 /opt/lab/kit/prebuilt/requests-cluster.war /opt/tomcat/base2/webapps/requests.war
sudo systemctl start tomcat2
sleep 25
knows
```

**Expected:** warnings `Context manager doesn't exist` on node 2 (node 1 sends sessions, and node 2's application has no place for them); node 2 runs the *delivered* WAR, node 1 the *cluster* WAR. After the fix: `node 2 knows this session: 1`.

A cluster that does not copy sessions looks exactly like one that does, until a node stops. "Both services are active" is not a test of a cluster. The test is the one you just ran, and it belongs in your monitoring. And the runbook of day 1 is out of date: write down which WAR goes on a node.
</details>

## Exercise 4: The image, known-good

`Exercise 4 of 5` ●●●●○

The image you built in module 11 gets a second name that says what it is, and an archive that can be carried to another machine.

```bash
podman tag localhost/portal:1.0 localhost/portal:known-good
podman images --format '{{.ID}}  {{.Repository}}:{{.Tag}}' | grep 'portal:'
cd ~/portal-image
rm -f portal-1.0.tar
podman save -o portal-1.0.tar localhost/portal:1.0
sha256sum portal-1.0.tar > portal-1.0.tar.sha256
sha256sum -c portal-1.0.tar.sha256
ls -lh portal-1.0.tar | awk '{print $5}'
grep -q '^\*\.tar' .containerignore || printf '*.tar\n*.sha256\n' >> .containerignore
cd ~
```

**Expected:** the same image id for `portal:1.0` and `portal:known-good` (a tag is a second name, not a copy); `portal-1.0.tar: OK`; a size of several hundred MB.

**Why it matters.** `rm -f` before `podman save`: Podman does not overwrite an archive. The two new lines in `.containerignore`: without them the next build would send this archive of several hundred MB into the build context. And a tag can be moved to another image at any time; the checksum cannot.

## Exercise 5: Nothing delivered was changed

`Exercise 5 of 5` ●●●●●

```bash
sha256sum /opt/lab/kit/prebuilt/requests.war /opt/tomcat/staging/requests.war | cut -c1-64 | uniq | wc -l
C=$(sha256sum < /opt/lab/kit/prebuilt/requests-cluster.war | cut -c1-64)
for b in base base2; do [ "$(sudo cat /opt/tomcat/$b/webapps/requests.war | sha256sum | cut -c1-64)" = "$C" ] && echo "$b: the supplied cluster WAR"; done
[ "$(podman run --rm --entrypoint sha256sum localhost/portal:1.0 /usr/local/tomcat/webapps/requests.war | cut -c1-64)" = "$C" ] && echo "image: the supplied cluster WAR"
for b in base base2; do sudo tar -czf /opt/tomcat/backup/conf-$(date +%F-%H%M)-day3-$b.tgz -C /opt/tomcat/$b conf bin/setenv.sh; done
sudo chown tomcat:tomcat /opt/tomcat/backup/conf-*.tgz
```

**Expected:** `1`, then three lines: both nodes and the image run the supplied cluster WAR.

## Ticket LF-112: what you showed

| | What you showed |
|---|---|
| Load on two nodes | errors 0; slower than one node, because sessions are copied |
| A node stops under load | the portal ran on, with few or no errors |
| One person, seen closely | stayed signed in, and his request was there |
| A cluster that only *looks* like one | found without stopping anything, and fixed |
| The image | tagged `known-good` and archived, with a checksum |

## Before you move on

Answer from memory first. Then open the answers.

1. Someone asks for "a cluster for performance". What do you say?
2. How do you test that a cluster copies sessions, without stopping a node?
3. `portal:1.0` and `portal:known-good` show the same image id. What is a tag?

<details><summary>Answers</summary>

1. Two nodes on one machine did not make the portal faster: they share the same processor and add the work of copying sessions. The second node is for the night when one stops.
2. Sign in on one node directly and show that session's cookie to the other node. It must know the session.
3. A second name for the same image, not a copy. It can be moved to another image at any time, which is why the archive has a checksum.

</details>

## Check your work

```bash
lab check m12
```

**Expected:** `PASS  module 12: every check passed`.

## Recap of day 3
- Measure, change one thing, measure again. The pool's `maxIdle` was worth more than any amount of memory.
- A second node is for availability. It needs sticky sessions at the proxy, a member list, and the supplier's cluster WAR.
- A cluster must be tested by taking a session from one node to the other, not by looking at service states.
- An image is built from a file that anyone can read, holds no password, and does not run as root.

Still wrong: the two nodes were built by hand, twice, on one machine. Tomorrow they come from the image.

## Clean-up
Nothing to remove. Keep `~/perf` and `~/portal-image`.

## Troubleshooting
| Symptom | Cause | Fix |
|---|---|---|
| many errors in `cluster.jtl` with `ORA-12516` | a pool has `maxIdle` below `maxTotal`, or both pools together exceed ten | module 10, Exercise 1, on both nodes |
| every sample of `failover.jtl` fails after the stop | the nodes are not a cluster (member list, or the delivered WAR on a node) | the break-fix above; module 10, Exercise 5 |
| `tomcat2` is `inactive` after a change to its `Receiver` port; the journal says `Unable to start cluster` | the port is not in the member list, so the node cannot tell which member it is. Tomcat ends with status 0, so systemd does not restart it | put the port back to one of the list (4004, 4005) |
| a few sign-ins hang for 30 seconds right after a restart | both nodes were restarted at once | restart one at a time (Exercise 1) |
| `signin: command not found` | the functions were defined in another terminal | define them again (Exercise 3) |
| `podman save`: `file exists` | the archive is there already | `rm -f portal-1.0.tar` first |
| `node 2 knows this session: 0` after the fix | node 2 was not restarted, or 25 seconds were not enough for it to join | `sudo journalctl -u tomcat2 -n 30`; try again |

---

[← Module 11](../m11/README.md) · [All modules](../README.md) · [Module 13 →](../m13/README.md)
