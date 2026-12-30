# Module 20: The broker was restarted at lunch

> **Ticket LF-120** · from: the payroll team
> "The broker was restarted at lunch. Did we lose an approval, or get one twice?"
> **Done when:** the queue is empty, no event is left waiting, and each approval has exactly one notification (Exercise 4).

**Time:** 1.25 hours · **Day 5, session 4**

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

In Firefox, as `bob`: press **Publish next event**.

```bash
where
```

**Expected:** `queue: 1`, `WAITING` 0, and `SENT` one more than `NOTIFIED`. The portal has done its part. Payroll knows nothing yet: the approval is in the queue, the third place.

## Exercise 2: The restart at lunch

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

In Firefox: as `charlie`, create `Hand scanner` with the details `The old one drops the connection`; as `bob`, approve it.

### Break-fix challenge
```bash
sudo systemctl stop activemq; sleep 3
```

As `bob`, press **Publish next event**.

```bash
where
```

**Expected:** the portal answers `Operation failed. Check Oracle/LDAP/ActiveMQ connectivity and Tomcat logs. Pending events remain retryable.` `queue:` is empty (nobody to ask), `WAITING` is 1. Is the approval lost? Say where it is, and what must happen, before you open the fix.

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

A worker can receive the same message twice (a crash after its work and before its "done"). You cannot make the broker do that on request, so this lab does not show a second delivery. What you can show is the count, and the rule that would stop a second notification:

```bash
cd ~/payroll && (timeout 8 bash scripts/run-worker.sh 2>/dev/null || true); cd ~
{ echo "Message check, $(date '+%F %H:%M')"; where
sqlplus -s /nolog <<SQL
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

**Why "twice" cannot happen here.** Not because the broker promises it; it does not. Each event has an id, and payroll's table accepts each id once: that is the primary key you just listed, and it is why the worker says `Notification recorded (or already present)`. Delivery "at least once" plus a receiver that ignores what it already has gives "exactly once" where it counts. That answer goes to the payroll team, with the three numbers.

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
