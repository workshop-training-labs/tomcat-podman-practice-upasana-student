# Module 04: Guided lab: one request, kept safe

> **Ticket LF-104** · from: the HR service desk
> "People ask whether a request they sent survives when the portal is restarted. On the old server it did not always."
> **Done when:** the request you submitted is still there after a restart of Tomcat (Exercise 4).

**Time:** 2.5 hours · **Day 1, session 4** · guided lab with recap

## Where you are

The whole portal as it will stand at the end of the week. **Amber** is what you work on in this module, blue is there already, grey comes later.

```mermaid
%%{init: {"flowchart": {"htmlLabels": false}, "themeVariables": {"fontFamily": "arial"}}}%%
flowchart LR
  B([Browser])
  PX["Nginx<br/>proxy"]
  T1["Tomcat<br/>+ the portal"]
  T2["Tomcat<br/>node 2"]
  LDAP[("directory<br/>(LDAP)<br/>who is who")]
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
  class LDAP today
  class T1,DB there
  class B,PX,T2,MQ,W later
  classDef today fill:#FEF3C7,stroke:#F59E0B,color:#1B1444
  classDef there fill:#E0E7FF,stroke:#4F46E5,color:#1B1444
  classDef later fill:#F8FAFC,stroke:#CBD5E1,color:#94A3B8,stroke-dasharray:4
  classDef bad fill:#FEE2E2,stroke:#DC2626,color:#1B1444
  classDef good fill:#DCFCE7,stroke:#16A34A,color:#1B1444
```

*In words: today the directory joins. With it a person can sign in for the first time, and one request travels from the browser through Tomcat into the database.*


## Your route

```mermaid
%%{init: {"flowchart": {"htmlLabels": false}, "themeVariables": {"fontFamily": "arial"}}}%%
flowchart LR
  E1["1 · Start the<br/>directory"] --> E2["2 · Sign<br/>in, send<br/>a request"] --> E3["3 · Follow it into<br/>the database"] --> E4["4 · Restart,<br/>look again"] --> E5["5 · The<br/>WAR is still<br/>the<br/>delivered file"]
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
- Bring the three pieces of day 1 together: Tomcat, the database pool, and the unchanged WAR.
- Sign in through the company directory and send a first request.
- Follow that request into the database, and prove it survives a restart.
- Diagnose a database fault from Tomcat's side.

## Starting state
Module 03 is done: the portal is deployed with its settings, nobody can sign in yet.

```bash
lab check m03 | tail -1
```

**Expected:** `PASS  module 03: every check passed`.

## Exercise 1: Start the company directory

`Exercise 1 of 5` ●○○○○

The portal asks a directory (an LDAP server) who a person is and which roles they have. The directory is prepared for you and starts with one command.

```bash
lab ldap start
lab status
```

**Expected:** `PASS  the LDAP server is ready on port 1389`, then `running` for the database, the LDAP server and Tomcat.

The LDAP server runs as a container (a packaged program with its own files, started by Podman). Today you treat it as a service that is simply there. Module 11 opens the box.

## Exercise 2: Sign in and send a request

`Exercise 2 of 5` ●●○○○

```mermaid
%%{init: {"flowchart": {"htmlLabels": false}, "themeVariables": {"fontFamily": "arial"}}}%%
sequenceDiagram
  actor alice
  participant T as Tomcat + the portal
  participant D as the directory
  participant P as pool jdbc/PortalDB
  participant O as Oracle
  alice->>T: sign in (name, password)
  T->>D: is this alice? which roles?
  D-->>T: yes · EMPLOYEE
  alice->>T: new request "Laptop stand"
  T->>P: a connection, please
  P->>O: the pool's first connection
  T->>O: one new row, status PENDING
  T-->>alice: Request submitted.
```

*In words: one click uses everything built today: Tomcat asks the directory who alice is, the portal asks Tomcat for a connection, and the pool opens its first connection to the database.*


The lab's passwords are on the machine:

```bash
lab passwords | awk '{print $1}' | sed -n '3,$p'
```

**Expected:** the account names, among them `alice` (an employee) and `bob` (a manager). `lab passwords` without the rest shows the passwords too.

In Firefox, open the bookmark **Portal (Tomcat, port 8080)** and choose **Sign in to the portal**. Sign in as `alice` with her password from `lab passwords`.

**Expected:** the page "My requests", with an empty list.

Create a request: title `Laptop stand`, details `For desk 14 in the Pune depot`. Submit it.

**Expected:** the message `Request submitted.` and the request in the list with status `PENDING`.

**Why it matters.** This one click used everything you built today: Tomcat asked the directory about alice, the application asked Tomcat for a connection from `jdbc/PortalDB`, and the pool opened its first connection to Oracle.

## Exercise 3: Follow the request into the database

`Exercise 3 of 5` ●●●○○

```bash
PORTAL_PW=$(lab passwords | awk '$1=="portal_lab"{print $2}')
sqlplus -s /nolog <<SQL
set sqlblanklines on
connect portal_lab/"$PORTAL_PW"@//localhost:1521/FREEPDB1
@/opt/lab/kit/oracle/03_verify.sql
SQL
```

**Expected:** one row: `alice`, `Laptop stand`, `PENDING`. The other two queries return no rows yet.

How many connections does the pool hold now?

```bash
ADMIN_PW=$(lab passwords | awk '$1=="admin"{print $2}')
sqlplus -s /nolog <<SQL
set sqlblanklines on
connect system/"$ADMIN_PW"@//localhost:1521/FREEPDB1
select count(*) as portal_sessions from v\$session where username = 'PORTAL_LAB';
SQL
```

**Expected:** a small number, 1 or 2: the pool opens connections when it needs them, up to 10. This is the view the database administrator has of you.

## Exercise 4: Restart, and look again

`Exercise 4 of 5` ●●●●○

> **Predict first.** Tomcat is about to be restarted. Two things exist right now: alice's sign-in and her request. Which of them will still be there?

```bash
sudo systemctl restart tomcat
sleep 10
systemctl is-active tomcat
```

In Firefox, reload the page. You are asked to sign in again (the session lived in Tomcat's memory and is gone). Sign in as `alice`.

**Expected:** the request `Laptop stand` is still in the list.

```bash
sqlplus -s /nolog <<SQL
set sqlblanklines on
connect portal_lab/"$PORTAL_PW"@//localhost:1521/FREEPDB1
select count(*) as requests_after_restart from employee_requests;
SQL
```

**Expected:** `1`.

**Why it matters.** What must survive lives in the database. What may be lost (who is signed in) lives in Tomcat. Module 10 makes even the sign-in survive.

```mermaid
%%{init: {"flowchart": {"htmlLabels": false}, "themeVariables": {"fontFamily": "arial"}}}%%
flowchart LR
  subgraph T["in Tomcat's memory"]
    S["who is signed in<br/>the session"]
  end
  subgraph O["in the database"]
    R["the request<br/>Laptop stand<br/>· PENDING"]
  end
  RS(["a restart<br/>of Tomcat"]) -->|"gone"| S
  RS -->|"untouched"| R
  class S bad
  class R good
  classDef today fill:#FEF3C7,stroke:#F59E0B,color:#1B1444
  classDef there fill:#E0E7FF,stroke:#4F46E5,color:#1B1444
  classDef later fill:#F8FAFC,stroke:#CBD5E1,color:#94A3B8,stroke-dasharray:4
  classDef bad fill:#FEE2E2,stroke:#DC2626,color:#1B1444
  classDef good fill:#DCFCE7,stroke:#16A34A,color:#1B1444
```

*In words: a restart empties Tomcat's memory, so the sign-in is gone. The request is a row in the database, so it is untouched.*


## Exercise 5: The WAR is still the delivered file

`Exercise 5 of 5` ●●●●●

```bash
sha256sum /opt/lab/kit/prebuilt/requests.war | cut -d' ' -f1
sudo sha256sum /opt/tomcat/base/webapps/requests.war | cut -d' ' -f1
```

**Expected:** the same value twice. Everything you configured today is outside the WAR.

### Break-fix challenge
"The portal lets me sign in and then shows an error." Apply the fault, then sign in as alice in Firefox.

> **Predict first.** The complaint says: signing in works, then an error. Before you look at anything: which pieces has that already proven healthy, and which one is left?

```bash
FAULT=changed-last-night
sudo sed -i "s|\(username=\"portal_lab\" password=\)\"[^\"]*\"|\1\"$FAULT\"|" /opt/tomcat/base/conf/Catalina/localhost/requests.xml
sudo grep -c "$FAULT" /opt/tomcat/base/conf/Catalina/localhost/requests.xml
sudo systemctl restart tomcat
sleep 10
```

**Expected:** signing in works (the directory is fine), and the portal answers `503` with an error page. Find the error number in Tomcat's log before you open the fix. Do not try many times: remember what ten wrong passwords do.

**The case file.** Fill in the last line before you open the fix.

| | What you have |
|---|---|
| **The symptom** | the sign-in is accepted, then the portal answers `503` |
| **Proven healthy** | the directory (it accepted alice) and Tomcat (it answers) |
| **What the page needs next** | a connection from the pool |
| **Where the number is** | Tomcat's log; you met the numbers in module 03, Exercise 3 |
| **Careful** | do not try many times: remember what ten wrong passwords do |
| **Your suspect** | ................................................ |

<details><summary>The fix</summary>

```bash
sudo grep -rhm1 -o 'ORA-[0-9]*[^;]*' /opt/tomcat/base/logs/ | head -1
sudo journalctl -u tomcat --no-pager -n 300 | grep -m1 -o 'ORA-[0-9]*' || true
sudo sed -i "s|username=\"portal_lab\" password=\"[^\"]*\"|username=\"portal_lab\" password=\"$PORTAL_PW\"|" /opt/tomcat/base/conf/Catalina/localhost/requests.xml
sudo systemctl restart tomcat
sleep 10
```

**Expected:** `ORA-01017`, the number from module 03, Exercise 3: the password in `requests.xml` is not the database's. After the fix alice sees her request again. Tomcat started without complaint both times, because the pool opens no connection at start; the fault showed only when a person needed data.
</details>

## Ticket LF-104: what changed

| | On the old server | Now |
|---|---|---|
| A request after a restart | did not always survive | a row in the database: you restarted, and it was there |
| Who is signed in | lost at a restart | still lost at a restart, and you know why: it lives in Tomcat's memory |
| The delivered WAR | nobody could say | the same checksum as on delivery |

## Before you move on

Answer from memory first. Then open the answers.

1. After a restart, which was gone and which was still there: the sign-in or the request? Why?
2. "Signing in works, then an error page." Which piece does that already prove healthy?
3. Tomcat started without complaint with a wrong database password. Why?

<details><summary>Answers</summary>

1. The sign-in was gone, because it lived in Tomcat's memory. The request was there, because it is a row in the database.
2. The directory, and Tomcat itself. What is left is the way to the database.
3. The pool opens no connection at start. The fault shows only when a person needs data.

</details>

## Check your work

```bash
lab check m04
```

**Expected:** `PASS  module 04: every check passed`.

## Recap of day 1
- The program (`home`) and your installation (`base`) are separate; the service runs as `tomcat`.
- Deployment has its own account; a version can be taken back.
- The driver belongs to the server; the settings live outside the WAR; the WAR is unchanged.
- A request survives a restart because it is in the database.

Still wrong, and tomorrow's first ticket: anyone on the network could read the passwords people type, and approvals go nowhere.

## Clean-up
Nothing to remove. Leave the LDAP server running: it stays on, also after a restart of the VM.

## Troubleshooting
| Symptom | Cause | Fix |
|---|---|---|
| the sign-in page comes back with "Sign-in failed" | wrong password, or the LDAP server is not running | `lab status`; `lab ldap start` |
| `403` after signing in as `guest` | intended: guest has no role | sign in as alice |
| an error page after a correct sign-in | the pool cannot connect | the break-fix above; `lab status` for the database |
| `ORA-28000` in the log | the account is locked after ten wrong passwords | as SYSTEM: `alter user portal_lab account unlock;` |
| the request is missing after a restart | it was never submitted (no `Request submitted.`) | submit again; check with Exercise 3 |

---

[← Module 03](../m03/README.md) · [All modules](../README.md) · [Module 05 →](../m05/README.md)
