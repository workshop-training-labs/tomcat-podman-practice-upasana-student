# Module 03: Connect Tomcat to the database

> **Ticket LF-103** · from: the database administrator
> "You get one account and ten connections. Show me the pool, and what you see when the database is away."
> **Done when:** the portal is deployed with its connection pool `jdbc/PortalDB`, and you have read three different connection failures (Exercises 3 and 5).

**Time:** 2 hours · **Day 1, session 3**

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
  DB[("Oracle<br/>database<br/>the pool<br/>jdbc/PortalDB")]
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
  class DB today
  class T1 there
  class B,PX,T2,LDAP,MQ,W later
  classDef today fill:#FEF3C7,stroke:#F59E0B,color:#1B1444
  classDef there fill:#E0E7FF,stroke:#4F46E5,color:#1B1444
  classDef later fill:#F8FAFC,stroke:#CBD5E1,color:#94A3B8,stroke-dasharray:4
  classDef bad fill:#FEE2E2,stroke:#DC2626,color:#1B1444
  classDef good fill:#DCFCE7,stroke:#16A34A,color:#1B1444
```

*In words: today the portal gets its connection to the database: a user, three tables and a pool of at most ten connections that Tomcat owns.*


## Your route

```mermaid
%%{init: {"flowchart": {"htmlLabels": false}, "themeVariables": {"fontFamily": "arial"}}}%%
flowchart LR
  E1["1 · The driver<br/>belongs<br/>to the server"] --> E2["2 · The user<br/>and the tables"] --> E3["3 · Three<br/>failures,<br/>three numbers"] --> E4["4 · Read the<br/>settings file"] --> E5["5 · The real<br/>deployment"]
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
- Put the Oracle JDBC driver where a server-managed pool needs it.
- Create the application's database user and tables with the supplied scripts.
- Tell three connection failures apart by their error number.
- Deploy the portal with its settings in a file outside the WAR.

## Starting state
Module 02 is done: version 001 runs, without any settings.

```bash
lab check m02 | tail -1
lab status | head -1
```

**Expected:** `PASS  module 02: every check passed` and `running      Oracle database (port 1521)`.

## Exercise 1: The driver belongs to the server

`Exercise 1 of 5` ●○○○○

```mermaid
%%{init: {"flowchart": {"htmlLabels": false}, "themeVariables": {"fontFamily": "arial"}}}%%
flowchart LR
  APP["the portal<br/>(WAR)<br/>asks for<br/>a name:<br/>jdbc/PortalDB"] --> POOL["Tomcat's pool<br/>at most 10<br/>connections"]
  DRV["ojdbc11.jar<br/>in base/lib<br/>· one copy"] -.->|"loaded by Tomcat itself"| POOL
  POOL --> ORA[("Oracle<br/>service<br/>FREEPDB1")]
  class POOL,DRV today
  class APP,ORA there
  classDef today fill:#FEF3C7,stroke:#F59E0B,color:#1B1444
  classDef there fill:#E0E7FF,stroke:#4F46E5,color:#1B1444
  classDef later fill:#F8FAFC,stroke:#CBD5E1,color:#94A3B8,stroke-dasharray:4
  classDef bad fill:#FEE2E2,stroke:#DC2626,color:#1B1444
  classDef good fill:#DCFCE7,stroke:#16A34A,color:#1B1444
```

*In words: the application only knows a name. Tomcat owns the pool behind that name, so Tomcat itself must be able to load the database driver.*


```bash
unzip -p /opt/lab/downloads/ojdbc11.jar META-INF/MANIFEST.MF | grep -i 'Implementation-Version'
sudo install -o tomcat -g tomcat -m 640 /opt/lab/downloads/ojdbc11.jar /opt/tomcat/base/lib/ojdbc11.jar
sudo ls -l /opt/tomcat/base/lib/
```

**Expected:** a version line starting `23.`, and `ojdbc11.jar` owned by `tomcat`.

**Why it matters.** The pool is created by Tomcat, not by the application, so Tomcat's own class loader must find the driver: `lib` in `CATALINA_BASE`. A second copy inside the WAR's `WEB-INF/lib` is a classic source of "No suitable driver" and of memory leaks on redeploy. One driver, in one place.

## Exercise 2: The application's user and tables

`Exercise 2 of 5` ●●○○○

Read the two passwords into variables. They stay off the screen and out of your command history.

```bash
ADMIN_PW=$(lab passwords | awk '$1=="admin"{print $2}')
PORTAL_PW=$(lab passwords | awk '$1=="portal_lab"{print $2}')
sqlplus -s /nolog <<SQL
set sqlblanklines on
connect system/"$ADMIN_PW"@//localhost:1521/FREEPDB1
@/opt/lab/kit/oracle/01_create_user.sql
SQL
sqlplus -s /nolog <<SQL
set sqlblanklines on
connect portal_lab/"$PORTAL_PW"@//localhost:1521/FREEPDB1
@/opt/lab/kit/oracle/02_schema.sql
SQL
```

**Expected:** `CON_NAME` `FREEPDB1`, `User created.`, `Grant succeeded.`, then `Table created.` three times and `Index created.` twice.

```bash
sqlplus -s /nolog <<SQL
set sqlblanklines on
connect portal_lab/"$PORTAL_PW"@//localhost:1521/FREEPDB1
select table_name from user_tables order by 1;
select 1 from dual;
SQL
```

**Expected:** `EMPLOYEE_REQUESTS`, `REQUEST_NOTIFICATIONS`, `REQUEST_OUTBOX`, and `1`.

**Why it matters.** `connect` inside sqlplus keeps the password out of the process list, where `sqlplus user/password@...` on the command line would show it to every user of the machine. The account `portal_lab` may create a session, tables and sequences, and nothing else: the application cannot touch another team's data.

## Exercise 3: Three failures, three numbers

`Exercise 3 of 5` ●●●○○

```mermaid
%%{init: {"flowchart": {"htmlLabels": false}, "themeVariables": {"fontFamily": "arial"}}}%%
flowchart TD
  Q1{"Does anything<br/>listen<br/>at that address<br/>and port?"} -->|no| E1["ORA-12541<br/>the network,<br/>or a stopped<br/>listener"]
  Q1 -->|yes| Q2{"Does the<br/>listener know<br/>the service<br/>name?"}
  Q2 -->|no| E2["ORA-12514<br/>a wrong name<br/>in your URL"]
  Q2 -->|yes| Q3{"Does the<br/>database<br/>accept<br/>user and<br/>password?"}
  Q3 -->|no| E3["ORA-01017<br/>the account:<br/>yours or the<br/>DBA's"]
  Q3 -->|yes| OK["connected"]
  class E1,E2,E3 bad
  class OK good
  classDef today fill:#FEF3C7,stroke:#F59E0B,color:#1B1444
  classDef there fill:#E0E7FF,stroke:#4F46E5,color:#1B1444
  classDef later fill:#F8FAFC,stroke:#CBD5E1,color:#94A3B8,stroke-dasharray:4
  classDef bad fill:#FEE2E2,stroke:#DC2626,color:#1B1444
  classDef good fill:#DCFCE7,stroke:#16A34A,color:#1B1444
```

*In words: a connection passes three gates in order: is anything listening, does it know the service, does it accept the account. Each gate has its own error number, and the number tells you who to call.*


> **Predict first.** A wrong password, a wrong service name, and a port where nothing listens: three different error numbers, or the same one three times?

Before the application ever connects, learn what each failure looks like. You will see these again in Tomcat's log.

```bash
echo "--- 1: wrong password"
sqlplus -s -L /nolog <<SQL | grep -m1 ORA- || true
set sqlblanklines on
connect portal_lab/"not-the-password"@//localhost:1521/FREEPDB1
SQL
echo "--- 2: wrong service name"
sqlplus -s -L /nolog <<SQL | grep -m1 ORA- || true
set sqlblanklines on
connect portal_lab/"$PORTAL_PW"@//localhost:1521/PORTALPDB
SQL
echo "--- 3: wrong port"
sqlplus -s -L /nolog <<SQL | grep -m1 ORA- || true
set sqlblanklines on
connect portal_lab/"$PORTAL_PW"@//localhost:1522/FREEPDB1
SQL
```

**Expected:** `ORA-01017` (the listener and the database answered, the password was refused), `ORA-12514` (the listener answered and does not know that service), `ORA-12541` (nothing listens there at all).

**Why it matters.** The number tells you who to call. 01017 is yours or the DBA's account. 12514 is a wrong name in your URL. 12541 is the network or a stopped listener. Ten wrong passwords in a row lock the account (`ORA-28000`), so a pool with a wrong password can lock out the real application within seconds.

## Exercise 4: Read the settings file before you use it

`Exercise 4 of 5` ●●●●○

```bash
sed 's/assword="[^"]*"/assword="(hidden)"/' /opt/lab/kit/tomcat/requests.xml
```

**Expected:** a `<Context>` with a `<Realm>` (where sign-ins are checked; module 05), a `<Resource name="jdbc/PortalDB">` and three `mq.` parameters (module 06).

Look at the `<Resource>`:

| Setting | Value | What it means |
|---|---|---|
| `url` | `jdbc:oracle:thin:@//127.0.0.1:1521/FREEPDB1` | host, port and service, as in Exercise 3 |
| `initialSize` | 0 | no connection is opened at start: Tomcat starts even when the database is away |
| `maxTotal` | 10 | the DBA's limit of ten connections |
| `maxWaitMillis` | 5000 | a request waits at most 5 seconds for a free connection, then fails |
| `testOnBorrow` with `validationQuery` | `SELECT 1 FROM DUAL` | a connection is tested before it is handed out, so a database restart does not leave dead connections in the pool |

## Exercise 5: The real deployment

`Exercise 5 of 5` ●●●●●

The rehearsal version goes. The portal is deployed again under its plain name, with its settings in a file **outside** the WAR.

```bash
D="deployer:$(cat ~/deployer.pass)"
curl -s -u "$D" "http://localhost:8080/manager/text/undeploy?path=/requests&version=001"
sudo systemctl stop tomcat
sudo install -d -o tomcat -g tomcat -m 750 /opt/tomcat/base/conf/Catalina/localhost
sudo install -o tomcat -g tomcat -m 640 /opt/lab/kit/tomcat/requests.xml /opt/tomcat/base/conf/Catalina/localhost/requests.xml
sudo install -o tomcat -g tomcat -m 640 /opt/tomcat/staging/requests.war /opt/tomcat/base/webapps/requests.war
sudo systemctl start tomcat
sleep 10
curl -s -u "$D" http://localhost:8080/manager/text/list | grep requests
curl -s -o /dev/null -w '%{http_code}\n' http://localhost:8080/requests/
```

**Expected:** `OK - Undeployed application at context path [/requests##001]`, then `/requests:running:0:requests` and `200`.

**Why it matters.** The file's name is the address: `requests.xml` configures `/requests`. Passwords and addresses live in the server's configuration, readable only by `tomcat`, and the WAR stays exactly as delivered. The same WAR runs in test and in production; only this file differs.

```mermaid
%%{init: {"flowchart": {"htmlLabels": false}, "themeVariables": {"fontFamily": "arial"}}}%%
flowchart LR
  W["requests.war<br/>exactly as<br/>delivered"] --> A["/requests<br/>the running<br/>portal"]
  X["conf/Catalina/<br/>localhost/<br/>requests.xml<br/>addresses,<br/>the pool,<br/>passwords<br/>readable by<br/>tomcat only"] --> A
  class X today
  class W,A there
  classDef today fill:#FEF3C7,stroke:#F59E0B,color:#1B1444
  classDef there fill:#E0E7FF,stroke:#4F46E5,color:#1B1444
  classDef later fill:#F8FAFC,stroke:#CBD5E1,color:#94A3B8,stroke-dasharray:4
  classDef bad fill:#FEE2E2,stroke:#DC2626,color:#1B1444
  classDef good fill:#DCFCE7,stroke:#16A34A,color:#1B1444
```

*In words: the running portal is made of two things: the WAR, which never changes, and one settings file outside it, whose name decides the address.*


The pool has not opened a connection yet (`initialSize` 0). The first signed-in request does that, in module 04.

### Break-fix challenge
A colleague "secured" the settings file. Apply their change and restart.

> **Predict first.** The settings file will belong to root, and only root may read it. Safer, surely. What will the portal answer?

```bash
sudo chown root:root /opt/tomcat/base/conf/Catalina/localhost/requests.xml
sudo chmod 600 /opt/tomcat/base/conf/Catalina/localhost/requests.xml
sudo systemctl restart tomcat
sleep 10
curl -s -o /dev/null -w '%{http_code}\n' http://localhost:8080/requests/
curl -s -u "deployer:$(cat ~/deployer.pass)" http://localhost:8080/manager/text/list | grep requests
```

**Expected:** `404`, and the Manager lists the portal as `stopped`. Find the reason in the journal before you open the fix.

**The case file.** Fill in the last line before you open the fix.

| | What you have |
|---|---|
| **The symptom** | `404`, and the Manager lists the portal as `stopped` |
| **What works** | Tomcat runs, and the Manager answers |
| **What changed** | the owner and the mode of one file |
| **Where Tomcat says what went wrong** | the journal: `journalctl -u tomcat` |
| **Your suspect** | ................................................ |

<details><summary>The fix</summary>

```bash
sudo journalctl -u tomcat --no-pager -n 200 | grep -m2 -iE 'requests.xml|Permission denied' || true
sudo chown tomcat:tomcat /opt/tomcat/base/conf/Catalina/localhost/requests.xml
sudo chmod 640 /opt/tomcat/base/conf/Catalina/localhost/requests.xml
sudo systemctl restart tomcat
sleep 10
curl -s -o /dev/null -w '%{http_code}\n' http://localhost:8080/requests/
```

**Expected:** `SEVERE ... Error deploying deployment descriptor [...requests.xml]`, then `200`. The file must be unreadable for *other* users, but the user Tomcat runs as has to read it. "Secure" is `tomcat:tomcat` with mode 640, not root with 600.
</details>

## Ticket LF-103: what changed

| The DBA asked | You delivered |
|---|---|
| one account | `portal_lab`: a session, tables, sequences, and nothing else |
| ten connections | a pool that opens them when needed, never more than 10 |
| "show me the pool" | `jdbc/PortalDB`, in a settings file outside the WAR |
| "what you see when the database is away" | three failures you can tell apart by their number |

## Before you move on

Answer from memory first. Then open the answers.

1. The log shows `ORA-12541`. Who do you call?
2. Why is the driver in `lib` of `CATALINA_BASE` and not inside the WAR?
3. What does the *name* of the file `requests.xml` decide?

<details><summary>Answers</summary>

1. The network team or whoever runs the listener: nothing listens at that address and port. It is not the password.
2. Tomcat creates the pool, so Tomcat's own class loader must find the driver. One driver, in one place.
3. The address: it configures `/requests`.

</details>

## Check your work

```bash
lab check m03
```

**Expected:** `PASS  module 03: every check passed`.

## Clean-up
Nothing to remove. The portal is deployed; module 04 signs in to it.

## Troubleshooting
| Symptom | Cause | Fix |
|---|---|---|
| `ORA-01920: user name 'PORTAL_LAB' conflicts` | script 01 was run twice | nothing; the user exists |
| `ORA-00955: name is already used` | script 02 was run twice | nothing; the tables exist |
| `sqlplus: command not found` | a shell from before the image's profile was read | open a new terminal |
| `ORA-28000: The account is locked` | ten wrong passwords in a row | as SYSTEM: `alter user portal_lab account unlock;` |
| `/requests` answers `404` after the deployment | the settings file is not readable by `tomcat`, or is not well-formed | `sudo journalctl -u tomcat -n 200`, look for `requests.xml` |

---

[← Module 02](../m02/README.md) · [All modules](../README.md) · [Module 04 →](../m04/README.md)
