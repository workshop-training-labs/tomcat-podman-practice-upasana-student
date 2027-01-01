# Module 14: The portal as a stack of containers

> **Ticket LF-114** · from: the security officer
> "Only the proxy may be reachable, and no password in a file anyone can read."
> **Done when:** two portal containers and a proxy run on your network, only the proxy publishes a port, and no password is in any file of the stack (Exercises 3 to 6).

**Time:** 2 hours · **Day 4, session 2**

## Where you are

The whole portal, as it will run at the end of this module. What you build today is **amber**; what exists already is blue.

```mermaid
%%{init: {"flowchart": {"htmlLabels": false}, "themeVariables": {"fontFamily": "arial"}}}%%
flowchart LR
  B([Browser]) -->|"https · port 8443"| P
  subgraph NET["portal-net · your network of<br/>module 13"]
    direction LR
    P["portal-proxy<br/>the only door"]
    subgraph NODES["two nodes · one image ·<br/>sessions copied"]
      direction TB
      N1["portal1"]
      N2["portal2"]
    end
    L[("portal-ldap<br/>directory")]
    P --> NODES
    NODES -->|"by name"| L
  end
  subgraph HOST["on the host · not yours to<br/>move"]
    direction TB
    DB[("Oracle<br/>database<br/>port 1521")]
    MQ[["ActiveMQ<br/>broker<br/>port 61616"]]
  end
  NODES -->|"host.containers.internal"| HOST
  classDef today fill:#FEF3C7,stroke:#F59E0B,color:#1B1444
  classDef there fill:#E0E7FF,stroke:#4F46E5,color:#1B1444
  class P,N1,N2 today
  class L,DB,MQ there
```

*In words: the browser reaches only the proxy. The proxy passes requests to two nodes made from one image. The nodes find the directory by name on your network, and reach the database and the broker on the host.*

## Your route

```mermaid
%%{init: {"flowchart": {"htmlLabels": false}, "themeVariables": {"fontFamily": "arial"}}}%%
flowchart LR
  E1["1 · Open<br/>the way<br/>to the broker"] --> E2["2 · Passwords<br/>become secrets"] --> E3["3 · One settings<br/>file"] --> E4["4 · Two nodes<br/>and a proxy"] --> E5["5 · Sign in<br/>(something<br/>breaks)"] --> E6["6 · Prove<br/>the ticket"]
  classDef step fill:#E0E7FF,stroke:#4F46E5,color:#1B1444
  classDef fault fill:#FEE2E2,stroke:#DC2626,color:#1B1444
  class E1,E2,E3,E4,E6 step
  class E5 fault
```

A tip for the whole module: where you see **Predict first**, say your answer aloud or write it down *before* you run the command. Being wrong first is how this sticks.

## Objectives
- Run the portal's image twice, as two nodes of a cluster, and a proxy in front, all on one network.
- Give each node its settings from outside the image: mounted read-only, the same file for both.
- Keep every password out of files: Podman secrets.
- Find and fix the classic fault of a move into containers: an address that still says "this machine".

## Starting state
Module 13 is done. The hand-built portal (two Tomcat services and Nginx on port 443) keeps running beside the new one until module 16. The DBA has allowed twenty connections for today's move, ten for each of the two.

```bash
lab check m13 | tail -1
mkdir -p ~/portal-stack/conf ~/portal-stack/proxy
```

**Expected:** `PASS  module 13: every check passed`.

## Exercise 1: What the containers will need to reach

`Exercise 1 of 6` ●○○○○○

Module 13, the last row of the table: a container cannot reach a host service that listens on 127.0.0.1. The broker does. Let it listen on every address, and see that the firewall still keeps the outside out.

> **Predict first.** After this change the broker listens on every address of the machine. Can a computer *outside* this VM now reach port 61616? Yes or no, and what decides it?

```bash
sudo sed -i 's|uri="tcp://127.0.0.1:61616|uri="tcp://0.0.0.0:61616|' /opt/activemq/base/conf/activemq.xml
sudo systemctl restart activemq
sleep 12
D=docker.io/library/debian:12-slim
reach() { podman run --rm --network portal-net $D bash -c "timeout 3 bash -c '</dev/tcp/$1/$2' 2>/dev/null && echo open || echo closed"; }
echo "database  $(reach host.containers.internal 1521)"
echo "broker    $(reach host.containers.internal 61616)"
echo "directory $(reach portal-ldap 1389)"
echo "open to the outside: services [$(sudo firewall-cmd --list-services)] ports [$(sudo firewall-cmd --list-ports)]"
```

**Expected:** `open` three times, and the firewall's list: `dhcpv6-client ssh` and no ports. The broker now listens on every address of this machine, and the firewall lets nobody from outside reach 61616 (nor 1521). Its accounts and passwords are unchanged.

## Exercise 2: Passwords become secrets

`Exercise 2 of 6` ●●○○○○

```mermaid
%%{init: {"flowchart": {"htmlLabels": false}, "themeVariables": {"fontFamily": "arial"}}}%%
flowchart LR
  A["lab passwords<br/>(the value)"] -->|"a pipe: never on a command<br/>line"| B["podman<br/>secret create"]
  B --> C[("Podman's store<br/>name · time ·<br/>no value shown")]
  C -->|"at start of a container"| D["the node's<br/>environment<br/>or a file in<br/>/run/secrets"]
  classDef k fill:#FEF3C7,stroke:#F59E0B,color:#1B1444
  class C k
```

*In words: a password goes through a pipe into Podman's secret store and is handed to a container only when it starts. It is never on a command line, in a file of yours or in the image.*

> **Predict first.** Once a secret is made, which Podman command shows you its value again?

```bash
for pair in "portal_lab db-password" "portal-reader ldap-reader-password" "publisher mq-password"; do
  set -- $pair
  lab passwords | awk -v a="$1" '$1==a{print $2}' | tr -d '\n' | podman secret create "$2" - >/dev/null && echo "secret $2 made"
done
sudo cat /etc/nginx/tls/portal.key | podman secret create portal-tls-key - >/dev/null && echo "secret portal-tls-key made"
sudo cat /etc/nginx/tls/portal.crt > ~/portal-stack/proxy/portal.crt
podman secret ls --format '{{.Name}}  {{.Driver}}' | sort
podman secret inspect db-password --format 'name: {{.Spec.Name}}   made: {{.CreatedAt}}'
```

**Expected:** four secrets, and an inspect that shows a name and a time and no value: Podman does not show a secret again. The certificate is public and is an ordinary file; its key is a secret.

## Exercise 3: One settings file for both nodes

`Exercise 3 of 6` ●●●○○○

```mermaid
%%{init: {"flowchart": {"htmlLabels": false}, "themeVariables": {"fontFamily": "arial"}}}%%
flowchart LR
  subgraph BEFORE["hand-built · day 3"]
    X1["base/conf/<br/>requests.xml<br/>password<br/>in the file"]
    X2["base2/conf/<br/>requests.xml<br/>the same<br/>password,<br/>again"]
  end
  subgraph AFTER["containers · today"]
    Y["one<br/>requests.xml<br/>${DB_<br/>PASSWORD} ·<br/>a name, not<br/>a value"]
    Y -->|"mounted read-only"| N1["portal1"]
    Y -->|"mounted read-only"| N2["portal2"]
    S[("secret<br/>db-password")] -.->|"filled in at start"| N1
    S -.-> N2
  end
  BEFORE ==> AFTER
  classDef bad fill:#FEE2E2,stroke:#DC2626,color:#1B1444
  classDef good fill:#DCFCE7,stroke:#16A34A,color:#1B1444
  class X1,X2 bad
  class Y,S good
```

*In words: before, each node had its own settings file with the password in it. Now there is one file without any password, mounted read-only into both nodes, and the password is filled in from a secret at start.*

Take the settings the hand-built portal uses, and replace each password by a name. Tomcat fills the names in at start, from its environment.

```bash
edit=(sed -E
  -e 's|connectionPassword="[^"]*"|connectionPassword="${LDAP_READER_PASSWORD}"|'
  -e 's|(username="portal_lab" password=)"[^"]*"|\1"${DB_PASSWORD}"|'
  -e 's|(name="mq.password" value=)"[^"]*"|\1"${MQ_PASSWORD}"|')
sudo cat /opt/tomcat/base/conf/Catalina/localhost/requests.xml | "${edit[@]}" > ~/portal-stack/conf/requests.xml
grep -oE '(assword|name="mq.password" value)="[^"]*"' ~/portal-stack/conf/requests.xml
cat > ~/portal-stack/conf/server.xml <<'XML'
<!-- The portal in a container. One file for every node: a node's own name comes from its environment. -->
<Server port="-1">
  <Listener className="org.apache.catalina.startup.VersionLoggerListener"/>
  <Listener className="org.apache.catalina.core.JreMemoryLeakPreventionListener"/>
  <Listener className="org.apache.catalina.core.ThreadLocalLeakPreventionListener"/>
  <Service name="Catalina">
    <Connector port="8080" protocol="HTTP/1.1" connectionTimeout="20000" maxThreads="100"/>
    <Engine name="Catalina" defaultHost="localhost" jvmRoute="${JVM_ROUTE}">
      <Cluster className="org.apache.catalina.ha.tcp.SimpleTcpCluster" channelSendOptions="6">
        <Manager className="org.apache.catalina.ha.session.DeltaManager" expireSessionsOnShutdown="false" notifyListenersOnReplication="true"/>
        <Channel className="org.apache.catalina.tribes.group.GroupChannel">
          <Membership className="org.apache.catalina.tribes.membership.StaticMembershipService">
            <Member className="org.apache.catalina.tribes.membership.StaticMember" host="portal1" port="4000" uniqueId="{0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,1}"/>
            <Member className="org.apache.catalina.tribes.membership.StaticMember" host="portal2" port="4000" uniqueId="{0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,2}"/>
          </Membership>
          <Receiver className="org.apache.catalina.tribes.transport.nio.NioReceiver" address="${HOSTNAME}" port="4000" autoBind="0" selectorTimeout="5000" maxThreads="6"/>
          <Sender className="org.apache.catalina.tribes.transport.ReplicationTransmitter">
            <Transport className="org.apache.catalina.tribes.transport.nio.PooledParallelSender"/>
          </Sender>
          <Interceptor className="org.apache.catalina.tribes.group.interceptors.TcpFailureDetector"/>
          <Interceptor className="org.apache.catalina.tribes.group.interceptors.MessageDispatchInterceptor"/>
        </Channel>
        <Valve className="org.apache.catalina.ha.tcp.ReplicationValve" filter=""/>
        <Valve className="org.apache.catalina.ha.session.JvmRouteBinderValve"/>
        <ClusterListener className="org.apache.catalina.ha.session.ClusterSessionListener"/>
      </Cluster>
      <Host name="localhost" appBase="webapps" unpackWARs="true" autoDeploy="false">
        <Valve className="org.apache.catalina.valves.RemoteIpValve" remoteIpHeader="X-Forwarded-For" protocolHeader="X-Forwarded-Proto"/>
        <Valve className="org.apache.catalina.valves.AccessLogValve" directory="logs" prefix="access" suffix=".log" pattern="%h %u %t &quot;%r&quot; %s %b %D"/>
      </Host>
    </Engine>
  </Service>
</Server>
XML
cat > ~/portal-stack/portal.env <<'ENV'
# Settings of a portal node that are NOT secret. Passwords are Podman secrets, never in this file.
CATALINA_OPTS=-Xms256m -Xmx512m -XX:+UseG1GC -Dorg.apache.tomcat.util.digester.PROPERTY_SOURCE=org.apache.tomcat.util.digester.EnvironmentPropertySource
TZ=Asia/Kolkata
ENV
chmod 644 ~/portal-stack/conf/*.xml ~/portal-stack/portal.env
```

**Expected:** three lines, each with a `${...}` name where a password was.

What differs from the `server.xml` you edited by hand: no shutdown port (`port="-1"`: a container is stopped from outside), no Manager and no accounts file (a container is not deployed into, it is replaced), members by *name* (`portal1`, `portal2`: the network's names), and two values that come from each node's environment: `${JVM_ROUTE}` and `${HOSTNAME}`. `PROPERTY_SOURCE` in the environment file is what lets Tomcat read `${...}` from the environment.

## Exercise 4: Two nodes and a proxy

`Exercise 4 of 6` ●●●●○○

```mermaid
%%{init: {"flowchart": {"htmlLabels": false}, "themeVariables": {"fontFamily": "arial"}}}%%
sequenceDiagram
  participant You
  participant portal1
  participant portal2
  participant proxy as portal-proxy
  You->>portal1: start (address .101)
  Note over portal1: about 20 seconds: Server startup
  You->>portal2: start (address .102)
  portal2-->>portal1: I am here
  Note over portal1,portal2: memberAdded: the cluster is two
  You->>proxy: start, publish 8443
  proxy-->>portal1: looks up the name portal1, once
  proxy-->>portal2: looks up the name portal2, once
```

*In words: the nodes start first and find each other; the proxy starts last, because it looks the nodes' names up once, when it starts.*

> **Predict first.** Four containers will be on `portal-net`. How many of them will show a port on the host, and which?

```bash
NET=$(podman network inspect portal-net --format '{{(index .Subnets 0).Subnet}}' | cut -d. -f1-3)
node() { local run=(podman run -d --name $1 --hostname $1 --network portal-net --ip $NET.$2 --restart=always
  --env-file ~/portal-stack/portal.env -e JVM_ROUTE=$1
  --secret db-password,type=env,target=DB_PASSWORD
  --secret ldap-reader-password,type=env,target=LDAP_READER_PASSWORD
  --secret mq-password,type=env,target=MQ_PASSWORD
  -v ~/portal-stack/conf/server.xml:/usr/local/tomcat/conf/server.xml:ro,z
  -v ~/portal-stack/conf/requests.xml:/usr/local/tomcat/conf/Catalina/localhost/requests.xml:ro,z
  -v $1-logs:/usr/local/tomcat/logs
  localhost/portal:1.0)
  "${run[@]}"; }
node portal1 101; sleep 20
node portal2 102; sleep 20
for c in portal1 portal2; do echo "$c has the address $(podman inspect $c --format '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}')"; done
podman logs portal1 2>&1 | grep -c 'SEVERE' || true
podman logs portal1 2>&1 | grep -oE 'memberAdded|Server startup in \[[0-9]+\] milliseconds' | sort | uniq -c
```

**Expected:** two container ids; the addresses ending in `.101` and `.102`; `0` SEVERE lines; a `memberAdded` and a `Server startup`. One node at a time: the lesson of module 12.

**Why a fixed address (`--ip`).** Without it a container gets the next free address at every start. On the test machine a `podman restart` of the nodes gave them new addresses, and the proxy answered `502` with `no live upstreams` in its log: Nginx looks a name up once, when it starts, and kept sending to addresses nobody held any more. A node that keeps its address can be restarted, or replaced by a new image, without touching the proxy. The names still work; they now always mean the same address.

> **In real life.** "It worked until someone restarted it" is very often this: a program looked a name up once and kept the answer. When a proxy says `no live upstreams` and the nodes are up, compare the addresses before anything else.

The proxy's settings are the ones of module 10, with the network's names in place of ports, and the key read from a secret:

```bash
cat > ~/portal-stack/proxy/portal.conf <<'NGINX'
# The portal's proxy, as a container. Which node first? The one named at the end of the session cookie.
map $cookie_JSESSIONID $portal_pool {
    ~\.portal1$  portal1_first;
    ~\.portal2$  portal2_first;
    default      portal_nodes;
}
upstream portal_nodes  { server portal1:8080; server portal2:8080; }
upstream portal1_first { server portal1:8080; server portal2:8080 backup; }
upstream portal2_first { server portal2:8080; server portal1:8080 backup; }
server {
    listen 443 ssl;
    server_name localhost;
    ssl_certificate     /etc/nginx/tls/portal.crt;
    ssl_certificate_key /run/secrets/portal-tls-key;
    ssl_protocols       TLSv1.2 TLSv1.3;
    add_header Strict-Transport-Security "max-age=31536000" always;
    add_header X-Content-Type-Options    "nosniff" always;
    add_header X-Frame-Options           "DENY" always;
    location / {
        proxy_pass http://$portal_pool;
        proxy_set_header Host              $http_host;
        proxy_set_header X-Forwarded-For   $remote_addr;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_read_timeout 30s;
    }
}
NGINX
run=(podman run -d --name portal-proxy --network portal-net --restart=always -p 127.0.0.1:8443:443
  --secret portal-tls-key
  -v ~/portal-stack/proxy/portal.conf:/etc/nginx/conf.d/default.conf:ro,Z
  -v ~/portal-stack/proxy/portal.crt:/etc/nginx/tls/portal.crt:ro,Z
  docker.io/library/nginx:1.26-alpine)
"${run[@]}"
sleep 3
podman ps --filter network=portal-net --format '{{.Names}}  {{.Status}}  [{{.Ports}}]' | sort
curl -sk -o /dev/null -w 'first page through the new proxy: %{http_code}\n' https://localhost:8443/requests/
```

**Expected:** four containers on `portal-net` (the directory, two nodes, the proxy); only `portal-proxy` has a port in brackets other than the directory's own `127.0.0.1:1389`: `127.0.0.1:8443->443/tcp`. The first page answers `200`.

## Exercise 5: Sign in

`Exercise 5 of 6` ●●●●●○

### Break-fix challenge
The stack is up and the first page answers. Now a person signs in.

```bash
signin() { J=~/perf/stack.jar; rm -f $J
  curl -sk -c $J -b $J -o /dev/null https://localhost:8443/requests/portal/home
  curl -sk -c $J -b $J -o /dev/null -w 'sign-in: %{http_code}\n' --data-urlencode j_username=alice --data-urlencode "j_password@$HOME/perf/alice.pass" https://localhost:8443/requests/j_security_check; }
node_of() { awk '$6=="JSESSIONID"{print $7}' ~/perf/stack.jar | sed 's/.*\.//'; }
mypage() { curl -sk -c ~/perf/stack.jar -b ~/perf/stack.jar -o /dev/null -w '%{http_code}\n' https://localhost:8443/requests/portal/home; }
signin
```

**Expected:** `sign-in: 200`. That is the sign-in form again: refused. Alice's password is right; the old portal on port 443 accepts it this minute. Find the reason before you open the fix. The nodes say it in their logs, which are in volumes now and also on `podman logs`.

**The case file.** Fill in the last column before you open the fix.

| | What you have |
|---|---|
| **The symptom** | `sign-in: 200`: the form again, no error page |
| **What works** | the first page through the new proxy; alice's password on the old portal |
| **What changed today** | where Tomcat runs. Not the settings: they were copied |
| **Where the node writes what went wrong** | `localhost.DATE.log` (module 04), now inside the container |
| **Your suspect** | ................................................ |

<details><summary>The fix</summary>

```bash
podman exec portal1 sh -c 'grep -ohE "CommunicationException: [^ ]*|Connection refused" logs/localhost.*.log | sort | uniq -c'
grep -oE '(connectionURL|url|value)="[^"]*(1389|1521|61616)[^"]*"' ~/portal-stack/conf/requests.xml
```

**Expected:** `CommunicationException: 127.0.0.1:1389` and `Connection refused`; and three addresses that all say `127.0.0.1`.

Inside a container, 127.0.0.1 is the container itself, and nothing listens there. On the hand-built server "this machine" was the right address for all three; in a container it is wrong for all three. The file came along unchanged, as files do.

```mermaid
%%{init: {"flowchart": {"htmlLabels": false}, "themeVariables": {"fontFamily": "arial"}}}%%
flowchart TB
  subgraph H["hand-built server"]
    direction LR
    T1["Tomcat"] -->|"127.0.0.1:1389"| D1[("directory")]
  end
  subgraph C["container portal1"]
    direction LR
    T2["Tomcat"] -->|"127.0.0.1:1389"| Q["nobody<br/>listens here"]
  end
  H ~~~ C
  D2[("portal-ldap")]
  T2 -.->|"the right address:<br/>portal-ldap:1389"| D2
  classDef bad fill:#FEE2E2,stroke:#DC2626,color:#1B1444
  classDef good fill:#DCFCE7,stroke:#16A34A,color:#1B1444
  class Q bad
  class D1,D2 good
```

*In words: the same address, 127.0.0.1, meant the server itself when Tomcat ran on the server. Inside a container it means the container, where no directory listens. The directory is reached by its name.*

```bash
edit=(sed -i -e 's|ldap://127.0.0.1:1389|ldap://portal-ldap:1389|'
  -e 's|@//127.0.0.1:1521/|@//host.containers.internal:1521/|'
  -e 's|tcp://127.0.0.1:61616|tcp://host.containers.internal:61616|' ~/portal-stack/conf/requests.xml)
"${edit[@]}"
grep -oE '(connectionURL|url|value)="[^"]*(1389|1521|61616)[^"]*"' ~/portal-stack/conf/requests.xml
podman restart portal1 >/dev/null; sleep 20
podman restart portal2 >/dev/null; sleep 20
signin
mypage
echo "alice is on $(node_of)"
```

**Expected:** the directory by its name on the network, the database and the broker as `host.containers.internal`; then `sign-in: 302`, `200`, and `alice is on portal1` (or `portal2`). One edit of one file fixed both nodes, because both mount the same file; each node was restarted in turn.
</details>

## Exercise 6: Prove what the ticket asks

`Exercise 6 of 6` ●●●●●●

The security officer wrote two rules. Each gets a command, not a promise.

| The ticket says | You prove it with | A pass looks like |
|---|---|---|
| "Only the proxy may be reachable" | `podman port` for every container | nothing for the nodes |
| "No password in a file anyone can read" | a search of four files and of `podman inspect` | `0`, five times |
| (yours) the cluster still works | a session from one node, asked on the other | `1` |

> **Predict first.** `curl http://localhost:8080/` from the host will answer `200`. The container nodes publish no port. So who is answering?

Only the proxy is reachable:

```bash
for c in portal1 portal2 portal-proxy; do echo "$c publishes: [$(podman port $c | tr '\n' ' ')]"; done
curl -s --max-time 3 -o /dev/null -w 'a node from the host: %{http_code}\n' http://127.0.0.1:8080/requests/ ; sudo ss -ltn | grep -c ':8443 '
```

**Expected:** nothing for the two nodes, `443/tcp -> 127.0.0.1:8443` for the proxy. (`a node from the host: 200` is the *old* Tomcat on 8080, still running; the container nodes have no port on the host at all.) One listener on 8443.

No password is in a file, in the image, or in what Podman shows:

```bash
PWS=$(lab passwords | awk 'NR>2{print $2}' | sort -u)
for f in ~/portal-stack/conf/requests.xml ~/portal-stack/conf/server.xml ~/portal-stack/portal.env ~/portal-stack/proxy/portal.conf; do
  echo "$(basename $f): $(echo "$PWS" | grep -cFf - $f || true) passwords"
done
podman inspect portal1 | grep -cFf <(echo "$PWS") || true
podman inspect portal1 --format '{{range .Mounts}}{{.Destination}} rw={{.RW}}{{"\n"}}{{end}}' | grep conf
```

**Expected:** `0 passwords` four times; `0` in everything `podman inspect` tells about the node; and both settings files mounted `rw=false`: the node cannot change its own settings.

The session is copied between the containers (the test of module 12, from inside, since the nodes have no port outside):

```bash
signin >/dev/null
S=$(awk '$6=="JSESSIONID"{print $7}' ~/perf/stack.jar); HERE=$(node_of); [ "$HERE" = portal1 ] && OTHER=portal2 || OTHER=portal1
echo "signed in on $HERE; $OTHER knows the session: $(podman exec $OTHER curl -s -H "Cookie: JSESSIONID=$S" http://localhost:8080/requests/portal/home | grep -c 'My requests' || true)"
```

**Expected:** `... knows the session: 1`.

**Why it matters.** A secret given as an environment value is not in a file and not in the image, and `podman inspect` does not show it. It *is* in the process's environment: whoever may run `podman exec portal1 env` can read it. Access to a container is access to its secrets; that is true of every way of passing a secret.

## Ticket LF-114: what changed

| | This morning | Now |
|---|---|---|
| Portal nodes | two Tomcat services installed by hand | two containers from one image |
| Settings | two copies, kept in step by hand | one file, mounted read-only into both |
| Passwords | in the settings files | Podman secrets: in no file and no image |
| Doors to the host | 443, 8080, 8081 and more | one: the proxy on 8443 |
| The way back | none | the hand-built portal still runs on 443, until module 16 |

## Before you move on

Answer from memory first. Then open the answers.

1. The portal ran on the server and fails in the container with a refused connection to `127.0.0.1`. Why?
2. Which command shows the value of a Podman secret again?
3. Two nodes, one image. Where do the differences between them live?

<details><summary>Answers</summary>

1. In a container, 127.0.0.1 is the container itself. The neighbour is reached by its name on the network, the host as `host.containers.internal`.
2. No Podman command does: `inspect` shows a name and a time. But a secret handed in as an environment value can be read by whoever may run `podman exec portal1 env`.
3. Outside the image: in the settings handed in at start (the mounted settings file and the secrets).

</details>

## Check your work

```bash
lab check m14
```

**Expected:** `PASS  module 14: every check passed`.

## Clean-up
Nothing to remove. Both portals run side by side: the hand-built one on port 443, the containers on 8443.

## Troubleshooting
| Symptom | Cause | Fix |
|---|---|---|
| `Error: ... secret name in use` | the secret exists already | nothing; or `podman secret rm NAME` and make it again |
| a node ends at once; `podman logs` shows `Unable to start cluster` | `--hostname` is missing or is not `portal1`/`portal2` | `podman rm -f` the node; start it with the `node` function |
| the proxy ends at once: `host not found in upstream "portal2:8080"` | a node was not running when the proxy started | start the nodes first, then `podman start portal-proxy` |
| `502` through 8443 | the nodes are still starting | wait 20 seconds; `podman logs portal1 \| tail` |
| `502` that stays; `podman logs portal-proxy` says `no live upstreams` | a node was started without `--ip` and has a new address | `podman exec portal-proxy nginx -s reload` helps for now; then make the node again with the `node` function |
| after sign-in the page answers `503` | the database address or the DB secret is wrong | `podman exec portal1 sh -c 'grep -oh "ORA-[0-9]*" logs/localhost.*.log \| sort \| uniq -c'` |
| in Firefox on `https://localhost:8443` you land on the old portal after signing in | the answer to a sign-in sends the browser on without a port number, so to port 443 | use the `curl` functions of this module; the browser moves to the containers in module 16 |
| the password is visible in `requests.xml` | the `sed` of Exercise 3 did not match | make the file again (Exercise 3) |

---

[← Module 13](../m13/README.md) · [All modules](../README.md) · [Module 15 →](../m15/README.md)
