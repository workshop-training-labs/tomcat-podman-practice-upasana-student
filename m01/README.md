# Module 01: Install Tomcat the supported way

> **Ticket LF-101** · from: the operations lead
> "The old portal runs as root from someone's home folder. Install Tomcat the supported way, as its own user, as a service."
> **Done when:** Tomcat runs as a non-root service and you have restored its configuration from a backup (Exercise 6).

**Time:** 2 hours · **Day 1, session 1**

## Where you are

The whole portal as it will stand at the end of the week. **Amber** is what you work on in this module, blue is there already, grey comes later.

```mermaid
%%{init: {"flowchart": {"htmlLabels": false}, "themeVariables": {"fontFamily": "arial"}}}%%
flowchart LR
  B([Browser])
  PX["Nginx<br/>proxy"]
  T1["Tomcat<br/>(the portal<br/>comes in<br/>module<br/>02)"]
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
  class T1 today
  class DB there
  class B,PX,T2,LDAP,MQ,W later
  classDef today fill:#FEF3C7,stroke:#F59E0B,color:#1B1444
  classDef there fill:#E0E7FF,stroke:#4F46E5,color:#1B1444
  classDef later fill:#F8FAFC,stroke:#CBD5E1,color:#94A3B8,stroke-dasharray:4
  classDef bad fill:#FEE2E2,stroke:#DC2626,color:#1B1444
  classDef good fill:#DCFCE7,stroke:#16A34A,color:#1B1444
```

*In words: today only Tomcat itself is installed. The database runs already. The portal, the directory, the broker, the proxy and a second node come in later modules.*


## Your route

```mermaid
%%{init: {"flowchart": {"htmlLabels": false}, "themeVariables": {"fontFamily": "arial"}}}%%
flowchart LR
  E1["1 · Check and<br/>unpack"] --> E2["2 · Its own<br/>folder<br/>CATALINA_<br/>BASE"] --> E3["3 · JVM options<br/>in one place"] --> E4["4 · A systemd<br/>service"] --> E5["5 · Prove what<br/>runs"] --> E6["6 · Back<br/>up, break,<br/>read, restore"]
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
- Install Tomcat 11 from the binary archive and check what you downloaded.
- Separate the program (`CATALINA_HOME`) from your installation's own files (`CATALINA_BASE`).
- Run Tomcat as its own user under systemd, with JVM options in one known place.
- Back up the configuration, break it, read the failure, and restore it.

## Starting state
A new server: Java 21 is installed, the database runs, Tomcat is not installed. Check:

```bash
lab status
java -version 2>&1 | head -1
ls /opt/lab/downloads
```

**Expected:** `running      Oracle database (port 1521)`, every other line `not running`; `openjdk version "21...`; the two archives, their `.sha512` files and `ojdbc11.jar`.

## Exercise 1: Check the archive, then unpack it

`Exercise 1 of 6` ●○○○○○

The archive came from the Apache download site. The `.sha512` file beside it is Apache's own checksum.

```bash
cd /opt/lab/downloads
sha512sum apache-tomcat-11.0.30.tar.gz | cut -c1-32
cut -c1-32 apache-tomcat-11.0.30.tar.gz.sha512
```

**Expected:** the same 32 characters twice. (The full value is 128 characters; compare all of it when it matters.)

> **Predict first.** The program files of Tomcat: should they belong to the user `tomcat`, who runs it, or to `root`? Decide, then read the **Why it matters** below.

Create the user Tomcat will run as. It has no shell and no password: nobody signs in as it.

```bash
sudo useradd --system --user-group --home-dir /opt/tomcat --shell /sbin/nologin tomcat
sudo mkdir -p /opt/tomcat
sudo tar -xzf /opt/lab/downloads/apache-tomcat-11.0.30.tar.gz -C /opt/tomcat
sudo ln -sfn apache-tomcat-11.0.30 /opt/tomcat/home
sudo chown -R root:tomcat /opt/tomcat/apache-tomcat-11.0.30
sudo chmod -R g+rX,o-rwx /opt/tomcat/apache-tomcat-11.0.30
ls -l /opt/tomcat
```

**Expected:** `home -> apache-tomcat-11.0.30`, and the folder owned by `root`, group `tomcat`.

**Why it matters.** The program belongs to root and Tomcat can only read it. If the application is ever broken into, the intruder runs as `tomcat` and cannot change Tomcat itself. The link `home` is what everything else points to: the next version is unpacked beside this one, and one link changes.

## Exercise 2: Give this installation its own folder (CATALINA_BASE)

`Exercise 2 of 6` ●●○○○○

```mermaid
%%{init: {"flowchart": {"htmlLabels": false}, "themeVariables": {"fontFamily": "arial"}}}%%
flowchart TB
  O["/opt/tomcat"] --> H["home · a link"]
  O --> BASE["base ·<br/>CATALINA_<br/>BASE<br/>yours: conf,<br/>webapps, logs,<br/>work"]
  H --> V1["apache-tomcat-<br/>11.0.30 ·<br/>CATALINA_<br/>HOME<br/>the program ·<br/>owned by root<br/>· Tomcat may<br/>only read it"]
  H -.->|"at the next upgrade the link<br/>moves"| V2["apache-tomcat-<br/>NEXT"]
  class BASE today
  class V1,H there
  class V2 later
  classDef today fill:#FEF3C7,stroke:#F59E0B,color:#1B1444
  classDef there fill:#E0E7FF,stroke:#4F46E5,color:#1B1444
  classDef later fill:#F8FAFC,stroke:#CBD5E1,color:#94A3B8,stroke-dasharray:4
  classDef bad fill:#FEE2E2,stroke:#DC2626,color:#1B1444
  classDef good fill:#DCFCE7,stroke:#16A34A,color:#1B1444
```

*In words: one folder is the program, shared and read-only. One folder is yours. A link named home decides which program version is used, so an upgrade changes one link and never touches your settings.*


`CATALINA_HOME` is the program, the same for everyone. `CATALINA_BASE` holds what is yours: configuration, applications, logs, work files.

```bash
sudo mkdir -p /opt/tomcat/base/{bin,conf,lib,logs,temp,webapps,work} /opt/tomcat/backup
sudo cp -r /opt/tomcat/home/conf/. /opt/tomcat/base/conf/
sudo cp -r /opt/tomcat/home/webapps/. /opt/tomcat/base/webapps/
sudo chown -R tomcat:tomcat /opt/tomcat/base /opt/tomcat/backup
sudo chmod 750 /opt/tomcat/base/conf
sudo ls /opt/tomcat/base/conf /opt/tomcat/base/webapps
```

**Expected:** `server.xml`, `web.xml`, `tomcat-users.xml` and the rest under `conf`; `ROOT docs examples host-manager manager` under `webapps`.

**Why it matters.** An upgrade replaces `home` and never touches `base`. Two installations on one server (module 10) share one `home` and have a `base` each.

## Exercise 3: JVM options in one place

`Exercise 3 of 6` ●●●○○○

Tomcat's start script reads `bin/setenv.sh` in `CATALINA_BASE` if it exists. That is the one place for memory and other JVM options.

```bash
sudo tee /opt/tomcat/base/bin/setenv.sh >/dev/null <<'SETENV'
# JVM options of this Tomcat. One place; read by catalina.sh at every start.
CATALINA_OPTS="-Xms512m -Xmx1024m -XX:+UseG1GC -XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=/opt/tomcat/base/logs"
SETENV
sudo chown tomcat:tomcat /opt/tomcat/base/bin/setenv.sh
sudo chmod 750 /opt/tomcat/base/bin/setenv.sh
```

**Why it matters.** `CATALINA_OPTS` is used only when Tomcat starts. `JAVA_OPTS` is also used by the stop command, where a large heap or a debug port would be wrong.

## Exercise 4: A systemd service

`Exercise 4 of 6` ●●●●○○

```mermaid
%%{init: {"flowchart": {"htmlLabels": false}, "themeVariables": {"fontFamily": "arial"}}}%%
flowchart LR
  SD["systemd<br/>tomcat.service"] -->|"starts as user tomcat"| C["catalina.sh run<br/>stays in the<br/>foreground"]
  C --> J["the Java<br/>process<br/>port 8080"]
  E["bin/setenv.sh<br/>CATALINA_<br/>OPTS"] -.->|"read at every start"| C
  J -->|"its output"| JR[("the journal<br/>journalctl<br/>-u tomcat")]
  class SD,E today
  class C,J,JR there
  classDef today fill:#FEF3C7,stroke:#F59E0B,color:#1B1444
  classDef there fill:#E0E7FF,stroke:#4F46E5,color:#1B1444
  classDef later fill:#F8FAFC,stroke:#CBD5E1,color:#94A3B8,stroke-dasharray:4
  classDef bad fill:#FEE2E2,stroke:#DC2626,color:#1B1444
  classDef good fill:#DCFCE7,stroke:#16A34A,color:#1B1444
```

*In words: systemd starts Tomcat as the user tomcat and watches the real Java process. The JVM options come from one file. What Tomcat prints goes to the journal.*


```bash
sudo tee /etc/systemd/system/tomcat.service >/dev/null <<'UNIT'
[Unit]
Description=Apache Tomcat 11 (Employee Request Portal)
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=tomcat
Group=tomcat
Environment=JAVA_HOME=/usr/lib/jvm/java-21-openjdk
Environment=CATALINA_HOME=/opt/tomcat/home
Environment=CATALINA_BASE=/opt/tomcat/base
ExecStart=/opt/tomcat/home/bin/catalina.sh run
SuccessExitStatus=143
Restart=on-failure
RestartSec=5
NoNewPrivileges=true
UMask=0027

[Install]
WantedBy=multi-user.target
UNIT
sudo systemctl daemon-reload
sudo systemctl enable --now tomcat
sleep 8
systemctl is-active tomcat
```

**Expected:** `active`.

**Why it matters.** `catalina.sh run` keeps Tomcat in the foreground, so systemd watches the real Java process and its output goes to the journal. Exit status 143 is "ended by the stop signal", which is a normal stop for a JVM. `UMask=0027` keeps new log and work files unreadable for other users.

## Exercise 5: Prove what is running

`Exercise 5 of 6` ●●●●●○

```bash
ps -o user=,pid= -C java
ps -ww -o args= -C java | tr ' ' '\n' | grep -E '^-Xm|catalina\.(home|base)'
curl -s -o /dev/null -w '%{http_code}\n' http://localhost:8080/
sudo journalctl -u tomcat --no-pager | grep 'Server startup'
```

**Expected:** user `tomcat`; `-Xms512m`, `-Xmx1024m`, `-Dcatalina.base=/opt/tomcat/base`, `-Dcatalina.home=/opt/tomcat/home`; `200`; a line `Server startup in [...] milliseconds`.

In Firefox, the bookmark **Portal (Tomcat, port 8080)** does not answer yet (the application comes in module 02). Open `http://localhost:8080/` instead: Tomcat's own welcome page.

## Exercise 6: Back up, break, read, restore

`Exercise 6 of 6` ●●●●●●

Back up the configuration while it works:

```bash
sudo tar -czf /opt/tomcat/backup/conf-$(date +%F-%H%M).tgz -C /opt/tomcat/base conf bin/setenv.sh
sudo chown tomcat:tomcat /opt/tomcat/backup/conf-*.tgz
sudo tar -tzf "$(sudo ls -t /opt/tomcat/backup/conf-*.tgz | head -1)" | grep -c .
```

**Expected:** a number above 10 (the files in the archive).

### Break-fix challenge
A colleague "tidied" `server.xml`. Apply their change, then find out what happened without looking at the change again.

> **Predict first.** One wrong character in `server.xml`. Will systemd report the service as `failed`, or as `active`?

```bash
sudo sed -i 's|<Connector port="8080" protocol="HTTP/1.1"|<Connector port="8o80" protocol="HTTP/1.1"|' /opt/tomcat/base/conf/server.xml
sudo systemctl restart tomcat
sleep 8
systemctl is-active tomcat || true
curl -s -o /dev/null -w '%{http_code}\n' http://localhost:8080/ || true
```

**Expected:** the service may still say `active`, but the page answers `000`: nothing listens on 8080. "Active" means the Java process runs, not that it serves.

Find the reason in the journal before you open the fix.

**The case file.** Fill in the last line before you open the fix.

| | What you have |
|---|---|
| **The symptom** | the page answers `000`: nothing listens on port 8080 |
| **What looks fine** | the service says `active` |
| **What changed** | one edit in `server.xml`, by a colleague |
| **Where Tomcat says what went wrong** | the journal: `journalctl -u tomcat` |
| **Your suspect** | ................................................ |

<details><summary>The fix</summary>

```bash
sudo journalctl -u tomcat --no-pager -n 80 | grep -m3 -iE 'NumberFormatException|8o80|SEVERE|WARNING.*Connector' || true
sudo systemctl stop tomcat
sudo tar -xzf "$(sudo ls -t /opt/tomcat/backup/conf-*.tgz | head -1)" -C /opt/tomcat/base
sudo systemctl start tomcat
sleep 8
curl -s -o /dev/null -w '%{http_code}\n' http://localhost:8080/
```

**Expected:** a line naming the bad value `8o80`, then `200` after the restore. Tomcat did not refuse to start: it logged the fault and started without that connector. A restore is: stop, unpack the backup over `base`, start.
</details>

## Ticket LF-101: what changed

|  | The old portal | Your server now |
|---|---|---|
| Who runs Tomcat | root, from someone's home folder | its own user `tomcat`, as a systemd service |
| The program files | writable by the process that serves the internet | owned by root; Tomcat can only read them |
| JVM options | wherever someone put them | one file: `bin/setenv.sh` |
| A broken configuration | nobody had restored one | backed up, broken, read in the journal, restored: by you |

## Before you move on

Answer from memory first. Then open the answers.

1. Tomcat is upgraded next month. Which folder is replaced, and which is not touched?
2. The service says `active` and the page answers `000`. What does `active` prove?
3. Why do the memory options go into `CATALINA_OPTS` and not `JAVA_OPTS`?

<details><summary>Answers</summary>

1. A new program folder is unpacked beside the old one and the link `home` moves to it. `base` is not touched.
2. Only that the Java process runs. Whether a connector started is in the journal.
3. `JAVA_OPTS` is also used by the stop command, where a large heap would be wrong. `CATALINA_OPTS` is used only at start.

</details>

## Check your work

```bash
lab check m01
```

**Expected:** eleven `PASS` lines and `PASS  module 01: every check passed`.

## Clean-up
Nothing to remove: this Tomcat is the base of every later module.

## Troubleshooting
| Symptom | Cause | Fix |
|---|---|---|
| `systemctl status tomcat` shows `status=203/EXEC` | the path in `ExecStart` is wrong, or the link `home` is missing | `ls -l /opt/tomcat/home/bin/catalina.sh` |
| `Permission denied` on `logs/catalina...` in the journal | `base` is not owned by `tomcat` | `sudo chown -R tomcat:tomcat /opt/tomcat/base` |
| the page answers `000` but the service is `active` | no connector started | `sudo journalctl -u tomcat -n 80`, look for `SEVERE` |
| `Address already in use` | another program holds 8080 | `sudo ss -ltnp \| grep 8080` |
| `-Xmx` is not among the arguments | `setenv.sh` is not readable or not in `base/bin` | `sudo ls -l /opt/tomcat/base/bin/setenv.sh` |

---

[All modules](../README.md) · [Module 02 →](../m02/README.md)
