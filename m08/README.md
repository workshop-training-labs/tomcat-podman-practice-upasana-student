# Module 08: Guided lab: the whole path, secured

> **Ticket LF-108** · from: the operations manager
> "Before I sign off day 2: show me one approved and one rejected request, end to end, over HTTPS. And show me what people see when the directory is away."
> **Done when:** one request is approved and delivered to payroll, one is rejected, nothing is left waiting, and you have seen and ended a directory outage (Exercises 2 to 5).

**Time:** 2.5 hours · **Day 2, session 4** · guided lab with recap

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

Sign in as `charlie` and create two requests:

| Title | Details |
|---|---|
| `Safety shoes` | `Size 43, for the loading bay` |
| `Second monitor` | `For the dispatch desk` |


**Expected:** `Request submitted.` twice; both in charlie's list as `PENDING`.

## Exercise 2: One approved, one rejected

Sign out. Sign in as `bob`, open **Manage requests**. Approve `Second monitor`. Reject `Safety shoes`.

**Expected:** `Decision saved.` twice.

```bash
PORTAL_PW=$(lab passwords | awk '$1=="portal_lab"{print $2}')
sqlplus -s /nolog <<SQL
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

On bob's page, press **Publish next event**.

Then let payroll's worker take it (15 seconds here; in real life it runs all day):

```bash
cd ~/payroll && . ./worker-env.local
bash scripts/browse-queue.sh 2>/dev/null | tail -1
timeout 15 bash scripts/run-worker.sh 2>/dev/null || true
bash scripts/browse-queue.sh 2>/dev/null | tail -1
cd ~
sqlplus -s /nolog <<SQL
connect portal_lab/"$PORTAL_PW"@//localhost:1521/FREEPDB1
select (select count(*) from request_outbox where status='PENDING') as waiting,
       (select count(*) from request_outbox where status='SENT') as sent,
       (select count(*) from request_notifications) as notified from dual;
SQL
```

**Expected:** `Messages observed (not consumed): 1`, the worker's line for the event, then `0`. In the database: `WAITING` 0, and `SENT` equal to `NOTIFIED`.

## Exercise 4: Roles hold over HTTPS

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

```bash
sudo journalctl -u tomcat --no-pager --since "-2 min" | grep -ciE 'ldap|refused' || true
sudo ls /opt/tomcat/base/logs/
sudo grep -hoE 'Exception performing authentication|CommunicationException[^;]*|Connection refused' /opt/tomcat/base/logs/localhost.$(date +%F).log | sort | uniq -c
lab ldap start
```

**Expected:** `0` in the journal: nothing there. The cause is in a different file, `localhost.<date>.log`: `Exception performing authentication`, `CommunicationException` and `Connection refused`. Then `PASS  the LDAP server is ready on port 1389`, and alice signs in again. No restart of Tomcat was needed: the realm connects again by itself.

**Why it matters.** The page tells the person nothing about the cause, and it should not: an error page that says "LDAP at 127.0.0.1:1389 is down" tells an attacker your architecture. The cause belongs in the log, and someone must be reading the log. You also saw that Tomcat has more than one: the server's own messages go to the journal, an application's and a realm's errors to `localhost.<date>.log`, every request to the access log. That is tomorrow's first ticket.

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
