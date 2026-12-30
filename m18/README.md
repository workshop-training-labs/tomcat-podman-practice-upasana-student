# Module 18: The database, and the wrong one

> **Ticket LF-118** · from: the database administrator
> "Someone pointed the portal at the wrong database this morning. Find it, put it right. And show me that a request really lands in my tables."
> **Done when:** the endpoint is right again and a new request is in the database (Exercises 2 and 3).

**Time:** 1.25 hours · **Day 5, session 2**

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

The application asks for `jdbc/PortalDB`. Everything else is yours:

```bash
grep -A3 'name="jdbc/PortalDB"' ~/portal-stack/conf/requests.xml | grep -oE '(url|username|password|maxTotal)="[^"]*"'
ADMIN_PW=$(lab passwords | awk '$1=="admin"{print $2}')
sqlplus -s /nolog <<SQL
connect system/"$ADMIN_PW"@//localhost:1521/FREEPDB1
set feedback off
column machine format a12
select machine, count(*) as connections from v\$session where username='PORTAL_LAB' group by machine order by 1;
SQL
```

**Expected:** the address `//host.containers.internal:1521/FREEPDB1`, the user `portal_lab`, a password that is only a name (`${DB_PASSWORD}`), `maxTotal="5"`; and from the database's side: connections from the machines `portal1` and `portal2`, at most 5 each. The DBA sees your containers by their host names. That is one more reason to give them names.

## Exercise 2: One decision, two rows

In Firefox: sign in as `charlie`, create the request `Label printer` with the details `For the returns desk`. Sign out; as `bob`, approve it. Do **not** publish yet.

```bash
PORTAL_PW=$(lab passwords | awk '$1=="portal_lab"{print $2}')
sqlplus -s /nolog <<SQL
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

### Break-fix challenge
This morning, according to the ticket, somebody edited the settings. Apply that edit, the way they did (both nodes, one at a time):

```bash
sed -i 's|:1521/FREEPDB1|:1521/FREE|' ~/portal-stack/conf/requests.xml
podman restart portal1 >/dev/null; sleep 25
podman restart portal2 >/dev/null; sleep 25
~/handover/smoke.sh || true
```

**Expected:** the nodes are healthy and alice signs in, but `FAIL  her page shows her requests (database)`, and with it the line about the other node, which asks for the same page. You know the edit, because you made it. The person on call would not. Diagnose it as they would have to: from the logs, and from your checkpoint. What does the error message say is wrong, and is that true?

<details><summary>The fix</summary>

```bash
podman exec portal1 sh -c 'tail -300 logs/localhost.*.log | grep -oE "ORA-[0-9]+: [a-z ]+" | sort | uniq -c | tail -2'
tar -xzOf ~/checkpoints/day4/portal-stack.tgz portal-stack/conf/requests.xml | diff - ~/portal-stack/conf/requests.xml || true
```

**Expected:** `ORA-01017: invalid credential or not authorized`, and a `diff` of exactly one line: the address ends in `/FREE` where the checkpoint has `/FREEPDB1`.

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
connect portal_lab/"$PORTAL_PW"@//localhost:1521/FREEPDB1
select (select count(*) from request_outbox where status='PENDING') as waiting,
       (select count(*) from request_outbox where status='SENT') as sent,
       (select count(*) from request_notifications) as notified from dual;
SQL
```

**Expected:** `Notification recorded ...` for the request, `WAITING` 0, and `SENT` equal to `NOTIFIED`.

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
