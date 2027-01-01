# Module 08: Guided lab: the whole path, secured

> **Ticket LF-108** · from: the operations manager
> "Before I sign off day 2: show me one approved and one rejected request, end to end, over HTTPS. And show me what people see when the directory is away."
> **Done when:** one request is approved and delivered to payroll, one is rejected, nothing is left waiting, and you have seen and ended a directory outage (Exercises 2 to 5).

**Time:** 2.5 hours · **Day 2, session 4** · guided lab with recap

## Where you are

The whole portal. Today **every** amber piece is in play at once; only the second node is still to come.

```mermaid
%%{init: {"flowchart": {"htmlLabels": false}, "themeVariables": {"fontFamily": "arial"}}}%%
flowchart LR
  B([Browser])
  PX["Nginx proxy<br/>HTTPS"]
  T1["Tomcat<br/>+ the portal"]
  T2["Tomcat<br/>node 2"]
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
  class PX,T1,LDAP,DB,MQ,W today
  class B,T2 later
  classDef today fill:#FEF3C7,stroke:#F59E0B,color:#1B1444
  classDef there fill:#E0E7FF,stroke:#4F46E5,color:#1B1444
  classDef later fill:#F8FAFC,stroke:#CBD5E1,color:#94A3B8,stroke-dasharray:4
  classDef bad fill:#FEE2E2,stroke:#DC2626,color:#1B1444
  classDef good fill:#DCFCE7,stroke:#16A34A,color:#1B1444
```

*In words: no new piece today. You use every piece of days 1 and 2 together, end to end, and then take one of them away.*


## Your route

```mermaid
%%{init: {"flowchart": {"htmlLabels": false}, "themeVariables": {"fontFamily": "arial"}}}%%
flowchart LR
  E1["1 · Two<br/>requests<br/>from the depot"] --> E2["2 · One<br/>approved,<br/>one rejected"] --> E3["3 · Deliver it"] --> E4["4 · Roles hold<br/>over HTTPS"] --> E5["5 · The<br/>directory<br/>goes away"]
  class E1,E2,E3,E4 there
  class E5 bad
  classDef today fill:#FEF3C7,stroke:#F59E0B,color:#1B1444
  classDef there fill:#E0E7FF,stroke:#4F46E5,color:#1B1444
  classDef later fill:#F8FAFC,stroke:#CBD5E1,color:#94A3B8,stroke-dasharray:4
  classDef bad fill:#FEE2E2,stroke:#DC2626,color:#1B1444
  classDef good fill:#DCFCE7,stroke:#16A34A,color:#1B1444
```


The red step is where something breaks on purpose.

Where you see **Predict first**, say your answer aloud or write it down *before* you run the command. Being wrong first is how this sticks.

## Objectives
- Run the complete business path through every piece you built: proxy, Tomcat, directory, database, broker, worker.
- Read the state of one request in each place it passes.
- See that a rejection produces no message, and that roles hold over HTTPS.
- Experience an outage of one dependency and say exactly what still works.

## Starting state
Module 07 is done: everything runs, and the portal is reached over HTTPS only.

```bash
lab check m07 | tail -1
lab status
```

**Expected:** `PASS  module 07: every check passed`, and all five lines `running`.

From now on, use the Firefox bookmark **Portal (HTTPS, from module 07)**: `https://localhost/requests/`.

## Exercise 1: Two requests from the depot

`Exercise 1 of 5` ●○○○○

Sign in as `charlie` and create two requests:

| Title | Details |
|---|---|
| `Safety shoes` | `Size 43, for the loading bay` |
| `Second monitor` | `For the dispatch desk` |


**Expected:** `Request submitted.` twice; both in charlie's list as `PENDING`.

## Exercise 2: One approved, one rejected

`Exercise 2 of 5` ●●○○○

> **Predict first.** Bob approves one request and rejects the other. How many new rows will the outbox have: none, one or two?

```mermaid
%%{init: {"flowchart": {"htmlLabels": false}, "themeVariables": {"fontFamily": "arial"}}}%%
sequenceDiagram
  actor charlie
  actor bob
  participant P as proxy (HTTPS)
  participant T as Tomcat + the portal
  participant O as database
  participant Q as queue
  participant W as payroll's worker
  charlie->>P: two requests
  P->>T: passed on
  T->>O: two rows, PENDING
  bob->>T: approve one, reject one
  T->>O: APPROVED + outbox row · REJECTED, no outbox row
  bob->>T: Publish next event
  T->>Q: one message
  Q->>W: when the worker runs
  W->>O: notification written, outbox SENT
```

*In words: the day's whole chain in one picture: a request comes in over HTTPS, a manager decides, only the approval becomes a message, and payroll's worker closes the loop in the database.*


Sign out. Sign in as `bob`, open **Manage requests**. Approve `Second monitor`. Reject `Safety shoes`.

**Expected:** `Decision saved.` twice.

```bash
PORTAL_PW=$(lab passwords | awk '$1=="portal_lab"{print $2}')
sqlplus -s /nolog <<SQL
set sqlblanklines on
connect portal_lab/"$PORTAL_PW"@//localhost:1521/FREEPDB1
set linesize 130 pagesize 50
column title format a18
column status format a10
column employee_uid format a10
column decided_by format a10
select request_id, employee_uid, title, status, decided_by from employee_requests order by request_id;
select request_id, status from request_outbox order by created_at;
SQL
```

**Expected:** `Second monitor` is `APPROVED` by `bob` and has a new outbox row `PENDING`. `Safety shoes` is `REJECTED` by `bob` and has **no** outbox row.

**Why it matters.** Only an approval concerns payroll. The decision and its outbox row were written together, or not at all: there is no moment where the request is approved and the event is missing.

## Exercise 3: Deliver it

`Exercise 3 of 5` ●●●○○

On bob's page, press **Publish next event**.

Then let payroll's worker take it (15 seconds here; in real life it runs all day):

```bash
cd ~/payroll && . ./worker-env.local
bash scripts/browse-queue.sh 2>/dev/null | tail -1
timeout 15 bash scripts/run-worker.sh 2>/dev/null || true
bash scripts/browse-queue.sh 2>/dev/null | tail -1
cd ~
sqlplus -s /nolog <<SQL
set sqlblanklines on
connect portal_lab/"$PORTAL_PW"@//localhost:1521/FREEPDB1
select (select count(*) from request_outbox where status='PENDING') as waiting,
       (select count(*) from request_outbox where status='SENT') as sent,
       (select count(*) from request_notifications) as notified from dual;
SQL
```

**Expected:** `Messages observed (not consumed): 1`, the worker's line for the event, then `0`. In the database: `WAITING` 0, and `SENT` equal to `NOTIFIED`.

## Exercise 4: Roles hold over HTTPS

`Exercise 4 of 5` ●●●●○

In Firefox, signing out in between:

| Sign in as | Open | Expected |
|---|---|---|
| `charlie` | `https://localhost/requests/manage/home` | Access denied (403) |
| `guest` | Sign in to the portal | Access denied (403) |
| nobody (a private window) | `https://localhost/requests/portal/home` | the sign-in page, never the data |


```bash
curl -sk -o /dev/null -w 'not signed in: %{http_code}\n' https://localhost/requests/portal/home
curl -sk https://localhost/requests/portal/home | grep -c 'j_security_check'
```

**Expected:** `not signed in: 200` and `1`: the answer is the sign-in form, not the page.

## Exercise 5: The directory goes away

`Exercise 5 of 5` ●●●●●

> **Predict first.** The directory stops. Alice types her correct password. What does the page tell her?

The network team "restarts something". Stop the LDAP server, then try to sign in as `alice` in Firefox.

```bash
lab ldap stop
lab status | sed -n 2p
curl -sk -o /dev/null -w 'first page, no sign-in needed: %{http_code}\n' https://localhost/requests/
```

**Expected:** `not running  LDAP server`, the first page still `200`, and alice's sign-in fails ("Sign-in failed"), exactly as if she had typed a wrong password.

Before you start it again, answer from what you see:
1. What does a person see? Can they tell an outage from a typing mistake?
2. Where does the administrator see the truth?

```mermaid
%%{init: {"flowchart": {"htmlLabels": false}, "themeVariables": {"fontFamily": "arial"}}}%%
flowchart LR
  F(["the directory<br/>is down"]) --> U["what alice sees:<br/>Sign-in failed"]
  F --> J["the journal:<br/>nothing"]
  F --> L["localhost.DATE.<br/>log:<br/>Communication<br/>Exception ·<br/>Connection<br/>refused"]
  class U,J bad
  class L good
  classDef today fill:#FEF3C7,stroke:#F59E0B,color:#1B1444
  classDef there fill:#E0E7FF,stroke:#4F46E5,color:#1B1444
  classDef later fill:#F8FAFC,stroke:#CBD5E1,color:#94A3B8,stroke-dasharray:4
  classDef bad fill:#FEE2E2,stroke:#DC2626,color:#1B1444
  classDef good fill:#DCFCE7,stroke:#16A34A,color:#1B1444
```

*In words: one fault, three places. The person sees the same message as for a wrong password. The journal is silent. Only one of Tomcat's own log files names the cause.*


```bash
sudo journalctl -u tomcat --no-pager --since "-2 min" | grep -ciE 'ldap|refused' || true
sudo ls /opt/tomcat/base/logs/
sudo grep -hoE 'Exception performing authentication|CommunicationException[^;]*|Connection refused' /opt/tomcat/base/logs/localhost.$(date +%F).log | sort | uniq -c
lab ldap start
```

**Expected:** `0` in the journal: nothing there. The cause is in a different file, `localhost.<date>.log`: `Exception performing authentication`, `CommunicationException` and `Connection refused`. Then `PASS  the LDAP server is ready on port 1389`, and alice signs in again. No restart of Tomcat was needed: the realm connects again by itself.

**Why it matters.** The page tells the person nothing about the cause, and it should not: an error page that says "LDAP at 127.0.0.1:1389 is down" tells an attacker your architecture. The cause belongs in the log, and someone must be reading the log. You also saw that Tomcat has more than one: the server's own messages go to the journal, an application's and a realm's errors to `localhost.<date>.log`, every request to the access log. That is tomorrow's first ticket.

## Ticket LF-108: what you showed

| The operations manager asked for | You showed |
|---|---|
| one approved request, end to end, over HTTPS | approved, published, taken by payroll's worker, notification written |
| one rejected request | rejected, and **no** message: payroll hears nothing it does not need |
| nothing left waiting | `WAITING` 0, and `SENT` equal to `NOTIFIED` |
| what people see when the directory is away | "Sign-in failed"; the cause is in `localhost.<date>.log`; Tomcat needed no restart |

## Before you move on

Answer from memory first. Then open the answers.

1. Why does a rejected request have no outbox row?
2. The directory is down. Can a person tell that from the sign-in page? Should they?
3. Where did the cause of the failed sign-ins stand: in the journal?

<details><summary>Answers</summary>

1. Only an approval concerns payroll. The decision and its outbox row are written together, or not at all.
2. No, and no. The page says "Sign-in failed" as for a wrong password; naming the cause would tell an attacker the architecture.
3. No. The journal had nothing. It was in `localhost.<date>.log`: `CommunicationException`, `Connection refused`.

</details>

## Check your work

```bash
lab check m08
```

**Expected:** `PASS  module 08: every check passed`.

## Recap of day 2
- Sign-ins and roles come from the directory; the server only asks.
- An approval leaves through an outbox and a queue; payroll may be away.
- One door from the network, with HTTPS; Tomcat and its Manager are behind it.
- Each dependency fails in its own way: a wrong database password gave `503` after sign-in (module 04), a stopped directory looks like a wrong password, a stopped broker leaves events `PENDING`.

Still wrong: nobody would have noticed any of these without a person complaining.

## Clean-up
Nothing to remove. Leave everything running.

## Troubleshooting
| Symptom | Cause | Fix |
|---|---|---|
| "Sign-in failed" for everyone | the LDAP server is stopped | `lab ldap start` |
| Publish shows an error | the broker is stopped | `sudo systemctl start activemq`, then publish again: the event is still `PENDING` |
| the worker ends with a database error | wrong settings in `~/payroll/worker-env.local` | copy it again from the kit (module 06, Exercise 5) |
| `WAITING` is not 0 | an approval was not published | press **Publish next event** once per waiting event, then run the worker |
| Firefox shows the certificate warning again | a new certificate was made in module 07 | accept it once more |

---

[← Module 07](../m07/README.md) · [All modules](../README.md) · [Module 09 →](../m09/README.md)
