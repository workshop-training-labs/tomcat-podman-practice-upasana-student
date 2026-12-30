# Module 23: One request, start to end. Then it is yours.

> **Ticket LF-123** · from: the internal auditor
> "One request, start to end, and your evidence. Then it is yours."
> **Done when:** the new request has its notification, the rejected one has no event, the evidence files exist, and the hand-over is signed (Exercises 1 to 4).

**Time:** 1 hour · **Day 5, session 7** · the assessment. The auditor reads `~/handover/`; nothing else counts.

## Objectives
- Show the whole path once more, with one query as proof.
- Show what must *not* happen: a rejected request sends nothing.
- Restore a lost file from the right checkpoint.
- Hand the system over in writing, open points included.

## Starting state

```bash
lab check m22 | tail -1
~/handover/smoke.sh | tail -1
ls ~/handover
```

**Expected:** `PASS  module 22: every check passed`, `PASS  smoke test, ...`, and the files `01-baseline.txt` to `06-performance.txt` with `smoke.sh`.

## Exercise 1: One request, start to end

In Firefox: as `charlie`, create `Forklift battery` with the details `Truck 3 does not last a shift`. As `bob`: approve it, and press **Publish next event**.

```bash
PORTAL_PW=$(lab passwords | awk '$1=="portal_lab"{print $2}')
cd ~/payroll && . ./worker-env.local && (timeout 15 bash scripts/run-worker.sh 2>/dev/null || true); cd ~
trace() { sqlplus -s /nolog <<SQL
connect portal_lab/"$PORTAL_PW"@//localhost:1521/FREEPDB1
set feedback off linesize 150
column title format a18
column employee format a9
column decided_by format a10
column request format a9
column event format a7
column payroll format a12
select r.title, r.employee_uid as employee, r.status as request, r.decided_by,
       nvl(o.status,'none') as event, case when n.event_id is null then 'nothing' else 'notified' end as payroll
from employee_requests r left join request_outbox o on o.request_id = r.request_id
     left join request_notifications n on n.event_id = o.event_id
where r.request_id = (select max(request_id) from employee_requests where title = '$1');
SQL
}
{ echo "End to end, $(date '+%F %H:%M')"; trace "Forklift battery"; } | tee ~/handover/07-end-to-end.txt
```

**Expected:** the worker's line for the request, and one row: `Forklift battery`, `charlie`, `APPROVED`, `bob`, `SENT`, `notified`. Browser, proxy, node, directory, database, broker, worker: one line.

## Exercise 2: What must not happen

As `charlie`, create `Coffee machine` with the details `For the dispatch office`. As `bob`: **reject** it, and press **Publish next event**.

```bash
trace "Coffee machine" | tee -a ~/handover/07-end-to-end.txt
```

**Expected:** the portal answers `No pending event.`, and the row reads `Coffee machine`, `charlie`, `REJECTED`, `bob`, `none`, `nothing`. A rejection writes no event, so payroll can never hear of it. A system is also judged by what it does not do.

## Exercise 3: A checkpoint, and the auditor's test

You changed the stack today (the proxy's timeout, a second settings file). The checkpoint of day 4 does not know that. Take today's:

```bash
C=~/checkpoints/day5; mkdir -p $C && chmod 700 $C
tar -czf $C/portal-stack.tgz -C ~ portal-stack
for c in portal1 portal2 portal-proxy; do podman inspect $c --format '{{range .Config.CreateCommand}}{{.}} {{end}}' > $C/run-$c.txt; done
podman images --format '{{.Repository}}:{{.Tag}}  {{.ID}}' | grep 'localhost/portal' | sort > $C/images.txt
chmod 600 $C/*; ls $C
```

**Expected:** five files.

### Break-fix challenge
The auditor leans over and deletes a file: "Show me that you can restore."

```bash
rm ~/portal-stack/proxy/portal.conf
podman exec portal-proxy nginx -t 2>&1 | tail -1
curl -sk -o /dev/null -w 'the portal: %{http_code}\n' https://localhost/requests/
```

**Expected:** `test is successful` and `the portal: 200`. The running proxy still holds the file it was started with, so nothing has failed yet. It fails at the next restart of the proxy, or of the machine: tonight. You have two checkpoints. Restore the file, and prove that it is the right one, before you open the fix.

<details><summary>The fix</summary>

```bash
for d in day4 day5; do echo "$d: connect timeout lines: $(tar -xzOf ~/checkpoints/$d/portal-stack.tgz portal-stack/proxy/portal.conf | grep -c proxy_connect_timeout || true)"; done
tar -xzOf ~/checkpoints/day5/portal-stack.tgz portal-stack/proxy/portal.conf > ~/portal-stack/proxy/portal.conf
podman restart portal-proxy >/dev/null; sleep 3
podman exec portal-proxy grep -c proxy_connect_timeout /etc/nginx/conf.d/default.conf
~/handover/smoke.sh | tail -1
```

**Expected:** `day4: ... 0` and `day5: ... 1`; then `1` in the running proxy, and the smoke test passes.

The file from day 4 would have "worked": the proxy starts, the portal answers, the smoke test passes. And the 2-second timeout of module 21 would be gone without anyone noticing, until a node stops at night and somebody waits 40 seconds. A restore is only as good as the date of the checkpoint. Take one after every change you want to keep.
</details>

## Exercise 4: The hand-over

Write the page the auditor signs for. Put your own name in the first line.

```bash
OPERATOR="the operations team of $(hostname -s)"     # your name here
{ echo "HAND-OVER of the Employee Request Portal, Larkfield Logistics"
  echo "Date: $(date '+%F %H:%M')    Signed: $OPERATOR"
  echo
  echo "What runs: containers portal1, portal2 (image localhost/portal:known-good, $(grep -o '^chosen: [AB]' ~/handover/06-performance.txt)), portal-proxy on port 443, portal-ldap;"
  echo "           on the host: the Oracle database and ActiveMQ. The hand-built Tomcat and Nginx are stopped and disabled."
  echo "Is it up:   ~/handover/smoke.sh            (01-baseline.txt)"
  echo "Start:      it starts with the machine. By hand: lab ldap start; podman start portal1; wait; podman start portal2; podman start portal-proxy"
  echo "Stop:       podman stop portal-proxy portal1 portal2"
  echo "Restore:    settings from ~/checkpoints/day5/portal-stack.tgz; each container from ~/checkpoints/day5/run-NAME.txt; the directory from ~/checkpoints/day4/ldap-state.tar"
  echo "Roll back:  a release: make the node again from localhost/portal:known-good, one node at a time (05-rollout.txt)"
  echo "Evidence:   $(ls ~/handover | grep -E '^0[1-7]-' | tr '\n' ' ')"
  echo
  echo "Open points:"
  grep -h 'OPEN POINT' ~/handover/03-roles.txt | sed 's/^OPEN POINT: /- /'
  echo "- The health check asks for the first page only; it does not notice a lost database (module 16)."
  echo "- No CPU limit on the containers: this machine does not hand that right to an ordinary user (module 15)."
  echo "- The image scan found HIGH findings in the base image; the fix is a rebuild on a newer base (scan-1.0.txt in portal-stack)."
  echo "- Performance numbers are from one machine and a few runs (06-performance.txt)."
} > ~/handover/HANDOVER.txt
chmod 600 ~/handover/*.txt ~/handover/.groups-before; chmod 700 ~/handover/smoke.sh; cat ~/handover/HANDOVER.txt
echo "passwords in the evidence: $(cat ~/handover/*.txt ~/handover/smoke.sh | grep -cFf <(lab passwords | awk 'NR>2{print $2}') || true)"
```

**Expected:** the page, with your name, the seven evidence files, and five open points; and `passwords in the evidence: 0`.

A hand-over without open points is not believed. Yours are specific, each with the place where it was found.

## Check your work

```bash
lab check m23
```

**Expected:** `PASS  module 23: every check passed`. It is yours.

## Clean-up
Nothing to remove. The folder `~/handover` is what you leave behind.

## Troubleshooting
| Symptom | Cause | Fix |
|---|---|---|
| `trace` prints no row | the title is typed differently from the request | `trace "Forklift battery"` with the exact title |
| the row for `Forklift battery` says `SENT`, `nothing` | the worker did not run | run the worker line of Exercise 1 again |
| the row for `Coffee machine` says `PENDING` in the column `request` | it was not rejected yet | reject it as `bob` |
| the proxy does not start after the restore | the file was restored empty (a typing error in the `tar` line) | `wc -l ~/portal-stack/proxy/portal.conf`; restore again |
| `passwords in the evidence` is not 0 | a password was pasted into a file | find it (`grep -lFf <(lab passwords \| awk 'NR>2{print $2}') ~/handover/*`), remove the line |
