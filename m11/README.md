# Module 11: The portal as an image

> **Ticket LF-111** · from: the operations lead
> "The next server will not be built by hand. Put the portal in an image we can build again."
> **Done when:** the image `localhost/portal:1.0` exists, built from a file anyone can read, and a container from it runs without root (Exercises 4 to 6).

**Time:** 2 hours · **Day 3, session 3**

## Where you are

The portal as it runs now. Today's work happens **beside** it: you open the one box that has been a container since day 1 (amber), and you build an image of the portal that nothing uses yet.

```mermaid
%%{init: {"flowchart": {"htmlLabels": false}, "themeVariables": {"fontFamily": "arial"}}}%%
flowchart LR
  B([Browser])
  PX["Nginx<br/>proxy"]
  T1["Tomcat node1"]
  T2["Tomcat<br/>node 2"]
  LDAP[("directory<br/>(LDAP)<br/>a container<br/>since day 1")]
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
  class PX,T1,T2,DB,MQ,W there
  class B later
  classDef today fill:#FEF3C7,stroke:#F59E0B,color:#1B1444
  classDef there fill:#E0E7FF,stroke:#4F46E5,color:#1B1444
  classDef later fill:#F8FAFC,stroke:#CBD5E1,color:#94A3B8,stroke-dasharray:4
  classDef bad fill:#FEE2E2,stroke:#DC2626,color:#1B1444
  classDef good fill:#DCFCE7,stroke:#16A34A,color:#1B1444
```

*In words: the portal keeps running as you built it by hand. Beside it you learn Podman on the one container you already use, the directory, and build an image of the portal.*


## Your route

```mermaid
%%{init: {"flowchart": {"htmlLabels": false}, "themeVariables": {"fontFamily": "arial"}}}%%
flowchart LR
  E1["1 · Podman<br/>without root"] --> E2["2 · The life of<br/>a container"] --> E3["3 · What is<br/>an image?"] --> E4["4 · The build<br/>context,<br/>what stays out"] --> E5["5 · A first<br/>Containerfile"] --> E6["6 · Who runs it,<br/>really?"] --> E7["7 · Tidy up,<br/>keep the image"]
  class E1,E2,E3,E4,E6,E7 there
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
- Know what "rootless" Podman means on this machine, and prove it.
- Use the lifecycle commands (run, ps, logs, exec, inspect, stop, rm) and the image commands (images, inspect, history).
- Write a `Containerfile` and a `.containerignore`, and build the portal's image.
- Judge a container by its log, not by one answer.

## Starting state
Module 10 is done. You have used one container since day 1 without looking inside: the LDAP server.

```bash
lab check m10 | tail -1
podman ps --format '{{.Names}}  {{.Image}}  {{.Status}}'
```

**Expected:** `PASS  module 10: every check passed`, and `portal-ldap  localhost/portal-ldap:latest  Up ...`.

## Exercise 1: Podman without root

`Exercise 1 of 7` ●○○○○○○

```mermaid
%%{init: {"flowchart": {"htmlLabels": false}, "themeVariables": {"fontFamily": "arial"}}}%%
flowchart LR
  subgraph C["inside a container"]
    R["user 0 (root)<br/>or user 10001"]
  end
  subgraph H["on the host"]
    S["you: student"]
    SUB["one of your<br/>65,536 sub user<br/>numbers<br/>165536 and up<br/>· no name, no<br/>rights"]
  end
  R -->|"user 0 is really"| S
  R -->|"any other user is really"| SUB
  ROOT["root of the host"] -.-x|"never"| R
  class SUB,S today
  class ROOT bad
  classDef today fill:#FEF3C7,stroke:#F59E0B,color:#1B1444
  classDef there fill:#E0E7FF,stroke:#4F46E5,color:#1B1444
  classDef later fill:#F8FAFC,stroke:#CBD5E1,color:#94A3B8,stroke-dasharray:4
  classDef bad fill:#FEE2E2,stroke:#DC2626,color:#1B1444
  classDef good fill:#DCFCE7,stroke:#16A34A,color:#1B1444
```

*In words: no container of yours is root on this machine. What calls itself root inside is you on the host; every other user inside is a numbered user that owns nothing outside.*


```bash
id -un; id -u
podman info --format 'rootless: {{.Host.Security.Rootless}}   images and containers are kept in: {{.Store.GraphRoot}}'
grep student /etc/subuid
ps -o user:12,pid,cmd -C slapd | cut -c1-70
podman port portal-ldap
```

**Expected:** `student` and a number that is not 0; `rootless: true` with a folder inside your home; a line like `student:165536:65536`; the LDAP server's process on the host, owned by a number in that range (on the test run `165635`); and `1389/tcp -> 127.0.0.1:1389`: the directory's port is published on this machine only.

**Why it matters.** There is no Podman service running as root, and no container of yours is root on this machine. Inside a container a process may believe it is user 0; on the host it is you, or one of the 65,536 "sub" user numbers reserved for you in `/etc/subuid`. If someone breaks out of the container, they arrive as a user number that owns nothing and may do nothing here.

## Exercise 2: The life of a container

`Exercise 2 of 7` ●●○○○○○

Always write an image's full name. A short name makes Podman ask which registry you mean.

```bash
podman run --rm docker.io/library/debian:12-slim cat /etc/os-release | head -2
podman run -d --name web -p 127.0.0.1:8090:80 docker.io/library/nginx:1.26-alpine
podman ps --format '{{.Names}}  {{.Status}}  {{.Ports}}'
curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:8090/
podman logs web 2>/dev/null | tail -1 | cut -c1-80
podman exec web nginx -v
podman inspect web --format 'image: {{.ImageName}}   started: {{.State.StartedAt}}'
podman stop web
podman ps -a --filter name=web --format '{{.Names}}  {{.Status}}'
podman rm web
```

**Expected:** Debian's name; a long container id; `web  Up ...  127.0.0.1:8090->80/tcp`; `200`; your request in the log; nginx's version; the inspect line; then `web  Exited (0) ...` and the name once more as it is removed.

| Command | What it answers |
|---|---|
| `run --rm IMAGE cmd` | run once, leave nothing behind |
| `run -d --name N -p 127.0.0.1:HOST:CONTAINER` | run in the background; publish a port on this machine only |
| `ps`, `ps -a` | what runs; what exists |
| `logs`, `exec`, `inspect` | what it said; a command inside it; everything about it |
| `stop`, `rm` | end it; remove it. Its changes are gone with it |

`-p 127.0.0.1:8090:80`, not `-p 8090:80`: without an address the port is open to the whole network.

## Exercise 3: What is an image?

`Exercise 3 of 7` ●●●○○○○

```mermaid
%%{init: {"flowchart": {"htmlLabels": false}, "themeVariables": {"fontFamily": "arial"}}}%%
flowchart TB
  subgraph IMG["an image"]
    direction TB
    SET["settings: which<br/>user · which<br/>command"]
    L3["your layers<br/>(module 11): a<br/>user, the driver,<br/>the WAR"]
    L2["Tomcat 11"]
    L1["Java and the<br/>base system"]
    SET --- L3 --- L2 --- L1
  end
  IMG -->|"podman run"| CT["a container:<br/>the same<br/>layers,<br/>read-only,<br/>plus one thin<br/>writable layer"]
  class L3 today
  class L1,L2,SET,CT there
  classDef today fill:#FEF3C7,stroke:#F59E0B,color:#1B1444
  classDef there fill:#E0E7FF,stroke:#4F46E5,color:#1B1444
  classDef later fill:#F8FAFC,stroke:#CBD5E1,color:#94A3B8,stroke-dasharray:4
  classDef bad fill:#FEE2E2,stroke:#DC2626,color:#1B1444
  classDef good fill:#DCFCE7,stroke:#16A34A,color:#1B1444
```

*In words: an image is a stack of read-only layers plus a few settings. A container is that stack with one thin writable layer on top.*


```bash
podman images --format '{{.Repository}}:{{.Tag}}  {{.Size}}'
I=docker.io/library/tomcat:11.0-jdk21-temurin
podman image inspect $I --format 'user: [{{.Config.User}}]   starts: {{.Config.Cmd}}   in: {{.Config.WorkingDir}}'
podman history $I --format '{{.Size}}  {{.CreatedBy}}' | head -5 | cut -c1-100
podman run --rm $I sh -c 'id -un; grep -m1 "Apache Tomcat Version" RELEASE-NOTES; ls webapps | wc -l'
```

**Expected:** five images, all already on this machine; `user: []` (nothing set, which means root), `starts: [catalina.sh run]`; the layers, newest first; then `root`, `Apache Tomcat Version 11.0.30` and `0`.

**Why it matters.** An image is a stack of read-only layers plus a few settings: which user, which command. This one is the same Tomcat you installed by hand, it starts the way your systemd unit does, its `webapps` is empty (you removed the default applications yourself in module 07), and it runs as root. That last point is yours to change.

## Exercise 4: The build context, and what stays out

`Exercise 4 of 7` ●●●●○○○

> **Predict first.** A Containerfile copies a password file into the image, and a later step deletes it. Is the password gone from the image?

The folder you build from is the "context": everything in it can end up in the image.

```bash
mkdir -p ~/portal-image && cd ~/portal-image
cp /opt/lab/kit/prebuilt/requests-cluster.war requests.war
cp /opt/lab/downloads/ojdbc11.jar .
cp ~/deployer.pass ./deployer.pass
echo "call the DBA before go-live" > notes.txt
cat > .containerignore <<'IGNORE'
# Never part of an image: passwords, notes, result files, the build files themselves
*.pass
*.properties
*.jtl
notes.txt
Containerfile*
.containerignore
IGNORE
printf 'FROM docker.io/library/debian:12-slim\nCOPY . /context\nRUN ls -A /context | tr "\\n" " "\n' | podman build --no-cache -f - . 2>&1 | grep -E 'requests.war|ojdbc' | head -1
rm -f ~/portal-image/deployer.pass
podman image prune -f >/dev/null
```

**Expected:** one line with `ojdbc11.jar requests.war` in it (a throw-away image that only lists what it was sent). The password file and the notes were in the folder and did not go in.

**Why it matters.** A password copied into an image stays in that layer for ever, readable by everyone who can pull the image, even if a later step deletes the file. `.containerignore` is the list of what may never be sent.

## Exercise 5: A first Containerfile

`Exercise 5 of 7` ●●●●●○○

```bash
cd ~/portal-image
cat > Containerfile <<'CF'
# The Employee Request Portal on Tomcat 11. Settings and passwords are NOT in this image: they are given at start.
FROM docker.io/library/tomcat:11.0-jdk21-temurin
LABEL org.opencontainers.image.title="Employee Request Portal" org.opencontainers.image.vendor="Larkfield Logistics"
RUN groupadd --gid 10001 portal \
 && useradd --uid 10001 --gid portal --home-dir /usr/local/tomcat --no-create-home --shell /usr/sbin/nologin portal
COPY ojdbc11.jar /usr/local/tomcat/lib/
COPY requests.war /usr/local/tomcat/webapps/requests.war
USER 10001
EXPOSE 8080
CF
podman build -q -t localhost/portal:0.9 .
podman run -d --name portal-try -p 127.0.0.1:8088:8080 localhost/portal:0.9
sleep 15
curl -s -o /dev/null -w 'first page: %{http_code}\n' http://127.0.0.1:8088/requests/
podman exec portal-try id
```

**Expected:** an image id, a container id, `first page: 200`, and `uid=10001(portal) gid=10001(portal)`: Tomcat is not root inside the container either.

### Break-fix challenge
It answers `200`. Is it healthy? Before you say yes, read what it said while starting.

```bash
podman logs portal-try 2>&1 | grep -c SEVERE || true
podman logs portal-try 2>&1 | grep SEVERE | cut -c1-150
```

**Expected:** not `0`. Two things Tomcat could not do. Work out why from the messages and from Exercise 3, before you open the fix.

**The case file.** Fill in the last line before you open the fix.

| | What you have |
|---|---|
| **The symptom** | none a visitor would see: the first page answers `200` |
| **What the start log says** | `SEVERE` lines: not `0`. Two things Tomcat could not do |
| **What you know from Exercise 3** | in the base image the folders belong to root |
| **What you changed in Exercise 5** | the process now runs as user 10001 |
| **Your suspect** | ................................................ |

<details><summary>The fix</summary>

`Unable to create directory ... conf/Catalina/localhost` and `Unable to create the directory ... webapps/requests`: Tomcat wants to unpack the WAR and to keep per-application settings, and user 10001 may not write there. In the base image those folders belong to root, because the image expected to run as root. It still answered, by serving straight from the packed WAR; the next person to mount a settings file there would have found it ignored.

Give the portal's user exactly the two folders it must write, and nothing more:

```bash
cd ~/portal-image
sed -i 's|^ && useradd \(.*\) portal$| \&\& useradd \1 portal \\\n \&\& mkdir -p /usr/local/tomcat/conf/Catalina/localhost \\\n \&\& chown -R portal:portal /usr/local/tomcat/webapps /usr/local/tomcat/conf/Catalina|' Containerfile
sed -n '/^RUN/,/^COPY/p' Containerfile
podman rm -f portal-try
podman build -q -t localhost/portal:1.0 .
podman run -d --name portal-try -p 127.0.0.1:8088:8080 localhost/portal:1.0
sleep 15
curl -s -o /dev/null -w 'first page: %{http_code}\n' http://127.0.0.1:8088/requests/
podman logs portal-try 2>&1 | grep -c SEVERE || true
podman logs portal-try 2>&1 | grep -o 'Server startup in .*'
```

**Expected:** the `RUN` step with its two new lines; `first page: 200`; `0` SEVERE lines; `Server startup in [...] milliseconds`. Same answer as before, and now it is true.
</details>

## Exercise 6: Who runs it, really?

`Exercise 6 of 7` ●●●●●●○

> **Predict first.** Inside the container the process runs as user `portal`. Under which name does the host list that same process?

```bash
podman top portal-try user huser pid comm | head -3
ps -o user:12,pid,comm -p "$(podman inspect portal-try --format '{{.State.Pid}}')"
podman image inspect localhost/portal:1.0 --format 'user: [{{.Config.User}}]   size: {{.Size}}'
podman history localhost/portal:1.0 --format '{{.Size}}  {{.CreatedBy}}' | head -4 | cut -c1-90
podman run --rm localhost/portal:1.0 sh -c 'ls conf/Catalina/localhost | wc -l; date +%Z'
```

**Expected:** inside the container the user is `portal`; on the host the same process belongs to a number like `175536`: one of your sub user numbers, with no name and no rights on this machine. The image says `user: [10001]`. Your layers are on top: a few kB for the user, 7 MB for the driver, 5 MB for the WAR. The settings folder is empty (`0`): no password is in the image. And the clock inside says `UTC`: a container does not inherit the host's time zone, so its log times are 5:30 behind yours.

## Exercise 7: Tidy up, keep the image

`Exercise 7 of 7` ●●●●●●●

```bash
podman rm -f portal-try
podman rmi localhost/portal:0.9
podman images --format '{{.Repository}}:{{.Tag}}' | grep portal
rm -f ~/portal-image/notes.txt
cd ~
```

**Expected:** `localhost/portal-ldap:latest` and `localhost/portal:1.0`. The faulty 0.9 is gone.

## Ticket LF-111: what changed

|  | Before | Now |
|---|---|---|
| How the next server is built | by hand, from memory and four days of notes | `podman build` from a Containerfile anyone can read |
| Who Tomcat is inside the container |  | user 10001, not root |
| Who that is on the host |  | a numbered sub user of yours, with no rights |
| Passwords in the image |  | none: `.containerignore` keeps them out of the build |
| Healthy means | it answers `200` | it answers `200` **and** the start log has no `SEVERE` line |

## Before you move on

Answer from memory first. Then open the answers.

1. A container answers `200`. What else do you read before you call it healthy?
2. Why is deleting a secret in a later build step not enough?
3. Why `-p 127.0.0.1:8090:80` and not `-p 8090:80`?

<details><summary>Answers</summary>

1. What it said while starting: the count of `SEVERE` lines must be 0.
2. It stays in the earlier layer for ever, readable by everyone who can pull the image. Keep it out of the build context with `.containerignore`.
3. Without an address the port is open to the whole network.

</details>

## Check your work

```bash
lab check m11
```

**Expected:** `PASS  module 11: every check passed`. (This check starts the image once to look at its log; it takes about 20 seconds.)

## Clean-up
Done in Exercise 7. Keep `~/portal-image`: it is how the image is built again.

## Troubleshooting
| Symptom | Cause | Fix |
|---|---|---|
| Podman asks "Please select an image" | a short image name | write the full name, `docker.io/library/...` or `localhost/...` |
| `Error: ... name "portal-try" is already in use` | a container of that name exists, perhaps stopped | `podman rm -f portal-try` |
| `bind: address already in use` on 8088 or 8090 | an earlier container still runs | `podman ps`; `podman rm -f NAME` |
| the build tries to download and fails | the `FROM` line names an image that is not on this machine | `podman images`; use the exact name |
| `COPY requests.war: no such file` | you are not in `~/portal-image`, or `.containerignore` lists the file | `pwd`; `cat .containerignore` |

---

[← Module 10](../m10/README.md) · [All modules](../README.md) · [Module 12 →](../m12/README.md)
