# Module 09: Monday at nine: watch, measure, tune

> **Ticket LF-109** · from: the database administrator
> "On Monday at nine everyone opens the portal. What does it do under load, and what did you change?"
> **Done when:** a measured run before and after exists, and the change you made is in the configuration (Exercises 4 to 6).

**Time:** 2 hours · **Day 3, session 1**

## Objectives
- Know which log answers which question, and switch on the garbage collection log.
- Ask a running JVM about its memory and threads with `jcmd`, without stopping it.
- Run a load test through the proxy with JMeter and read its result file.
- Find a fault that only load shows, change one setting, and prove the change with a second run.

## Starting state
Day 2 is done: the portal runs behind HTTPS.

```bash
lab check m08 | tail -1
```

**Expected:** `PASS  module 08: every check passed`.

## Exercise 1: Four logs, four questions

```bash
sudo ls /opt/tomcat/base/logs/ | sed 's/[0-9-]\{10\}/DATE/' | sort -u
sudo tail -2 /opt/tomcat/base/logs/localhost_access_log.$(date +%F).txt
```

| Question | Where |
|---|---|
| Did Tomcat start? What does the server itself say? | `sudo journalctl -u tomcat` (and `catalina.DATE.log`) |
| What went wrong inside an application or a sign-in? | `localhost.DATE.log` (you used it in module 08) |
| Who asked for what, and what was the answer? | `localhost_access_log.DATE.txt` |
| Is memory under pressure? | the garbage collection log, which does not exist yet |

Switch that fourth one on. The JVM's options have one place: `setenv.sh`.

```bash
sudo tar -czf /opt/tomcat/backup/conf-$(date +%F-%H%M)-before-tuning.tgz -C /opt/tomcat/base conf bin/setenv.sh
echo 'CATALINA_OPTS="$CATALINA_OPTS -Xlog:gc*:file=/opt/tomcat/base/logs/gc.log:time,uptime,level:filecount=5,filesize=10m"' | sudo tee -a /opt/tomcat/base/bin/setenv.sh >/dev/null
sudo systemctl restart tomcat
sleep 12
sudo head -3 /opt/tomcat/base/logs/gc.log | cut -c1-110
```

**Expected:** lines that start with a time and name `G1`: the collector you chose in module 01. `filecount` and `filesize` keep the log from filling the disk: five files of 10 MB, then the oldest is overwritten.

## Exercise 2: Ask the running JVM

`jcmd` talks to a JVM that is running. It must be run as the user the JVM runs as.

```bash
PID=$(pgrep -u tomcat -f org.apache.catalina.startup.Bootstrap); echo "Tomcat is process $PID"
J="sudo -u tomcat /usr/lib/jvm/java-21-openjdk/bin/jcmd $PID"
$J VM.flags | tr ' ' '\n' | grep -E 'InitialHeapSize|MaxHeapSize|UseG1GC'
$J GC.heap_info | sed -n 2,3p
mkdir -p ~/perf
$J Thread.print > ~/perf/threads-idle.txt
grep -c '^"' ~/perf/threads-idle.txt
grep -c '^"http-nio-127.0.0.1-8080-exec' ~/perf/threads-idle.txt
```

**Expected:** `-XX:InitialHeapSize=536870912` and `-XX:MaxHeapSize=1073741824` (your 512 MB and 1024 MB from `setenv.sh`, in bytes), `-XX:+UseG1GC`; the heap's size and how much is used; then the number of threads, of which 10 are `http-nio-...-exec`: the workers that answer requests, waiting.

**Why it matters.** A thread dump is the first thing to take when a server "hangs": it shows what every thread is doing at that instant. Take it *before* you restart, or the evidence is gone.

The Manager shows the same workers as numbers. The `viewer` account from module 02 may read them:

```bash
curl -s --max-time 10 -u "viewer:$(cat ~/viewer.pass)" "http://127.0.0.1:8080/manager/status?XML=true" | grep -o '<threadInfo[^>]*>'
```

**Expected:** `maxThreads="200" currentThreadCount="10" currentThreadsBusy="1"`: up to 200 workers allowed, 10 exist, one is busy (answering you).

## Exercise 3: The test plan

A JMeter test plan is supplied: 100 employees sign in and each opens "My requests" 200 times. It goes through the proxy, as real people do.

```bash
grep -oE 'testname="[^"]*"' /opt/lab/jmeter/portal-read.jmx | cut -d'"' -f2
umask 077
printf 'user=alice\npass=%s\n' "$(lab passwords | awk '$1=="alice"{print $2}')" > ~/perf/load.properties
ls -l ~/perf/load.properties | cut -c1-10
```

**Expected:** the plan's steps (sign in once, then "my requests"), and `-rw-------`: the file with the test user's password is yours alone.

## Exercise 4: Monday at nine

On Monday morning the server was restarted at the weekend and nobody has used it yet. Reproduce exactly that:

```bash
sudo systemctl restart tomcat
sleep 12
cd ~/perf && rm -f baseline.jtl
jmeter -n -t /opt/lab/jmeter/portal-read.jmx -q load.properties -Jthreads=100 -Jloops=200 -Jramp=10 -l baseline.jtl -j /dev/null | grep '^summary ='
jtl-summary baseline.jtl
cd ~
```

**Expected:** about 20,000 samples in about 10 seconds, and **errors**: on the test run 1,600 to 2,000 of them (about 10 of 100), answered `503`. Your numbers will differ.

**If your run shows no errors at all:** that can happen; this fault depends on timing. Run the block once more (the restart matters: the fault shows on a cold start). If it is still clean, go on: the diagnosis below does not need the errors. The database's own count of sign-ins shows the cause more steadily than the errors do: the pool opens and closes connections whether or not the database then refuses some.

### Break-fix challenge (this one is real too)
Nobody staged this fault. Every request you made by hand worked, and so did every check. Only load shows it. Find the cause before you open the fix. Three places to look: the log for an application's errors, the pool's settings in `requests.xml`, and the database's own count of sign-ins:

```bash
sudo grep -ohE 'ORA-[0-9]+[^(]{0,60}' /opt/tomcat/base/logs/localhost.$(date +%F).log | sort | uniq -c | sort -rn | head -3
sudo grep -oE '(initialSize|maxTotal|maxIdle|minIdle)="[0-9]+"' /opt/tomcat/base/conf/Catalina/localhost/requests.xml | tr '\n' ' '; echo
```

**Expected:** `initialSize="0" maxTotal="10" maxIdle="5" minIdle="1"`, and, if your run had errors, many `ORA-12516: Cannot connect to database. Listener ... does not have a protocol handler`.

<details><summary>The diagnosis and the fix</summary>

ORA-12516 is the database saying "I cannot take another new connection right now". But the pool may hold only 10. How can 10 connections be too many?

Because they are not the same 10. `maxIdle="5"`: whenever more than five connections are free, the pool **closes** the extra ones. Under load the pool goes up to 10, a moment later six are free, one is closed, the next moment 10 are needed again, one is opened. Opening a database connection is expensive (a new process on the database server), and the database cannot open and close them at that rate.

Measure it. The database counts every sign-in it has ever accepted:

```bash
ADMIN_PW=$(lab passwords | awk '$1=="admin"{print $2}')
logons() { sqlplus -s /nolog <<SQL | tr -d '[:space:]'
connect system/"$ADMIN_PW"@//localhost:1521/FREEPDB1
set heading off feedback off pagesize 0
select value from v\$sysstat where name='logons cumulative';
SQL
}
sudo systemctl restart tomcat; sleep 12
BEFORE=$(logons)
cd ~/perf && jmeter -n -t /opt/lab/jmeter/portal-read.jmx -q load.properties -Jthreads=100 -Jloops=200 -Jramp=10 -l /dev/null -j /dev/null | grep '^summary ='
echo "database sign-ins during this run: $(( $(logons) - BEFORE - 2 ))"
cd ~
```

**Expected:** several hundred sign-ins (about 350 to 400 on the test run) for a pool of ten. This number is the evidence, whether requests failed or not: a pool that worked as a pool would have signed in about ten times.

The fix keeps the DBA's limit and stops the churn: let all ten stay, and keep two ready.

```bash
sudo sed -i 's|maxIdle="5"|maxIdle="10"|; s|minIdle="1"|minIdle="2"|' /opt/tomcat/base/conf/Catalina/localhost/requests.xml
sudo grep -oE '(maxTotal|maxIdle|minIdle)="[0-9]+"' /opt/tomcat/base/conf/Catalina/localhost/requests.xml | tr '\n' ' '; echo
```

**Expected:** `maxTotal="10" maxIdle="10" minIdle="2"`. `maxTotal` is untouched: the answer to the DBA is not "give me more connections".
</details>

## Exercise 5: The same Monday, after the change

Same test, same cold start. While it runs, take a thread dump: this is what the workers look like when they work.

```bash
sudo systemctl restart tomcat
sleep 12
BEFORE=$(logons)
cd ~/perf && rm -f tuned.jtl
jmeter -n -t /opt/lab/jmeter/portal-read.jmx -q load.properties -Jthreads=100 -Jloops=200 -Jramp=10 -l tuned.jtl -j /dev/null | grep '^summary =' &
sleep 7
PID=$(pgrep -u tomcat -f org.apache.catalina.startup.Bootstrap)
sudo -u tomcat /usr/lib/jvm/java-21-openjdk/bin/jcmd $PID Thread.print > ~/perf/threads-load.txt
wait
echo "database sign-ins during this run: $(( $(logons) - BEFORE - 2 ))"
jtl-summary baseline.jtl tuned.jtl
grep -c '^"http-nio-127.0.0.1-8080-exec' ~/perf/threads-load.txt
cd ~
```

**Expected:** `errors 0` for `tuned.jtl`, about 10 sign-ins instead of several hundred (the steadier comparison), and more worker threads than the 10 you counted at rest: Tomcat started more as the load came.

**Why it matters.** One number changed, and you can prove what it did: errors, response times and the database's own count, before and after. That is the whole method: measure, change one thing, measure again. A change without the second measurement is a guess.

## Exercise 6: Write it down and keep it

```bash
sudo grep -c 'Pause' /opt/tomcat/base/logs/gc.log
sudo grep 'Pause Young' /opt/tomcat/base/logs/gc.log | tail -1 | cut -c1-120
sudo tar -czf /opt/tomcat/backup/conf-$(date +%F-%H%M)-tuned.tgz -C /opt/tomcat/base conf bin/setenv.sh
sudo chown tomcat:tomcat /opt/tomcat/backup/conf-*.tgz
ls ~/perf
```

**Expected:** a number of pauses, the last one with its length in milliseconds (a few ms: memory is not this server's problem); in `~/perf`: `baseline.jtl`, `tuned.jtl`, `threads-idle.txt`, `threads-load.txt`, `load.properties`.

Your answer to the DBA, in two lines: the pool still holds at most 10; it now keeps them (`maxIdle` 10) and stops opening hundreds of connections on a cold start.

## Check your work

```bash
lab check m09
```

**Expected:** `PASS  module 09: every check passed`.

## Clean-up
Keep `~/perf`: module 12 compares against `tuned.jtl`.

## Troubleshooting
| Symptom | Cause | Fix |
|---|---|---|
| the baseline run has no errors | the fault depends on timing | see the note under Exercise 4; compare the database sign-ins, not the errors |
| `jcmd`: `Unable to open socket file` or `AttachNotSupportedException` | run as another user than the JVM's | `sudo -u tomcat ...jcmd` |
| every sample fails, `jtl-summary` shows answer 200 | the sign-in failed, so "My requests" never came | `lab status`; the password in `~/perf/load.properties` |
| every sample fails with `404` | `requests.xml` is not well-formed after the edit (an attribute written twice) | restore the "before-tuning" backup, edit again |
| `logons: command not found` | the function was defined in another terminal | define it again (the fix of Exercise 4) |
| no `gc.log` | the line in `setenv.sh` has a typing mistake; Tomcat may not start | `sudo journalctl -u tomcat -n 30` |
