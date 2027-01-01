# Module 20: The broker was restarted at lunch

> **Ticket LF-120** · from: the payroll team
> "The broker was restarted at lunch. Did we lose an approval, or get one twice?"
> **Done when:** the queue is empty, no event is left waiting, and each approval has exactly one notification (Exercise 4).

**Time:** 1.25 hours · **Day 5, session 4**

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
  class MQ,W,DB today
  class PX,T1,T2,LDAP there
  class B later
  classDef today fill:#FEF3C7,stroke:#F59E0B,color:#1B1444
  classDef there fill:#E0E7FF,stroke:#4F46E5,color:#1B1444
  classDef later fill:#F8FAFC,stroke:#CBD5E1,color:#94A3B8,stroke-dasharray:4
  classDef bad fill:#FEE2E2,stroke:#DC2626,color:#1B1444
  classDef good fill:#DCFCE7,stroke:#16A34A,color:#1B1444
```

*In words: today is about the path of an approval after the manager's click: the database, the broker, payroll's worker. The broker is restarted and stopped on the way.*


## Your route

```mermaid
%%{init: {"flowchart": {"htmlLabels": false}, "themeVariables": {"fontFamily": "arial"}}}%%
flowchart LR
  E1["1 · Sent is not<br/>delivered"] --> E2["2 · The restart<br/>at lunch"] --> E3["3 · The broker<br/>is down<br/>at the click"] --> E4["4 · Lost?<br/>Twice?"]
  class E1,E2,E4 there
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
- Know the three places an approval can be: the outbox, the queue, payroll's table.
- See what a broker restart does to a message, and what a stopped broker does to a publish.
- Answer "lost?" and "twice?" with a query, not with a feeling.

## Starting state
`Dock light` was approved in module 19 and not published. Payroll's worker is not running.

```bash
lab check m19 | tail -1
PORTAL_PW=$(lab passwords | awk '$1=="portal_lab"{print $2}')
cd ~/payroll && . ./worker-env.local && cd ~
where() { echo "queue: $(cd ~/payroll && bash scripts/browse-queue.sh 2>/dev/null | tail -1 | grep -o '[0-9]*$')"
  sqlplus -s /nolog <<SQL
set sqlblanklines on
connect portal_lab/"$PORTAL_PW"@//localhost:1521/FREEPDB1
set feedback off
select (select count(*) from request_outbox where status='PENDING') as waiting,
       (select count(*) from request_outbox where status='SENT') as sent,
       (select count(*) from request_notifications) as notified from dual;
SQL
}
where
```

**Expected:** `PASS  module 19: every check passed`; `queue: 0`; `WAITING` 1; `SENT` equal to `NOTIFIED`.

## Exercise 1: Sent is not delivered

`Exercise 1 of 4` ●○○○

```mermaid
%%{init: {"flowchart": {"htmlLabels": false}, "themeVariables": {"fontFamily": "arial"}}}%%
flowchart LR
  P1["place 1:<br/>the outbox<br/>in the database<br/>WAITING"] -->|"Publish next event"| P2["place 2:<br/>the queue<br/>in the broker,<br/>on disk<br/>SENT"] -->|"payroll's worker"| P3["place 3:<br/>payroll's table<br/>NOTIFIED"]
  class P1,P2,P3 today
  classDef today fill:#FEF3C7,stroke:#F59E0B,color:#1B1444
  classDef there fill:#E0E7FF,stroke:#4F46E5,color:#1B1444
  classDef later fill:#F8FAFC,stroke:#CBD5E1,color:#94A3B8,stroke-dasharray:4
  classDef bad fill:#FEE2E2,stroke:#DC2626,color:#1B1444
  classDef good fill:#DCFCE7,stroke:#16A34A,color:#1B1444
```

*In words: an approval is always in exactly one of three places: waiting in the outbox, sent and waiting in the queue, or recorded by payroll. Each step moves it one place to the right, and the counts tell you where it is.*


In Firefox, as `bob`: press **Publish next event**.

```bash
where
```

**Expected:** `queue: 1`, `WAITING` 0, and `SENT` one more than `NOTIFIED`. The portal has done its part. Payroll knows nothing yet: the approval is in the queue, the third place.

## Exercise 2: The restart at lunch

`Exercise 2 of 4` ●●○○

> **Predict first.** One message is in the queue. The broker is restarted. How many messages are in the queue afterwards?

```bash
sudo systemctl restart activemq; sleep 15
systemctl is-active activemq
where
```

**Expected:** `active`, and `queue: 1`. The message was on disk, not only in memory: the broker stores what it has accepted, and a restart does not lose it. Now payroll's worker comes back from lunch:

```bash
cd ~/payroll && (timeout 15 bash scripts/run-worker.sh 2>/dev/null || true); cd ~
where
```

**Expected:** `Notification recorded (or already present): request ...`; `queue: 0`; `SENT` equal to `NOTIFIED`.

## Exercise 3: The broker is down when the manager presses the button

`Exercise 3 of 4` ●●●○

In Firefox: as `charlie`, create `Hand scanner` with the details `The old one drops the connection`; as `bob`, approve it.

### Break-fix challenge
```bash
sudo systemctl stop activemq; sleep 3
```

> **Predict first.** The broker is stopped, and bob presses the button. Is his approval lost, sent half-way, or safe? Where is it?

As `bob`, press **Publish next event**.

```bash
where
```

**Expected:** the portal answers `Operation failed. Check Oracle/LDAP/ActiveMQ connectivity and Tomcat logs. Pending events remain retryable.` `queue:` is empty (nobody to ask), `WAITING` is 1. Is the approval lost? Say where it is, and what must happen, before you open the fix.

**The case file.** Fill in the last line before you open the fix.

| | What you have |
|---|---|
| **The symptom** | `Operation failed. ... Pending events remain retryable.` |
| **The queue** | nobody to ask: the broker is down |
| **The database** | `WAITING` is 1 |
| **Say** | where the approval is, and what must happen |
| **Your suspect** | ................................................ |

<details><summary>The fix</summary>

It is where it was written together with the decision: in the outbox, `PENDING`. Nothing is lost, and nothing is half-sent. Start the broker and publish again:

```bash
sudo systemctl start activemq; sleep 15
```

As `bob`, press **Publish next event** once more.

```bash
where
cd ~/payroll && (timeout 15 bash scripts/run-worker.sh 2>/dev/null || true); cd ~
```

**Expected:** `One event published to ActiveMQ.`; `queue: 1`, `WAITING` 0; then the worker's line for the request.

The publish is retried by a person here. In production a timer would do it; the principle is the same: the outbox row stays `PENDING` until the broker has said yes.
</details>

## Exercise 4: Lost? Twice?

`Exercise 4 of 4` ●●●●

A worker can receive the same message twice (a crash after its work and before its "done"). You cannot make the broker do that on request, so this lab does not show a second delivery. What you can show is the count, and the rule that would stop a second notification:

```bash
cd ~/payroll && (timeout 8 bash scripts/run-worker.sh 2>/dev/null || true); cd ~
{ echo "Message check, $(date '+%F %H:%M')"; where
sqlplus -s /nolog <<SQL
set sqlblanklines on
connect portal_lab/"$PORTAL_PW"@//localhost:1521/FREEPDB1
set feedback off
select (select count(*) from employee_requests where status='APPROVED') as approved,
       (select count(*) from request_notifications) as notified,
       (select count(*) from (select request_id from request_notifications group by request_id having count(*) > 1)) as twice
from dual;
column table_name format a24
column constraint_name format a22
select table_name, constraint_name, constraint_type from user_constraints
where table_name in ('REQUEST_OUTBOX','REQUEST_NOTIFICATIONS') and constraint_type in ('P','U') order by 1, 3;
SQL
} | tee ~/handover/04-messages.txt
```

**Expected:** no new line from the worker (the queue was empty); `queue: 0`; `WAITING` 0; `APPROVED` equal to `NOTIFIED`; `TWICE` 0.

The last query lists the rules: one event per request in the outbox (a `U`, unique), and the event's id as the key of payroll's table (a `P`, primary key).


```mermaid
%%{init: {"flowchart": {"htmlLabels": false}, "themeVariables": {"fontFamily": "arial"}}}%%
flowchart LR
  M1["the message,<br/>event id E"] --> W["payroll's worker"]
  M2["the SAME<br/>message again<br/>(after a crash)"] --> W
  W --> T{"payroll's table:<br/>is id E there<br/>already?<br/>(primary key)"}
  T -->|"no"| R["notification<br/>recorded"]
  T -->|"yes"| A["already present:<br/>nothing<br/>written twice"]
  class T today
  class R,A good
  classDef today fill:#FEF3C7,stroke:#F59E0B,color:#1B1444
  classDef there fill:#E0E7FF,stroke:#4F46E5,color:#1B1444
  classDef later fill:#F8FAFC,stroke:#CBD5E1,color:#94A3B8,stroke-dasharray:4
  classDef bad fill:#FEE2E2,stroke:#DC2626,color:#1B1444
  classDef good fill:#DCFCE7,stroke:#16A34A,color:#1B1444
```

*In words: the broker may deliver a message twice. Payroll's table takes each event id once, so a second delivery changes nothing.*


**Why "twice" cannot happen here.** Not because the broker promises it; it does not. Each event has an id, and payroll's table accepts each id once: that is the primary key you just listed, and it is why the worker says `Notification recorded (or already present)`. Delivery "at least once" plus a receiver that ignores what it already has gives "exactly once" where it counts. That answer goes to the payroll team, with the three numbers.

## Ticket LF-120: your answer to payroll

| Payroll asked | Your answer, with the evidence |
|---|---|
| "did we lose an approval?" | No. The queue kept its message through the restart, because it is on disk. With the broker down, the approval stayed in the outbox, `PENDING`, until it could be published |
| "did we get one twice?" | No. `TWICE` 0, and the rule behind it: the event's id is the primary key of payroll's table |
| now | queue 0, `WAITING` 0, `APPROVED` equal to `NOTIFIED` |

## Before you move on

Answer from memory first. Then open the answers.

1. Name the three places an approval can be.
2. The broker is down when the manager publishes. What happens to the event?
3. Does the broker promise never to deliver a message twice?

<details><summary>Answers</summary>

1. The outbox in the database (waiting), the queue in the broker (sent), payroll's table (notified).
2. Nothing: its outbox row stays `PENDING` and the publish is tried again later.
3. No. The protection is the event's id as primary key in payroll's table: each id is accepted once.

</details>

## Check your work

```bash
~/handover/smoke.sh | tail -1
lab check m20
```

**Expected:** `PASS  smoke test, ...` and `PASS  module 20: every check passed`.

## Clean-up
Nothing to remove.

## Troubleshooting
| Symptom | Cause | Fix |
|---|---|---|
| `queue:` shows nothing | the broker is stopped | `sudo systemctl start activemq`, wait 15 seconds |
| the publish fails although the broker runs | the broker was started seconds ago | wait, press again |
| `WAITING` stays 1 | nobody pressed **Publish next event** after the broker came back | press it |
| the worker prints nothing | the queue is empty | `where` |

---

[← Module 19](../m19/README.md) · [All modules](../README.md) · [Module 21 →](../m21/README.md)
