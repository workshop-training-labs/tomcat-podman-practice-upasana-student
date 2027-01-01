# Module 18: The database, and the wrong one

> **Ticket LF-118** · from: the database administrator
> "Someone pointed the portal at the wrong database this morning. Find it, put it right. And show me that a request really lands in my tables."
> **Done when:** the endpoint is right again and a new request is in the database (Exercises 2 and 3).

**Time:** 1.25 hours · **Day 5, session 2**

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
  DB[("Oracle<br/>database<br/>service<br/>FREEPDB1")]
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
  class DB,T1,T2 today
  class PX,LDAP,MQ,W there
  class B later
  classDef today fill:#FEF3C7,stroke:#F59E0B,color:#1B1444
  classDef there fill:#E0E7FF,stroke:#4F46E5,color:#1B1444
  classDef later fill:#F8FAFC,stroke:#CBD5E1,color:#94A3B8,stroke-dasharray:4
  classDef bad fill:#FEE2E2,stroke:#DC2626,color:#1B1444
  classDef good fill:#DCFCE7,stroke:#16A34A,color:#1B1444
```

*In words: today is about the line from the two nodes to the database: how a name in the application becomes a connection, and what happens when that line points to the wrong place.*


## Your route

```mermaid
%%{init: {"flowchart": {"htmlLabels": false}, "themeVariables": {"fontFamily": "arial"}}}%%
flowchart LR
  E1["1 · From<br/>a name to<br/>a connection"] --> E2["2 · One<br/>decision,<br/>two rows"] --> E3["3 · The wrong<br/>database"]
  class E1,E2 there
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
- Follow a request from the name `jdbc/PortalDB` to rows in two tables.
- See that a decision and its outbox event are written together.
- Diagnose a wrong database endpoint whose error message points somewhere else, and restore it from your checkpoint.

## Starting state

```bash
lab check m17 | tail -1
```

**Expected:** `PASS  module 17: every check passed`.

## Exercise 1: From a name to a connection

`Exercise 1 of 3` ●○○

```mermaid
%%{init: {"flowchart": {"htmlLabels": false}, "themeVariables": {"fontFamily": "arial"}}}%%
flowchart LR
  APP["the application<br/>asks for<br/>jdbc/PortalDB"] --> SET["the settings<br/>file (yours):<br/>address · user<br/>portal_lab ·<br/>password =<br/>a name only"]
  SEC[("the secret<br/>db-password")] -.->|"filled in at start"| SET
  SET --> POOL["a pool per node<br/>at most 5 each"]
  POOL --> ORA[("host.containers.<br/>internal:1521<br/>service<br/>FREEPDB1")]
  class SET,POOL today
  class APP,ORA,SEC there
  classDef today fill:#FEF3C7,stroke:#F59E0B,color:#1B1444
  classDef there fill:#E0E7FF,stroke:#4F46E5,color:#1B1444
  classDef later fill:#F8FAFC,stroke:#CBD5E1,color:#94A3B8,stroke-dasharray:4
  classDef bad fill:#FEE2E2,stroke:#DC2626,color:#1B1444
  classDef good fill:#DCFCE7,stroke:#16A34A,color:#1B1444
```

*In words: the application knows one name. The settings file turns it into an address and a user, the secret adds the password at start, and each node keeps a pool of at most five connections.*


The application asks for `jdbc/PortalDB`. Everything else is yours:

```bash
grep -A3 'name="jdbc/PortalDB"' ~/portal-stack/conf/requests.xml | grep -oE '(url|username|password|maxTotal)="[^"]*"'
ADMIN_PW=$(lab passwords | awk '$1=="admin"{print $2}')
sqlplus -s /nolog <<SQL
set sqlblanklines on
connect system/"$ADMIN_PW"@//localhost:1521/FREEPDB1
set feedback off
column machine format a12
select machine, count(*) as connections from v\$session where username='PORTAL_LAB' group by machine order by 1;
SQL
```

**Expected:** the address `//host.containers.internal:1521/FREEPDB1`, the user `portal_lab`, a password that is only a name (`${DB_PASSWORD}`), `maxTotal="5"`; and from the database's side: connections from the machines `portal1` and `portal2`, at most 5 each. The DBA sees your containers by their host names. That is one more reason to give them names.

## Exercise 2: One decision, two rows

`Exercise 2 of 3` ●●○

> **Predict first.** Bob approves a request and does **not** publish. How many rows does that one click write, and in which tables?

In Firefox: sign in as `charlie`, create the request `Label printer` with the details `For the returns desk`. Sign out; as `bob`, approve it. Do **not** publish yet.

```bash
PORTAL_PW=$(lab passwords | awk '$1=="portal_lab"{print $2}')
sqlplus -s /nolog <<SQL
set sqlblanklines on
connect portal_lab/"$PORTAL_PW"@//localhost:1521/FREEPDB1
set feedback off linesize 120
column title format a16
column decided_by format a10
column request_status format a14
column event_status format a12
select r.request_id, r.title, r.status as request_status, r.decided_by, o.status as event_status
from employee_requests r left join request_outbox o on o.request_id = r.request_id
where r.request_id = (select max(request_id) from employee_requests);
SQL
```

**Expected:** one line: `Label printer`, `APPROVED`, `bob`, and the event `PENDING`.

**Why it matters.** The approval and its event were written in one transaction: both or neither. That is the outbox: the application never has to hope that the database and the broker both succeed at the same moment. Module 20 leans on it.

## Exercise 3: The wrong database

`Exercise 3 of 3` ●●●

### Break-fix challenge
> **Predict first.** The edit makes the address end in the name of another service that really exists on the same database server. Which kind of error do you expect: "no such service", "nothing listens", or something else?

This morning, according to the ticket, somebody edited the settings. Apply that edit, the way they did (both nodes, one at a time):

```bash
sed -i 's|:1521/FREEPDB1|:1521/FREE|' ~/portal-stack/conf/requests.xml
podman restart portal1 >/dev/null; sleep 25
podman restart portal2 >/dev/null; sleep 25
~/handover/smoke.sh || true
```

**Expected:** the nodes are healthy and alice signs in, but `FAIL  her page shows her requests (database)`, and with it the line about the other node, which asks for the same page. You know the edit, because you made it. The person on call would not. Diagnose it as they would have to: from the logs, and from your checkpoint. What does the error message say is wrong, and is that true?

**The case file.** Fill in the last line before you open the fix.

| | What you have |
|---|---|
| **The symptom** | the nodes are healthy, alice signs in, and her page of requests fails |
| **Proven healthy** | the proxy, the nodes, the directory |
| **You know the edit** | the person on call would not. Diagnose as they would |
| **Their tools** | the error number in a node's log, and a `diff` against the checkpoint of module 16 |
| **Your suspect** | ................................................ |

<details><summary>The fix</summary>

```bash
podman exec portal1 sh -c 'tail -300 logs/localhost.*.log | grep -oE "ORA-[0-9]+: [a-z ]+" | sort | uniq -c | tail -2'
tar -xzOf ~/checkpoints/day4/portal-stack.tgz portal-stack/conf/requests.xml | diff - ~/portal-stack/conf/requests.xml || true
```

**Expected:** `ORA-01017: invalid credential or not authorized`, and a `diff` of exactly one line: the address ends in `/FREE` where the checkpoint has `/FREEPDB1`.


```mermaid
%%{init: {"flowchart": {"htmlLabels": false}, "themeVariables": {"fontFamily": "arial"}}}%%
flowchart LR
  N["a node, user<br/>portal_lab,<br/>the RIGHT<br/>password"] -->|"address ends in /FREE"| CDB[("service FREE<br/>the container<br/>database:<br/>portal_lab<br/>does not exist<br/>here")]
  N -->|"address ends in /FREEPDB1"| PDB[("service<br/>FREEPDB1<br/>portal_lab<br/>lives here")]
  CDB --> E["ORA-01017<br/>invalid<br/>credential"]
  PDB --> OK["connected"]
  class E,CDB bad
  class OK,PDB good
  classDef today fill:#FEF3C7,stroke:#F59E0B,color:#1B1444
  classDef there fill:#E0E7FF,stroke:#4F46E5,color:#1B1444
  classDef later fill:#F8FAFC,stroke:#CBD5E1,color:#94A3B8,stroke-dasharray:4
  classDef bad fill:#FEE2E2,stroke:#DC2626,color:#1B1444
  classDef good fill:#DCFCE7,stroke:#16A34A,color:#1B1444
```

*In words: the same database server answers under two service names. The user exists in only one of them, so the wrong name produces a password error although the password is right.*


The message says "wrong password". The password is right. `FREE` is a real service of the same database server, the container database itself, and the user `portal_lab` does not exist there. An error message tells you what the *other side* saw, not what you did wrong. The checkpoint told you in one line what had changed; without it you would be resetting a password now.

Restore the file from the checkpoint, node by node:

```bash
tar -xzOf ~/checkpoints/day4/portal-stack.tgz portal-stack/conf/requests.xml > ~/portal-stack/conf/requests.xml
podman restart portal1 >/dev/null; sleep 25
podman restart portal2 >/dev/null; sleep 25
~/handover/smoke.sh
```

**Expected:** the smoke test passes.
</details>

Prove it to the DBA with a new request. In Firefox, as `charlie`: create `Dock light` with the details `Bay 2 is dark`.

```bash
sqlplus -s /nolog <<SQL | tee ~/handover/02-database.txt
set sqlblanklines on
connect portal_lab/"$PORTAL_PW"@//localhost:1521/FREEPDB1
set feedback off linesize 120
column title format a16
column status format a10
select request_id, title, status, to_char(created_at,'YYYY-MM-DD HH24:MI') as created from employee_requests where request_id >= (select max(request_id)-1 from employee_requests) order by 1;
SQL
grep -o ':1521/[A-Z0-9]*' ~/portal-stack/conf/requests.xml | tee -a ~/handover/02-database.txt
```

**Expected:** `Label printer` `APPROVED` and `Dock light` `PENDING`, created today, and `:1521/FREEPDB1`.

Finish the path, so that nothing is left waiting: as `bob`, press **Publish next event**; then payroll's worker takes it.

```bash
cd ~/payroll && . ./worker-env.local
timeout 15 bash scripts/run-worker.sh 2>/dev/null || true
cd ~
sqlplus -s /nolog <<SQL | tee -a ~/handover/02-database.txt
set sqlblanklines on
connect portal_lab/"$PORTAL_PW"@//localhost:1521/FREEPDB1
select (select count(*) from request_outbox where status='PENDING') as waiting,
       (select count(*) from request_outbox where status='SENT') as sent,
       (select count(*) from request_notifications) as notified from dual;
SQL
```

**Expected:** `Notification recorded ...` for the request, `WAITING` 0, and `SENT` equal to `NOTIFIED`.

## Ticket LF-118: what you showed

| The DBA asked | You showed |
|---|---|
| "find it" | `ORA-01017` in the log, and a `diff` of exactly one line against the checkpoint |
| "put it right" | the settings file restored from the checkpoint, node by node; the smoke test passes |
| "show me that a request really lands in my tables" | `Dock light`, created today, behind `:1521/FREEPDB1` |
| nothing left waiting | `WAITING` 0, and `SENT` equal to `NOTIFIED` |

## Before you move on

Answer from memory first. Then open the answers.

1. The log says "invalid credential", and the password is right. How can that be?
2. What made the faulty line easy to find?
3. Why does an approval write two rows at once?

<details><summary>Answers</summary>

1. An error message tells you what the other side saw. The address pointed to another service of the same server, where this user does not exist.
2. The checkpoint of module 16: a `diff` of the running settings against it showed exactly one line.
3. The decision and its outbox event are one transaction: both or neither. The application never has to hope that database and broker succeed at the same moment.

</details>

## Check your work

```bash
lab check m18
```

**Expected:** `PASS  module 18: every check passed`.

## Clean-up
Nothing to remove.

## Troubleshooting
| Symptom | Cause | Fix |
|---|---|---|
| `ORA-01017` in the node's log | the wrong service, or really the wrong password | compare with the checkpoint first; then `podman secret ls` |
| `ORA-12514` | a service name that does not exist at all | the address in `requests.xml` |
| the page answers `503` after the restore | the node was not restarted | `podman restart portal1`, wait, then `portal2` |
| `SP2-0640: Not connected` | the password variable is empty in this terminal | run the `PORTAL_PW=` or `ADMIN_PW=` line again |

---

[← Module 17](../m17/README.md) · [All modules](../README.md) · [Module 19 →](../m19/README.md)
