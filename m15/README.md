# Module 15: A container that can do less

> **Ticket LF-115** · from: the security officer
> "Assume somebody gets into a portal container. What can they do there? I want the answer to be: very little."
> **Done when:** both nodes run without root, without capabilities, with a read-only file system and limits, each reports its own health, and the image has been scanned (Exercises 1 to 5).

**Time:** 1.5 hours · **Day 4, session 3**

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
  class T1,T2 today
  class PX,LDAP,DB,MQ,W there
  class B later
  classDef today fill:#FEF3C7,stroke:#F59E0B,color:#1B1444
  classDef there fill:#E0E7FF,stroke:#4F46E5,color:#1B1444
  classDef later fill:#F8FAFC,stroke:#CBD5E1,color:#94A3B8,stroke-dasharray:4
  classDef bad fill:#FEE2E2,stroke:#DC2626,color:#1B1444
  classDef good fill:#DCFCE7,stroke:#16A34A,color:#1B1444
```

*In words: the pieces are those of module 14. Today the two nodes are made again, one at a time, with almost every right taken away.*


## Your route

```mermaid
%%{init: {"flowchart": {"htmlLabels": false}, "themeVariables": {"fontFamily": "arial"}}}%%
flowchart LR
  E1["1 · Scan<br/>the image<br/>you ship"] --> E2["2 · What a node<br/>may do today"] --> E3["3 · Take it away,<br/>on node 2"] --> E4["4 · Node 1,<br/>and proof"] --> E5["5 · A limit you<br/>do not get"]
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
- Scan an image archive for known vulnerabilities, without the internet, and read the result.
- Take away what a container does not need: capabilities, new privileges, a writable file system, unlimited memory and processes.
- Give a container a health check, and know what "Up" does not tell you.
- Replace the nodes of a running cluster one at a time.

## Starting state
Module 14 is done.

```bash
lab check m14 | tail -1
```

**Expected:** `PASS  module 14: every check passed`.

## Exercise 1: Scan the image you ship

`Exercise 1 of 5` ●○○○○

> **Predict first.** The scanner will report findings rated HIGH. Where do you expect them: in what you added to the image, or in the base image under it?

The scanner reads the archive of module 12, the exact file you would hand over. Its database of known vulnerabilities is on this machine; nothing is fetched.

```bash
scan=(trivy image --input ~/portal-image/portal-1.0.tar --cache-dir /opt/lab/trivy-cache --skip-db-update --skip-java-db-update --offline-scan
  --scanners vuln --severity HIGH,CRITICAL --quiet)
"${scan[@]}" > ~/portal-stack/scan-1.0.txt 2>/dev/null
grep -B2 '^Total:' ~/portal-stack/scan-1.0.txt | grep -vE '^(=+|--)?$'
echo "different vulnerabilities: $(grep -oE 'CVE-[0-9]+-[0-9]+' ~/portal-stack/scan-1.0.txt | sort -u | wc -l)"
grep -c '│   jar    │        0        │' ~/portal-stack/scan-1.0.txt
```

**Expected:** a few places with a `Total:` line each. On the test machine: the operating system packages of the base image (`ubuntu`) with 2 HIGH, and one helper program of the base image (`usr/bin/pebble`) with 5 HIGH; no CRITICAL; and 40 Java libraries (Tomcat's, the portal's, the database driver) with 0; 6 different vulnerabilities in all. Your numbers are those of the database on your machine.

Read the file (`less ~/portal-stack/scan-1.0.txt`). For each finding it names the package, the installed version and the version that fixes it.

**Why it matters.** Every finding here is in the *base image*, not in what you added. The fix is not a patch inside the container: it is a rebuild on a newer base image, a new tag, a new scan, and a replacement of the containers, which is exactly what this stack makes cheap. A scan is a date-stamped answer: the same image has more findings next month. Scan on a schedule, not once.

## Exercise 2: What a node may do today

`Exercise 2 of 5` ●●○○○

```bash
podman exec portal2 sh -c 'id -un; grep -E "^CapBnd|^NoNewPrivs" /proc/1/status; touch /usr/local/tomcat/webapps/x && echo "the application folder: writable"; cat /sys/fs/cgroup/memory.max /sys/fs/cgroup/pids.max'
podman exec portal2 rm /usr/local/tomcat/webapps/x
```

**Expected:** `portal` (not root: module 11); a `CapBnd` that is not zero; `NoNewPrivs: 0`; `the application folder: writable`; `max` for memory, and `2048` for processes. Somebody who gets in as `portal` can replace the application the node serves (Tomcat's own program folders belong to root; `webapps` does not), fill the memory of the whole machine, and keep any privilege a faulty program would hand out.

## Exercise 3: Take it away, on node 2

`Exercise 3 of 5` ●●●○○

```mermaid
%%{init: {"flowchart": {"htmlLabels": false}, "themeVariables": {"fontFamily": "arial"}}}%%
flowchart LR
  A["node 2 is<br/>removed<br/>and made<br/>again,<br/>hardened"] --> B{"node 2<br/>healthy?"}
  B -->|"yes"| C["node 1 is<br/>removed<br/>and made<br/>again,<br/>hardened"] --> D["both hardened:<br/>people worked<br/>throughout"]
  B -->|"no"| F["stop here.<br/>Node 1<br/>still serves,<br/>unchanged"]
  class A,C today
  class D good
  class F bad
  classDef today fill:#FEF3C7,stroke:#F59E0B,color:#1B1444
  classDef there fill:#E0E7FF,stroke:#4F46E5,color:#1B1444
  classDef later fill:#F8FAFC,stroke:#CBD5E1,color:#94A3B8,stroke-dasharray:4
  classDef bad fill:#FEE2E2,stroke:#DC2626,color:#1B1444
  classDef good fill:#DCFCE7,stroke:#16A34A,color:#1B1444
```

*In words: a container's options are fixed when it is made, so hardening means making it again. One node at a time: the other keeps serving, and a mistake hits one node only.*


A container's options are fixed when it is made. Hardening a node means making it again. Node 2 first; node 1 keeps serving.

```bash
NET=$(podman network inspect portal-net --format '{{(index .Subnets 0).Subnet}}' | cut -d. -f1-3)
hnode() { podman rm -f $1 >/dev/null 2>&1
  local run=(podman run -d --name $1 --hostname $1 --network portal-net --ip $NET.$2 --restart=always
    --env-file ~/portal-stack/portal.env -e JVM_ROUTE=$1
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
    localhost/portal:1.0)
  "${run[@]}"; }
hnode portal2 102; sleep 25
podman ps --filter name=portal2 --format '{{.Names}}  {{.Status}}'
```

**Expected:** a container id, and `portal2  Up 25 seconds (starting)`.

| Option | Takes away |
|---|---|
| `--read-only` | writing anywhere in the container, except volumes and the three `--tmpfs` folders (in memory, gone at stop) |
| `--cap-drop=ALL` | every capability: the pieces of root's power |
| `--security-opt no-new-privileges` | gaining privileges later, for instance through a set-uid program |
| `--memory 768m` | memory beyond 768 MB: the node is stopped, not the machine (the JVM's heap is 512 MB) |
| `--pids-limit 256` | more than 256 processes and threads |
| `--health-cmd ...` | nothing: it adds the node's own answer to "are you working?" |

### Break-fix challenge
The container is `Up`. Is the portal?

```bash
for i in 1 2 3 4 5 6; do curl -sk -o /dev/null -w '%{http_code} ' https://localhost:8443/requests/; done; echo
sleep 45
podman ps --filter name=portal --format '{{.Names}}  {{.Status}}' | sort
```

**Expected:** a mix of `200` and `404` (on the test run `200 200 404 200 404 404`): about every second visitor gets "not found". And the status says it: `portal2  Up About a minute (unhealthy)`. The proxy keeps sending people to node 2, because for a proxy a `404` is an answer, not a failure. Find the reason before you open the fix; node 2 logs it at its start.

**The case file.** Fill in the last line before you open the fix.

| | What you have |
|---|---|
| **The symptom** | about every second visitor gets `404` |
| **What Podman says** | `portal2  Up About a minute (unhealthy)` |
| **What changed** | node 2 was made again, with a read-only file system |
| **Where to look** | what node 2 said while starting |
| **Your suspect** | ................................................ |

<details><summary>The fix</summary>

```bash
podman logs portal2 2>&1 | grep -E 'SEVERE|WARNING' | cut -c1-160 | head -3
grep -o 'unpackWARs="[a-z]*"' ~/portal-stack/conf/server.xml
```

**Expected:** `SEVERE ... Exception fixing docBase for context [/requests]`, and `unpackWARs="true"`. Tomcat wants to unpack the WAR into `webapps/`, and `webapps/` is read-only now. That refusal is the protection working; the settings must stop asking for it. Tomcat can serve the portal straight from the packed WAR:

```bash
sed -i 's/unpackWARs="true"/unpackWARs="false"/' ~/portal-stack/conf/server.xml
hnode portal2 102; sleep 25
podman logs portal2 2>&1 | grep -c 'SEVERE' || true
for i in 1 2 3 4 5 6; do curl -sk -o /dev/null -w '%{http_code} ' https://localhost:8443/requests/; done; echo
podman healthcheck run portal2 </dev/null && echo "portal2 says: healthy"
```

**Expected:** `0`; six times `200`; `portal2 says: healthy`.

`Up` means the process runs. It did, the whole time, serving 404. Only a check that asks for a real page told the truth. Note also what the health check does *not* do: it did not stop the proxy from using the node. It is a signal for you and your monitoring.

```mermaid
%%{init: {"flowchart": {"htmlLabels": false}, "themeVariables": {"fontFamily": "arial"}}}%%
flowchart LR
  U["Up"] --> U1["the process<br/>runs"]
  H["healthy"] --> H1["a real page<br/>answered<br/>the health<br/>check"]
  P["the proxy sends<br/>people there"] --> P1["the node<br/>answered at all:<br/>a 404 is<br/>an answer"]
  class U1,P1 bad
  class H1 good
  classDef today fill:#FEF3C7,stroke:#F59E0B,color:#1B1444
  classDef there fill:#E0E7FF,stroke:#4F46E5,color:#1B1444
  classDef later fill:#F8FAFC,stroke:#CBD5E1,color:#94A3B8,stroke-dasharray:4
  classDef bad fill:#FEE2E2,stroke:#DC2626,color:#1B1444
  classDef good fill:#DCFCE7,stroke:#16A34A,color:#1B1444
```

*In words: three words that sound alike and mean different things. Only the health check asked for a real page, so only it told the truth.*

</details>

## Exercise 4: Node 1, and proof

`Exercise 4 of 5` ●●●●○

Node 2 is back and healthy. Now node 1, the same way; then look at what a node may do now.

```bash
hnode portal1 101; sleep 45
podman ps --filter name=portal --format '{{.Names}}  {{.Status}}' | sort
podman exec portal1 sh -c 'id -un; grep -E "^CapBnd|^NoNewPrivs" /proc/1/status; touch /usr/local/tomcat/webapps/x 2>&1; touch /tmp/x && echo "/tmp: writable (memory)"; cat /sys/fs/cgroup/memory.max /sys/fs/cgroup/pids.max'
podman stats --no-stream --format '{{.Name}}  {{.MemUsage}}  threads: {{.PIDs}}' portal1 portal2
```

**Expected:** both nodes `(healthy)`, the proxy `Up`. Then: `portal`; `CapBnd: 0000000000000000`; `NoNewPrivs: 1`; `Read-only file system`; `/tmp: writable (memory)`; `805306368` (768 MB) and `256`. Each node uses about 300 MB and about 50 threads: well inside its limits.

People kept working while you did this: sign in, and see that the cluster is whole.

```bash
J=~/perf/stack.jar; rm -f $J
curl -sk -c $J -b $J -o /dev/null https://localhost:8443/requests/portal/home
curl -sk -c $J -b $J -o /dev/null -w 'sign-in: %{http_code}\n' --data-urlencode j_username=alice --data-urlencode "j_password@$HOME/perf/alice.pass" https://localhost:8443/requests/j_security_check
S=$(awk '$6=="JSESSIONID"{print $7}' $J); HERE=${S##*.}; [ "$HERE" = portal1 ] && OTHER=portal2 || OTHER=portal1
echo "signed in on $HERE; $OTHER knows the session: $(podman exec $OTHER curl -s -H "Cookie: JSESSIONID=$S" http://localhost:8080/requests/portal/home | grep -c 'My requests' || true)"
```

**Expected:** `sign-in: 302` and `... knows the session: 1`.

## Exercise 5: A limit this machine does not give you

`Exercise 5 of 5` ●●●●●

> **Predict first.** You are not root. Which of these limits can Podman set for your containers: memory, number of processes, processor time?

```bash
podman run --rm --cpus 1 docker.io/library/debian:12-slim true 2>&1 | grep -o 'controller `cpu` is not available' || true
podman info --format 'a container of yours can be limited in: {{.Host.CgroupControllers}}'
```

**Expected:** ``controller `cpu` is not available``, and `[memory pids]`. Without root, Podman can only set the limits the system administrator has handed to your user. On this machine that is memory and the number of processes, not processor time. Know this before you promise a CPU limit: ask for it (`Delegate=` in the systemd unit of user sessions), or run that container with root's Podman.

## Ticket LF-115: what changed

| Somebody gets into a node | This morning | Now |
|---|---|---|
| The user | `portal`, not root | `portal`, not root |
| Capabilities | a set that is not zero | none |
| Gaining new privileges | possible | switched off |
| The file system | writable: the application could be replaced | read-only; `/tmp` is memory |
| Memory, processes | no limit, 2048 | 768 MB, 256 |
| Health |  | each node reports its own |
| The image |  | scanned; the findings are in the base image |

## Before you move on

Answer from memory first. Then open the answers.

1. A scan finds HIGH vulnerabilities in the base image. What is the fix?
2. A container is `Up` and serves `404` to every second visitor. Which signal told the truth?
3. Does an unhealthy node stop getting visitors from the proxy?

<details><summary>Answers</summary>

1. Not a patch inside the container: a rebuild on a newer base image, a new tag, a new scan, and a replacement of the containers.
2. The health check, which asks for a real page: `(unhealthy)`. `Up` only means the process runs.
3. No. The health check is a signal for you and your monitoring; for the proxy a `404` is an answer.

</details>

## Check your work

```bash
lab check m15
```

**Expected:** `PASS  module 15: every check passed`.

## Clean-up
Nothing to remove.

## Troubleshooting
| Symptom | Cause | Fix |
|---|---|---|
| a node is `(unhealthy)`, the portal answers `404` there | the WAR cannot be unpacked on a read-only file system | the break-fix above |
| a node is `(starting)` for long | the first 20 seconds do not count, then a check every 10 seconds, and three must fail | wait a minute; `podman healthcheck run portal1; echo $?` |
| `Error: ... controller cpu is not available` | a `--cpus` option | leave it out (Exercise 5) |
| a node ends at once with status 137 | the memory limit is below what the JVM needs | `--memory` must be well above `-Xmx` (512 MB) |
| `502` after a node was made again | the node was made without `--ip` | make it with `hnode NAME 101` or `102` |
| the scan prints nothing | the archive of module 12 is missing | `ls -lh ~/portal-image/portal-1.0.tar`; module 12, Exercise 4 |

---

[← Module 14](../m14/README.md) · [All modules](../README.md) · [Module 16 →](../m16/README.md)
