# Module 13: Containers that find each other, and data that stays

> **Ticket LF-113** · from: the operations lead
> "Containers that cannot find each other, or lose their data, are no use. Prove both."
> **Done when:** containers reach each other by name on a network of yours, and the directory's data survives the replacement of its container (Exercises 1 and 4).

**Time:** 1.5 hours · **Day 4, session 1**

## Where you are

The whole portal as it will stand at the end of the week. **Amber** is what you work on in this module, blue is there already, grey comes later.

```mermaid
%%{init: {"flowchart": {"htmlLabels": false}, "themeVariables": {"fontFamily": "arial"}}}%%
flowchart LR
  B([Browser])
  PX["Nginx<br/>proxy"]
  T1["Tomcat node1"]
  T2["Tomcat<br/>node 2"]
  LDAP[("portal-ldap<br/>onto your<br/>network,<br/>data into<br/>a volume")]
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

*In words: the portal still runs as built by hand. Today you make the two things containers need before the portal can move: a network where they find each other, and a place where data outlives a container. The directory moves first.*


## Your route

```mermaid
%%{init: {"flowchart": {"htmlLabels": false}, "themeVariables": {"fontFamily": "arial"}}}%%
flowchart LR
  E1["1 · A network<br/>gives names"] --> E2["2 · Ports, from<br/>three places"] --> E3["3 · A pod: one<br/>address"] --> E4["4 · The<br/>directory's<br/>data, out"] --> E5["5 · A host folder<br/>in a container"] --> E6["6 · Nothing<br/>written,<br/>except where<br/>you say"]
  class E1,E2,E3,E4,E6 there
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
- Create a Podman network and see what it adds: names.
- Know which ports a container has, who can reach them, and what a container can reach on the host.
- Keep data in a volume, outside the container's life.
- Mount a folder of the host into a container, and solve the two refusals that follow: the SELinux label and the owner.

## Starting state
Day 3 is done.

```bash
lab check m12 | tail -1
```

**Expected:** `PASS  module 12: every check passed`.

## Exercise 1: A network gives names

`Exercise 1 of 6` ●○○○○○

> **Predict first.** Two containers will ask for `web1` by name: one on your network, one not. What does each get?

```bash
N=docker.io/library/nginx:1.26-alpine
podman network create portal-net
podman network inspect portal-net --format 'subnet: {{(index .Subnets 0).Subnet}}   names (DNS): {{.DNSEnabled}}'
podman run -d --name web1 --network portal-net $N
podman run --rm --network portal-net $N wget -qO- -T 3 http://web1/ | grep -o 'Welcome to nginx' | head -1
podman run --rm $N wget -qO- -T 3 http://web1/ 2>&1 | tail -1
```

**Expected:** the network's name; a subnet and `names (DNS): true`; a container id; `Welcome to nginx`; then `wget: bad address 'web1'`.

**Why it matters.** The second request came from a container that is *not* on `portal-net`: for it the name `web1` does not exist. A network of your own is both things at once: the place where containers find each other by name, and the fence around them.

## Exercise 2: Ports, from three places

`Exercise 2 of 6` ●●○○○○

```mermaid
%%{init: {"flowchart": {"htmlLabels": false}, "themeVariables": {"fontFamily": "arial"}}}%%
flowchart LR
  OUT(["the host, or the<br/>network outside"]) -.-x|"nothing published"| W1
  subgraph NET["portal-net"]
    C["any container<br/>on the network"] -->|"by name: web1:80"| W1["web1"]
  end
  subgraph HOST["services on the host"]
    direction LR
    DB[("database<br/>listens on<br/>0.0.0.0:1521")]
    MQ[["broker<br/>listens on<br/>127.0.0.<br/>1:61616"]]
  end
  C -->|"host.containers.internal:<br/>open"| DB
  C -.-x|"closed"| MQ
  class MQ bad
  class DB,W1 good
  classDef today fill:#FEF3C7,stroke:#F59E0B,color:#1B1444
  classDef there fill:#E0E7FF,stroke:#4F46E5,color:#1B1444
  classDef later fill:#F8FAFC,stroke:#CBD5E1,color:#94A3B8,stroke-dasharray:4
  classDef bad fill:#FEE2E2,stroke:#DC2626,color:#1B1444
  classDef good fill:#DCFCE7,stroke:#16A34A,color:#1B1444
```

*In words: a container on your network reaches its neighbours by name, and a host service only if that service listens on every address. A service that listens on the host's 127.0.0.1 is out of reach, because a container's 127.0.0.1 is the container itself.*


`web1` was started without `-p`. Who can reach it?

```bash
podman port web1 | wc -l
D=docker.io/library/debian:12-slim
reach() { podman run --rm --network portal-net $D bash -c "timeout 3 bash -c '</dev/tcp/$1/$2' 2>/dev/null && echo open || echo closed"; }
echo "from the network, web1:80        $(reach web1 80)"
echo "from a container, the host's database (1521)  $(reach host.containers.internal 1521)"
echo "from a container, the host's broker (61616)   $(reach host.containers.internal 61616)"
sudo ss -ltn | grep -E ':(1521|61616) ' | awk '{print $4}'
```

**Expected:** `0` published ports; `open`; `open`; `closed`; then the reason: the database listens on `0.0.0.0:1521` (every address), the broker on `127.0.0.1:61616` (this machine's own loopback only).

| From | To | Works? |
|---|---|---|
| the host, or the network outside | `web1` | no: nothing is published |
| a container on `portal-net` | `web1:80` | yes, by name |
| a container | a host service on every address | yes, as `host.containers.internal` |
| a container | a host service on 127.0.0.1 | no: a container's own 127.0.0.1 is the container |

Remember the last row. It is the first thing that goes wrong when an application moves into a container (module 14).

## Exercise 3: A pod: several containers, one address

`Exercise 3 of 6` ●●●○○○

```bash
podman pod create --name demo-pod -p 127.0.0.1:8091:80
podman run -d --pod demo-pod --name pod-web $N
podman run --rm --pod demo-pod $N wget -qO- -T 3 http://127.0.0.1/ | grep -o 'Welcome to nginx' | head -1
curl -s -o /dev/null -w 'from the host: %{http_code}\n' http://127.0.0.1:8091/
podman pod ps --format '{{.Name}}  {{.Status}}  containers: {{.NumberOfContainers}}'
podman pod rm -f demo-pod
```

**Expected:** `Welcome to nginx` reached over `127.0.0.1` from a *second* container; `from the host: 200`; the pod with 2 containers (yours and a small "infra" one that holds the address).

In a pod, containers share one network address, so they talk over `localhost` and ports are published on the pod. Use a pod for parts that are one unit (an application and its log shipper). The portal's nodes are not one unit: each must be able to stop alone. They get a network.

## Exercise 4: The directory's data, out of the container

`Exercise 4 of 6` ●●●●○○

> **Predict first.** You will throw the directory's container away and start a new one. Dana was added in module 05. With a volume: is she still there? And without one?

```mermaid
%%{init: {"flowchart": {"htmlLabels": false}, "themeVariables": {"fontFamily": "arial"}}}%%
flowchart TB
  subgraph B["since day 1"]
    direction LR
    C1["container<br/>portal-ldap<br/>the data<br/>lives INSIDE"] -->|"replace the container"| G1["the data is gone"]
  end
  subgraph A["after this exercise"]
    direction LR
    C2["container<br/>portal-ldap"] --- V[("volume<br/>ldap-state")]
    C2 -->|"replace the container"| C3["a new container"] --- V
  end
  B ~~~ A
  class G1 bad
  class V today
  classDef today fill:#FEF3C7,stroke:#F59E0B,color:#1B1444
  classDef there fill:#E0E7FF,stroke:#4F46E5,color:#1B1444
  classDef later fill:#F8FAFC,stroke:#CBD5E1,color:#94A3B8,stroke-dasharray:4
  classDef bad fill:#FEE2E2,stroke:#DC2626,color:#1B1444
  classDef good fill:#DCFCE7,stroke:#16A34A,color:#1B1444
```

*In words: a container is replaceable by design. Data kept inside it goes with it. Data in a volume stays, and the next container mounts the same volume.*


Since day 1 the directory has kept its data *inside* its container. `lab ldap reset` in module 05 showed what that means: a new container, the original four people, Dana gone. Move the data into a volume, and the container onto your network.

```bash
ldapwhoami -x -H ldap://127.0.0.1:1389 -D uid=dana,ou=people,dc=lab,dc=example -y ~/dana.pass
podman volume create ldap-state
podman stop -t 5 portal-ldap
podman cp portal-ldap:/opt/portal-ldap/state - | podman run --rm -i -v ldap-state:/opt/portal-ldap/state localhost/portal-ldap tar -x -C /opt/portal-ldap
podman run --rm -v ldap-state:/opt/portal-ldap/state localhost/portal-ldap ls -ld state state/db state/slapd.conf | awk '{print $1, $3, $NF}'
podman rm portal-ldap
podman run -d --name portal-ldap --restart=always --network portal-net -p 127.0.0.1:1389:1389 -v ldap-state:/opt/portal-ldap/state localhost/portal-ldap
lab ldap start
ldapwhoami -x -H ldap://127.0.0.1:1389 -D uid=dana,ou=people,dc=lab,dc=example -y ~/dana.pass
```

**Expected:** `dn:uid=dana,...` before; the volume's name; the copied folder and files, all owned by `openldap`; a new container id; `PASS  the LDAP server is ready on port 1389`; and `dn:uid=dana,...` again: a different container, the same data.

Now the proof that matters: throw the container away.

```bash
podman rm -f portal-ldap
lab ldap start
ldapwhoami -x -H ldap://127.0.0.1:1389 -D uid=dana,ou=people,dc=lab,dc=example -y ~/dana.pass
podman inspect portal-ldap --format 'network: {{range $k,$v := .NetworkSettings.Networks}}{{$k}}{{end}}   volume: {{range .Mounts}}{{.Name}} -> {{.Destination}}{{end}}'
echo "by name from the network: $(reach portal-ldap 1389)"
podman volume inspect ldap-state --format '{{.Mountpoint}}'
```

**Expected:** Dana signs in again. `network: portal-net   volume: ldap-state -> /opt/portal-ldap/state`. `by name from the network: open`. And the volume's place on the host, inside your home.

The copy was received by a container of the directory's *own* image. An empty volume takes its owner from the first container that mounts it; had a container of another image touched it first, the folder would belong to root and the directory, which does not run as root, could not start.

**Why it matters.** A container is replaceable by design: a new image version means a new container. Anything that must outlive it belongs in a volume. (`lab ldap start` now makes the container on your network with your volume; `lab ldap reset` empties the volume too, on purpose.)

## Exercise 5: A folder of the host inside a container

`Exercise 5 of 6` ●●●●●○

A volume belongs to Podman. Sometimes the container must see a file of *yours*: a settings file, for instance. That is a bind mount, and it is refused twice before it works.

### Break-fix challenge
```bash
mkdir -p ~/mount-demo && echo "settings for the portal" > ~/mount-demo/settings.txt && chmod 600 ~/mount-demo/settings.txt
podman run --rm -v ~/mount-demo:/data localhost/portal:1.0 cat /data/settings.txt || true
```

**Expected:** `cat: /data/settings.txt: Permission denied`. The file is yours, the folder is yours, the container is yours. Find out who refuses, before you open the fix. Two hints: `ls -Z ~/mount-demo`, and Exercise 6 of module 11.

**The case file.** Fill in the last line before you open the fix.

| | What you have |
|---|---|
| **The symptom** | `cat: /data/settings.txt: Permission denied` |
| **What looks fine** | the file is yours, the folder is yours, the container is yours |
| **Hint 1** | `ls -Z ~/mount-demo` |
| **Hint 2** | Exercise 6 of module 11: who is the container's user on the host? |
| **Careful** | there may be more than one refusal |
| **Your suspect** | ................................................ |

<details><summary>The fix (there are two refusals)</summary>


```mermaid
%%{init: {"flowchart": {"htmlLabels": false}, "themeVariables": {"fontFamily": "arial"}}}%%
flowchart LR
  P["the container's<br/>process<br/>wants to<br/>read your file"] --> G1{"SELinux:<br/>is the file<br/>labelled for<br/>containers?"}
  G1 -->|"no: user_home_t"| D1["Permission<br/>denied"]
  G1 -->|"yes: after :Z"| G2{"the owner: may<br/>user 10001<br/>read a file with<br/>mode 600?"}
  G2 -->|"no: it is student's"| D2["Permission<br/>denied"]
  G2 -->|"yes: after podman unshare<br/>chown"| OK["settings for<br/>the portal"]
  class D1,D2 bad
  class OK good
  classDef today fill:#FEF3C7,stroke:#F59E0B,color:#1B1444
  classDef there fill:#E0E7FF,stroke:#4F46E5,color:#1B1444
  classDef later fill:#F8FAFC,stroke:#CBD5E1,color:#94A3B8,stroke-dasharray:4
  classDef bad fill:#FEE2E2,stroke:#DC2626,color:#1B1444
  classDef good fill:#DCFCE7,stroke:#16A34A,color:#1B1444
```

*In words: two gates, and the same two words at each. First SELinux asks for the right label, then the file's owner and mode decide. Fix one and the other still refuses.*


**First refusal: SELinux.** A container may only touch files labelled for containers. Yours is labelled as a file in a home folder.

```bash
ls -Z ~/mount-demo/settings.txt | cut -d' ' -f1
podman run --rm -v ~/mount-demo:/data:Z localhost/portal:1.0 cat /data/settings.txt || true
ls -Z ~/mount-demo/settings.txt | cut -d' ' -f1
```

**Expected:** a label with `user_home_t`; still `Permission denied`; and now a label with `container_file_t`: `:Z` relabelled the folder for this container. One refusal is gone. (`:Z` is for a folder used by one container, `:z` for one shared by several. Never use either on a system folder such as `/etc` or your whole home: the relabel stays.)

**Second refusal: the owner.** The file has mode 600 and belongs to `student`. The image runs as user 10001, which on the host is one of your sub user numbers, not you.

```bash
podman unshare chown -R 10001:10001 ~/mount-demo
podman run --rm -v ~/mount-demo:/data:Z localhost/portal:1.0 cat /data/settings.txt
ls -ln ~/mount-demo/settings.txt | awk '{print "owner on the host: " $3}'
cat ~/mount-demo/settings.txt 2>&1 | cut -c1-60 || true
```

**Expected:** `settings for the portal`; an owner number like `175536`; and for you, on the host: `Permission denied`. `podman unshare` runs a command with the user numbers as a container sees them, so `chown 10001` there gives the file to the container's user. The file is now readable by the portal's user and by nobody else on this machine, you included: exactly what a file with passwords should be.
</details>

## Exercise 6: Nothing written, except where you say

`Exercise 6 of 6` ●●●●●●

```bash
podman run --rm --read-only --tmpfs /tmp docker.io/library/debian:12-slim sh -c 'touch /tmp/x && echo "tmp: writable"; touch /x 2>&1 || true'
```

**Expected:** `tmp: writable`, then `touch: cannot touch '/x': Read-only file system`. A `tmpfs` is a piece of memory mounted as a folder: writable, fast, and gone when the container stops. Module 15 runs the portal this way.

| Kind | Lives | Use it for |
|---|---|---|
| the container's own layer | until `podman rm` | nothing you want to keep |
| volume | until `podman volume rm` | data: the directory, logs |
| bind mount | on the host, yours | settings you manage from outside |
| tmpfs | until the container stops | work and temp files |

## Ticket LF-113: what changed

|  | Before | Now |
|---|---|---|
| Containers find each other | by published ports on the host | by name, on a network of yours that is also their fence |
| The directory's data | inside the container: a new container meant the original four people | in the volume `ldap-state`: you replaced the container and Dana signed in |
| A file of yours in a container |  | labelled with `:Z` and given to the container's user |
| What a container may write |  | nothing, except the places you name |

## Before you move on

Answer from memory first. Then open the answers.

1. A container cannot reach a service on the host that works fine from the host itself. What is the first thing you check?
2. When do containers get a pod, and when a network?
3. `Permission denied` on a file of yours, mounted into your container. Name the two refusals.

<details><summary>Answers</summary>

1. Which address the service listens on. `127.0.0.1` on the host is out of reach for a container; its own 127.0.0.1 is the container.
2. A pod for parts that are one unit and share one address. A network for parts that must be able to stop alone, like the portal's nodes.
3. SELinux (the file is not labelled for containers: `:Z`) and the owner (the container's user is a sub user number, not you).

</details>

## Check your work

```bash
podman rm -f web1
podman unshare rm -rf ~/mount-demo
lab check m13
```

**Expected:** `PASS  module 13: every check passed`.

## Clean-up
Done above: `web1` and the demo folder are gone (the folder needs `podman unshare rm`, because its files no longer belong to you). `portal-net`, the volume and the directory stay.

## Troubleshooting
| Symptom | Cause | Fix |
|---|---|---|
| `network portal-net already exists` | it was created before | nothing; go on |
| `bad address` for a name that should exist | the asking container is not on `portal-net` | add `--network portal-net` |
| the directory's container ends at once after the move (`Exited (1)`) | the volume was first used by another image and belongs to root | `podman rm -f portal-ldap; podman volume rm ldap-state`, then Exercise 4 again; if the old container is gone: `lab ldap reset` and add Dana again (module 05, Exercise 4) |
| `rm: cannot remove '~/mount-demo/...': Permission denied` | the files belong to the container's user | `podman unshare rm -rf ~/mount-demo` |
| Dana cannot sign in after the move | the volume was empty when the new container started (the copy step was skipped) | `lab ldap reset`; module 05, Exercise 4 |

---

[← Module 12](../m12/README.md) · [All modules](../README.md) · [Module 14 →](../m14/README.md)
