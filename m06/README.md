# Module 06: Approvals that are not lost: the message broker

> **Ticket LF-106** · from: the payroll team
> "We must hear of every approved request, also when our system is down for an hour."
> **Done when:** an approval has travelled through the queue and the payroll worker has written its notification (Exercise 6).

**Time:** 2 hours · **Day 2, session 2**

## Where you are

The whole portal as it will stand at the end of the week. **Amber** is what you work on in this module, blue is there already, grey comes later.

```mermaid
%%{init: {"flowchart": {"htmlLabels": false}, "themeVariables": {"fontFamily": "arial"}}}%%
flowchart LR
  B([Browser])
  PX["Nginx<br/>proxy"]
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
  class MQ,W today
  class T1,DB,LDAP there
  class B,PX,T2 later
  classDef today fill:#FEF3C7,stroke:#F59E0B,color:#1B1444
  classDef there fill:#E0E7FF,stroke:#4F46E5,color:#1B1444
  classDef later fill:#F8FAFC,stroke:#CBD5E1,color:#94A3B8,stroke-dasharray:4
  classDef bad fill:#FEE2E2,stroke:#DC2626,color:#1B1444
  classDef good fill:#DCFCE7,stroke:#16A34A,color:#1B1444
```

*In words: today the broker and payroll's worker join. An approval leaves the portal as a message and waits in a queue until payroll takes it.*


## Your route

```mermaid
%%{init: {"flowchart": {"htmlLabels": false}, "themeVariables": {"fontFamily": "arial"}}}%%
flowchart LR
  E1["1 · Install it<br/>like Tomcat"] --> E2["2 · Two<br/>accounts,<br/>one queue"] --> E3["3 · A service,<br/>and proof"] --> E4["4 · An<br/>approval, and<br/>where it waits"] --> E5["5 · Publish,<br/>and look<br/>without taking"] --> E6["6 · Payroll's<br/>worker<br/>takes it"]
  class E1,E2,E3,E4,E5 there
  class E6 bad
  classDef today fill:#FEF3C7,stroke:#F59E0B,color:#1B1444
  classDef there fill:#E0E7FF,stroke:#4F46E5,color:#1B1444
  classDef later fill:#F8FAFC,stroke:#CBD5E1,color:#94A3B8,stroke-dasharray:4
  classDef bad fill:#FEE2E2,stroke:#DC2626,color:#1B1444
  classDef good fill:#DCFCE7,stroke:#16A34A,color:#1B1444
```


The red step is where something breaks on purpose.

Where you see **Predict first**, say your answer aloud or write it down *before* you run the command. Being wrong first is how this sticks.

## Objectives
- Install ActiveMQ Classic from its archive as a service with its own user, the same way as Tomcat.
- Read the broker's accounts and rights: who may write to the queue, who may read from it.
- Follow one approval: the database's outbox, the queue, the worker, the notification.
- See why a queue between two systems means neither has to be up at the same moment.

## Starting state
Module 05 is done. ActiveMQ is not installed.

```bash
lab check m05 | tail -1
lab status | grep ActiveMQ
```

**Expected:** `PASS  module 05: every check passed` and `not running  ActiveMQ (port 61616)`.

## Exercise 1: Install it like Tomcat: program and installation apart

`Exercise 1 of 6` ●○○○○○

```bash
cd /opt/lab/downloads
sha512sum apache-activemq-6.4.0-bin.tar.gz | cut -c1-32
cut -c1-32 apache-activemq-6.4.0-bin.tar.gz.sha512
sudo useradd --system --user-group --home-dir /opt/activemq --shell /sbin/nologin activemq
sudo install -d -m 755 /opt/activemq
sudo tar -xzf apache-activemq-6.4.0-bin.tar.gz -C /opt/activemq
sudo ln -sfn apache-activemq-6.4.0 /opt/activemq/home
sudo chown -R root:activemq /opt/activemq/apache-activemq-6.4.0
sudo chmod -R g+rX,o-rwx /opt/activemq/apache-activemq-6.4.0
sudo mkdir -p /opt/activemq/base/{conf,data,tmp}
sudo cp -r /opt/activemq/home/conf/. /opt/activemq/base/conf/
sudo chown -R activemq:activemq /opt/activemq/base
sudo chmod 750 /opt/activemq/base/conf
cd ~
ls -l /opt/activemq
```

**Expected:** the same 32 characters twice; `home -> apache-activemq-6.4.0` and a folder `base`.

ActiveMQ's start script reads `/etc/default/activemq`. That is its one place for folders:

```bash
sudo tee /etc/default/activemq >/dev/null <<'DEFAULTS'
# Folders of this ActiveMQ. Read by bin/activemq at every start.
JAVA_HOME=/usr/lib/jvm/java-21-openjdk
ACTIVEMQ_HOME=/opt/activemq/home
ACTIVEMQ_BASE=/opt/activemq/base
ACTIVEMQ_CONF=/opt/activemq/base/conf
ACTIVEMQ_DATA=/opt/activemq/base/data
ACTIVEMQ_TMP=/opt/activemq/base/tmp
DEFAULTS
```

## Exercise 2: The broker's settings: two accounts, one queue

`Exercise 2 of 6` ●●○○○○

```mermaid
%%{init: {"flowchart": {"htmlLabels": false}, "themeVariables": {"fontFamily": "arial"}}}%%
flowchart LR
  PUB["the portal<br/>account<br/>publisher"] -->|"may write"| Q[["queue<br/>REQUEST.<br/>APPROVED"]]
  Q -->|"may read"| CON["payroll's worker<br/>account<br/>consumer"]
  PUB -.->|"may not read"| X1(("no"))
  ANON["anyone without<br/>an account"] -.->|"refused"| X2(("no"))
  class Q today
  class PUB,CON there
  class X1,X2,ANON bad
  classDef today fill:#FEF3C7,stroke:#F59E0B,color:#1B1444
  classDef there fill:#E0E7FF,stroke:#4F46E5,color:#1B1444
  classDef later fill:#F8FAFC,stroke:#CBD5E1,color:#94A3B8,stroke-dasharray:4
  classDef bad fill:#FEE2E2,stroke:#DC2626,color:#1B1444
  classDef good fill:#DCFCE7,stroke:#16A34A,color:#1B1444
```

*In words: the portal may only write to the queue and payroll may only read from it. Nobody gets in without an account.*


```bash
sed 's/assword="[^"]*"/assword="(hidden)"/' /opt/lab/kit/activemq/activemq.xml | grep -E 'queue |authenticationUser|authorizationEntry|transportConnector |anonymous'
sudo install -o activemq -g activemq -m 640 /opt/lab/kit/activemq/activemq.xml /opt/activemq/base/conf/activemq.xml
```

**Expected:** the queue `REQUEST.APPROVED`; two users, `publisher` (group `publishers`) and `consumer` (group `consumers`); for the queue `read="consumers" write="publishers"`; `anonymousAccessAllowed="false"`; one connector on `tcp://127.0.0.1:61616`.

**Why it matters.** The portal may only write, payroll may only read. If the portal's password leaks, nobody can read payroll's messages with it. The connector listens on this machine only: nothing outside can reach the broker. And the stock web console is not in this file at all: what is not started cannot be attacked.

## Exercise 3: A service, and proof

`Exercise 3 of 6` ●●●○○○

```bash
sudo tee /etc/systemd/system/activemq.service >/dev/null <<'UNIT'
[Unit]
Description=Apache ActiveMQ Classic 6 (portal approvals)
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=activemq
Group=activemq
ExecStart=/opt/activemq/home/bin/activemq console
SuccessExitStatus=143
Restart=on-failure
RestartSec=5
NoNewPrivileges=true
UMask=0027

[Install]
WantedBy=multi-user.target
UNIT
sudo systemctl daemon-reload
sudo systemctl enable --now activemq
sleep 12
systemctl is-active activemq
ps -o user= -C java | sort | uniq -c
sudo ss -ltn | grep 61616
lab status
```

**Expected:** `active`; Java processes of `activemq` and `tomcat` (and none of `root`); a listener on `[::ffff:127.0.0.1]:61616` (this machine's own address, written the IPv6 way); `lab status` shows four of five running.

## Exercise 4: An approval, and where it waits

`Exercise 4 of 6` ●●●●○○

```mermaid
%%{init: {"flowchart": {"htmlLabels": false}, "themeVariables": {"fontFamily": "arial"}}}%%
flowchart LR
  B(["bob approves"]) --> TX["one transaction<br/>in the<br/>database:<br/>request<br/>APPROVED<br/>+ outbox<br/>row PENDING"]
  TX -->|"Publish next event"| Q[["the queue<br/>waits on disk"]]
  Q -->|"when payroll is up"| W["payroll's worker"]
  W --> N["a row in<br/>request_<br/>notifications"]
  class TX,Q today
  class W,N there
  classDef today fill:#FEF3C7,stroke:#F59E0B,color:#1B1444
  classDef there fill:#E0E7FF,stroke:#4F46E5,color:#1B1444
  classDef later fill:#F8FAFC,stroke:#CBD5E1,color:#94A3B8,stroke-dasharray:4
  classDef bad fill:#FEE2E2,stroke:#DC2626,color:#1B1444
  classDef good fill:#DCFCE7,stroke:#16A34A,color:#1B1444
```

*In words: the approval and its event are saved together in the database. Publishing moves the event into the queue. It waits there until payroll's worker takes it and writes its notification.*


> **Predict first.** Bob is about to approve a request. If ActiveMQ were stopped at this moment, would his approval fail?

In Firefox, sign in as `bob` and open **Manage requests**. Approve alice's request `Laptop stand`.

**Expected:** `Decision saved. Approved requests have a pending outbox event.`

```bash
PORTAL_PW=$(lab passwords | awk '$1=="portal_lab"{print $2}')
sqlplus -s /nolog <<SQL
set sqlblanklines on
connect portal_lab/"$PORTAL_PW"@//localhost:1521/FREEPDB1
set linesize 120
column status format a10
select request_id, status, to_char(sent_at,'HH24:MI:SS') sent from request_outbox order by created_at;
SQL
```

**Expected:** one row with status `PENDING` and no time under `SENT`.

**Why it matters.** The approval and its event were written to the database in one transaction: both happened or neither did. This table is the "outbox". The broker was not involved yet, so the approval would have worked even with ActiveMQ stopped.

## Exercise 5: Publish, and look into the queue without taking anything

`Exercise 5 of 6` ●●●●●○

On bob's page, press **Publish next event**.

**Expected:** `One event published to ActiveMQ.`

> **Predict first.** One event is published, and payroll's worker is not running. Is the message lost?

Payroll's tools are in the supplier's delivery. Put them in a folder of your own, with payroll's account settings:

```bash
mkdir -p ~/payroll && cp -r /opt/lab/kit/prebuilt /opt/lab/kit/scripts ~/payroll/
cp /opt/lab/kit/scripts/worker-env.example ~/payroll/worker-env.local && chmod 600 ~/payroll/worker-env.local
cd ~/payroll && . ./worker-env.local
bash scripts/browse-queue.sh 2>/dev/null
```

**Expected:** one line `event=... request=...` and `Messages observed (not consumed): 1`.

**Why it matters.** Payroll's worker is not running. The message waits in the broker, on disk (`/opt/activemq/base/data/kahadb`). That is the answer to the ticket: payroll can be down for an hour.

## Exercise 6: Payroll's worker takes it

`Exercise 6 of 6` ●●●●●●

The worker runs until you stop it with Ctrl+C. Here it is given 15 seconds.

```bash
cd ~/payroll && . ./worker-env.local
timeout 15 bash scripts/run-worker.sh 2>/dev/null || true
bash scripts/browse-queue.sh 2>/dev/null
sqlplus -s /nolog <<SQL
set sqlblanklines on
connect portal_lab/"$PORTAL_PW"@//localhost:1521/FREEPDB1
@/opt/lab/kit/oracle/03_verify.sql
SQL
cd ~
```

**Expected:** `Worker waiting on REQUEST.APPROVED`, a line for the processed event, then `Messages observed (not consumed): 0`. In the database: the request `APPROVED` by `bob`, the outbox row `SENT` with a time, and one row in `request_notifications`.

### Break-fix challenge
Payroll reports: "Our worker stopped connecting after last night's password rotation."

> **Predict first.** "Stopped connecting." Name two quite different faults that both look like this from payroll's side.

```bash
FAULT=rotated-last-night
sed -i "s|^export MQ_PASSWORD=.*|export MQ_PASSWORD=$FAULT|" ~/payroll/worker-env.local
cd ~/payroll && . ./worker-env.local
bash scripts/browse-queue.sh 2>&1 | grep -m1 -iE 'invalid|denied|SecurityException' || true
cd ~
```

**Expected:** an error that names the user and says the user name or password is invalid. Is the broker down? Is the queue gone? Decide from the message, and from `lab status`, before you open the fix.

**The case file.** Fill in the last line before you open the fix.

| | What you have |
|---|---|
| **The symptom** | the worker cannot connect, since last night's password rotation |
| **What the error says** | it names the user, and says the user name or password is invalid |
| **What `lab status` says** | read it before you decide |
| **The question** | is this an outage, or an answer? |
| **Your suspect** | ................................................ |

<details><summary>The fix</summary>

```bash
lab status | grep ActiveMQ
cp /opt/lab/kit/scripts/worker-env.example ~/payroll/worker-env.local && chmod 600 ~/payroll/worker-env.local
cd ~/payroll && . ./worker-env.local
bash scripts/browse-queue.sh 2>/dev/null
cd ~
```

**Expected:** the broker is `running`, and with the right settings: `Messages observed (not consumed): 0`. The broker answered and refused the account: a refused sign-in is an answer, not an outage. Nothing was lost meanwhile; the message would have waited.
</details>

## Ticket LF-106: what changed

|  | Before | Now |
|---|---|---|
| An approval while payroll is down | would be lost, or would block the manager | waits in the queue, on disk, until payroll is back |
| Who may do what | one account for everything | the portal writes, payroll reads, nobody else gets in |
| Proof that it arrived | none | the outbox row is `SENT`, and payroll wrote its notification |

## Before you move on

Answer from memory first. Then open the answers.

1. Why does bob's approval succeed even when the broker is stopped?
2. The portal's broker password leaks. Can the thief read payroll's messages?
3. "User name or password is invalid": is the broker down?

<details><summary>Answers</summary>

1. The approval and its outbox row are written to the database in one transaction. The broker is only needed when the event is published.
2. No. The account `publisher` may write to the queue and may not read from it.
3. No. The broker answered and refused the account. A refused sign-in is an answer, not an outage.

</details>

## Check your work

```bash
lab check m06
```

**Expected:** `PASS  module 06: every check passed`.

## Clean-up
Nothing to remove. `~/payroll` is used again in module 08.

## Troubleshooting
| Symptom | Cause | Fix |
|---|---|---|
| `ls: cannot open directory '/opt/activemq': Permission denied`, or the service ends at once | the folder `/opt/activemq` was made closed to everyone but root (a terminal whose file mask was changed earlier) | `sudo chmod 755 /opt/activemq`, then `umask 022` in that terminal (or open a new one) |
| the service ends at once; the journal says `Permission denied` under `/opt/activemq/base` | `base` is not owned by `activemq` | `sudo chown -R activemq:activemq /opt/activemq/base` |
| the service runs, nothing on 61616 | `activemq.xml` is not well-formed, or the stock file is still in `base/conf` | `sudo journalctl -u activemq -n 60`; repeat Exercise 2 |
| "No pending event." on Publish | nothing is approved and unsent | approve a request first (Exercise 4) |
| Publish shows an error | the broker is down, or the publisher's password in `requests.xml` is wrong | `lab status`; the `mq.` parameters in `requests.xml` |
| `Missing Oracle ojdbc11 JAR` from the worker | `~/payroll/prebuilt/worker-lib` has no driver | copy `/opt/lab/downloads/ojdbc11.jar` there |

---

[← Module 05](../m05/README.md) · [All modules](../README.md) · [Module 07 →](../m07/README.md)
