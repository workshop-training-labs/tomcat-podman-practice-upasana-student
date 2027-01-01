# Module 22: Faster than Thursday, or not?

> **Ticket LF-122** · from: the internal auditor
> "Faster than Thursday, or not? Numbers, and the configuration you keep."
> **Done when:** results from before and after exist, and the running configuration is the one you chose (Exercises 1 to 3).

**Time:** 1.25 hours · **Day 5, session 6**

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

*In words: nothing new is built. Today the two nodes are measured under two configurations, and you decide from numbers which one stays.*


## Your route

```mermaid
%%{init: {"flowchart": {"htmlLabels": false}, "themeVariables": {"fontFamily": "arial"}}}%%
flowchart LR
  E1["1 · Measure B"] --> E2["2 · Roll<br/>back to A,<br/>measure A"] --> E3["3 · Decide"]
  class E1,E2,E3 there
  classDef today fill:#FEF3C7,stroke:#F59E0B,color:#1B1444
  classDef there fill:#E0E7FF,stroke:#4F46E5,color:#1B1444
  classDef later fill:#F8FAFC,stroke:#CBD5E1,color:#94A3B8,stroke-dasharray:4
  classDef bad fill:#FEE2E2,stroke:#DC2626,color:#1B1444
  classDef good fill:#DCFCE7,stroke:#16A34A,color:#1B1444
```



Where you see **Predict first**, say your answer aloud or write it down *before* you run the command. Being wrong first is how this sticks.

## Objectives
- Compare two configurations fairly: same day, same machine, warm, more than one run.
- Practise the roll-back of module 21 as a routine step, not as an emergency.
- Decide, and write down why. "No measurable difference" is a result.

## Starting state
Both nodes run configuration **B** (`portal-b.env`, `-Xms512m`). Configuration **A** is `portal.env` (`-Xms256m`).

```bash
lab check m21 | tail -1
jtl-summary ~/perf/stack.jtl
```

**Expected:** `PASS  module 21: every check passed`, and Thursday's baseline (configuration A, day 4): on the test machine a median of 4 ms and 95 of 100 within 13 ms.

Thursday's numbers are from another day, after other work. They are a reference, not one side of the comparison. Both sides are measured today.

## Exercise 1: Measure B

`Exercise 1 of 3` ●○○

> **Predict first.** A node has just started. Will its first load run be as fast as its second?

```mermaid
%%{init: {"flowchart": {"htmlLabels": false}, "themeVariables": {"fontFamily": "arial"}}}%%
flowchart LR
  subgraph B["configuration B · -Xms512m"]
    direction LR
    BW["warm-up run<br/>thrown away"] --> B1["run b1"] --> B2["run b2"]
  end
  subgraph A["configuration A · -Xms256m"]
    direction LR
    AW["warm-up run<br/>thrown away"] --> A1["run a1"] --> A2["run a2"]
  end
  B --> R["roll back,<br/>one node<br/>at a time"] --> A
  class BW,AW later
  class B1,B2,A1,A2 today
  classDef today fill:#FEF3C7,stroke:#F59E0B,color:#1B1444
  classDef there fill:#E0E7FF,stroke:#4F46E5,color:#1B1444
  classDef later fill:#F8FAFC,stroke:#CBD5E1,color:#94A3B8,stroke-dasharray:4
  classDef bad fill:#FEE2E2,stroke:#DC2626,color:#1B1444
  classDef good fill:#DCFCE7,stroke:#16A34A,color:#1B1444
```

*In words: both configurations are measured today, the same way: one warm-up run that does not count, then two runs that do. Thursday's numbers are only a reference.*


A node that has just started is slow for its first thousands of requests (the JVM compiles what is used often). So: one run to warm up, thrown away, then two that count.

```bash
run() { rm -f ~/perf/$1.jtl; (cd ~/perf && jmeter -n -t /opt/lab/jmeter/portal-read.jmx -q load.properties -Jthreads=100 -Jloops=200 -Jramp=10 -l $1.jtl -j /dev/null | grep '^summary =' | sed "s/^summary =/$1:/"); }
run warm-b; run b1; run b2
```

**Expected:** three lines, each with `Err:     0 (0.00%)`. Look at `Avg` and `Max` of the warm-up run against the two after it (test machine: average 10 ms, then 2 and 1).

## Exercise 2: Roll back to A, and measure A

`Exercise 2 of 3` ●●○

The roll-back of module 21, one node at a time, while the portal stays up:

```bash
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
  "${run[@]}" >/dev/null; }
rollout() { hnode portal2 102 $1; sleep 40; hnode portal1 101 $1; sleep 40
  for c in portal1 portal2; do echo "$c: $(podman exec $c sh -c 'tr "\0" " " < /proc/1/cmdline' </dev/null | grep -o '\-Xms[0-9a-z]*') $(podman healthcheck run $c >/dev/null 2>&1 </dev/null && echo healthy || echo NOT-HEALTHY)"; done; }
rollout ~/portal-stack/portal.env
run warm-a; run a1; run a2
```

**Expected:** both nodes `-Xms256m healthy`; three lines with `Err:     0 (0.00%)`.

## Exercise 3: Decide

`Exercise 3 of 3` ●●●

> **Predict first.** Before you look at the numbers: how large must the difference between A and B be to convince you? Write that number down now.

```mermaid
%%{init: {"flowchart": {"htmlLabels": false}, "themeVariables": {"fontFamily": "arial"}}}%%
flowchart TD
  N["the noise:<br/>how far apart<br/>are b1 and b2?<br/>and a1 and a2?"] --> Q{"is the difference<br/>between A<br/>and B<br/>larger than<br/>the noise,<br/>in both runs?"}
  Q -->|"no"| S["there is no<br/>measured<br/>difference:<br/>say so, and<br/>choose for<br/>another reason"]
  Q -->|"yes"| K["keep the<br/>faster one"]
  class N today
  class S,K good
  classDef today fill:#FEF3C7,stroke:#F59E0B,color:#1B1444
  classDef there fill:#E0E7FF,stroke:#4F46E5,color:#1B1444
  classDef later fill:#F8FAFC,stroke:#CBD5E1,color:#94A3B8,stroke-dasharray:4
  classDef bad fill:#FEE2E2,stroke:#DC2626,color:#1B1444
  classDef good fill:#DCFCE7,stroke:#16A34A,color:#1B1444
```

*In words: two runs of the same configuration never agree exactly; that gap is the noise. A difference between A and B counts only if it is larger than the noise.*


```bash
jtl-summary ~/perf/b1.jtl ~/perf/b2.jtl ~/perf/a1.jtl ~/perf/a2.jtl
```

**Expected:** four results without errors. Read them like this:

1. How far apart are `b1` and `b2`, and `a1` and `a2`? That is the noise: the difference between two runs of the *same* configuration.
2. Is the difference between A and B larger than the noise?

On the test machine the answer to 2 was no. 95 of 100 answers came within 7 and 3 ms with B, and within 10 and 2 ms with A (median 1 ms in all four): the two runs of one configuration differed more than A differed from B. That is the expected result for this change on this load: the heap never needed to grow much. If your numbers say the same, the honest sentence for the auditor is: "no measurable difference; we keep A, the configuration we know". A change that brings nothing is not kept: every difference from the known state is something the next person must understand.

If your numbers show B clearly ahead in both runs, keep B. It is your decision; the check only asks that what runs is what you wrote down.

```bash
CHOSEN=A        # your decision: A or B
WHY="no measurable difference between A and B; A is the known configuration"     # your reason, in your words
[ "$CHOSEN" = B ] && rollout ~/portal-stack/portal-b.env || true
{ echo "Performance, $(date '+%F %H:%M'), 100 users, 200 pages each, one machine, two runs per configuration after a warm-up run"
  echo "Thursday (A, day 4):"; jtl-summary ~/perf/stack.jtl | tail -n +2
  jtl-summary ~/perf/b1.jtl ~/perf/b2.jtl ~/perf/a1.jtl ~/perf/a2.jtl
  echo "chosen: $CHOSEN"; echo "because: $WHY"
  for c in portal1 portal2; do echo "$c runs with $(podman exec $c sh -c 'tr "\0" " " < /proc/1/cmdline' </dev/null | grep -o '\-Xms[0-9a-z]*')"; done
} | tee ~/handover/06-performance.txt | tail -5
~/handover/smoke.sh | tail -1
```

**Expected:** `chosen:` and `because:` as you wrote them, both nodes with the `-Xms` of your choice (`-Xms256m` for A, `-Xms512m` for B), and the smoke test passes.

### Break-fix challenge
A colleague reads your file and says: "B was faster on Thursday, I saw 3 ms somewhere. Switch it back on." No command this time. Answer from your evidence before you open the fix.

**The case file.** Fill in the last line before you open the fix.

| | What you have |
|---|---|
| **The claim** | "B was faster on Thursday, I saw 3 ms somewhere. Switch it back on." |
| **Your evidence** | four runs of today, in `06-performance.txt` |
| **Thursday's number** | from another day, after other work |
| **No command this time** | answer in sentences, from the evidence |
| **Your suspect** | ................................................ |

<details><summary>The fix</summary>

Three sentences, all in `06-performance.txt`:
- Thursday's run was configuration A; B did not exist before today.
- A single number from one run is inside the noise: today's two runs of the same configuration differ by about as much.
- Both configurations were measured today, warm, twice. The file says which one was kept and why. If the colleague has a load on which B wins, the roll-out is two commands (module 21) and the measurement is this module.

The fix for a disagreement about speed is never an opinion. It is a measurement both sides can repeat.
</details>

## Ticket LF-122: your answer to the auditor

| The auditor asked | Your answer |
|---|---|
| "faster than Thursday, or not?" | measured today, both ways, two runs each after a warm-up; on the test machine the two configurations differed less than two runs of the same one |
| "numbers" | `06-performance.txt`: four results without errors |
| "the configuration you keep" | the one you chose and wrote down, with your reason; it is the one that runs |

## Before you move on

Answer from memory first. Then open the answers.

1. Why is the first run after a start thrown away?
2. What is "the noise" in this module, and how did you measure it?
3. A colleague disagrees about which is faster. What settles it?

<details><summary>Answers</summary>

1. A JVM that has just started is slow for its first thousands of requests: it compiles what is used often. The warm-up run is not evidence.
2. The difference between two runs of the same configuration: `b1` against `b2`, `a1` against `a2`.
3. Not an opinion: a measurement both sides can repeat.

</details>

## Check your work

```bash
rm -f ~/perf/warm-a.jtl ~/perf/warm-b.jtl
lab check m22
```

**Expected:** `PASS  module 22: every check passed`.

## Clean-up
Done above: the warm-up runs are removed. They are not evidence.

## Troubleshooting
| Symptom | Cause | Fix |
|---|---|---|
| a run shows errors | a node was not healthy yet, or the database refused connections (module 09) | `podman ps`; wait; run again |
| `NOT-HEALTHY` after a roll-out | the node was asked too early | `podman healthcheck run portal1; echo $?` after a minute |
| the first run is much slower than the others | that is the warm-up | it is thrown away on purpose |
| the check says the running configuration is not the chosen one | `CHOSEN` and the roll-out do not agree | `rollout` with the file of your choice, or correct the line `chosen:` |

---

[← Module 21](../m21/README.md) · [All modules](../README.md) · [Module 23 →](../m23/README.md)
