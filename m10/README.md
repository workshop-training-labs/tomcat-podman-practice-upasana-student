# Module 10: A second node, and people stay signed in

> **Ticket LF-110** · from: the on-call engineer
> "If that one Tomcat stops at night, I am called. Give me a second one, and keep people signed in."
> **Done when:** a signed-in person keeps working when their node is stopped (Exercise 6).

**Time:** 2 hours · **Day 3, session 2**

## Where you are

The whole portal as it will stand at the end of the week. **Amber** is what you work on in this module, blue is there already, grey comes later.

```mermaid
%%{init: {"flowchart": {"htmlLabels": false}, "themeVariables": {"fontFamily": "arial"}}}%%
flowchart LR
  B([Browser])
  PX["Nginx proxy<br/>balances"]
  T1["Tomcat node1"]
  T2["Tomcat node2<br/>(new today)"]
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
  class T1,T2,PX today
  class LDAP,DB,MQ,W there
  class B later
  classDef today fill:#FEF3C7,stroke:#F59E0B,color:#1B1444
  classDef there fill:#E0E7FF,stroke:#4F46E5,color:#1B1444
  classDef later fill:#F8FAFC,stroke:#CBD5E1,color:#94A3B8,stroke-dasharray:4
  classDef bad fill:#FEE2E2,stroke:#DC2626,color:#1B1444
  classDef good fill:#DCFCE7,stroke:#16A34A,color:#1B1444
```

*In words: today a second Tomcat joins. The proxy spreads people over both, and the two nodes copy sessions to each other.*


## Your route

```mermaid
%%{init: {"flowchart": {"htmlLabels": false}, "themeVariables": {"fontFamily": "arial"}}}%%
flowchart LR
  E1["1 · Name<br/>node 1,<br/>cluster settings"] --> E2["2 · Node 2:<br/>a copy with<br/>four differences"] --> E3["3 · The proxy<br/>balances"] --> E4["4 · A person<br/>stays<br/>on one node"] --> E5["5 · Her<br/>node stops<br/>(WAR as<br/>delivered)"] --> E6["6 · Her<br/>node stops<br/>(cluster WAR)"] --> E7["7 · What still<br/>is one"]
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
- Run a second Tomcat from the same program with its own `CATALINA_BASE`, ports and service.
- Balance requests over both nodes, and keep each person on one node (sticky sessions).
- Join the two nodes into a cluster with a fixed member list, so that sessions are copied.
- See why this needs the supplier's *cluster* WAR, and what differs in it.

## Starting state
Module 09 is done: one tuned Tomcat behind the proxy.

```bash
lab check m09 | tail -1
```

**Expected:** `PASS  module 09: every check passed`.

## Exercise 1: Give node 1 a name and the cluster settings

`Exercise 1 of 7` ●○○○○○○

Two changes in `server.xml`, inside `<Engine>`: a name for this node (`jvmRoute`), and the cluster.

```bash
sudo tar -czf /opt/tomcat/backup/conf-$(date +%F-%H%M)-before-cluster.tgz -C /opt/tomcat/base conf bin/setenv.sh
cat > ~/cluster.xml <<'XML'
      <!-- Two nodes on this machine copy their sessions to each other. The member list is fixed: no multicast. -->
      <Cluster className="org.apache.catalina.ha.tcp.SimpleTcpCluster" channelSendOptions="6">
        <Manager className="org.apache.catalina.ha.session.DeltaManager" expireSessionsOnShutdown="false" notifyListenersOnReplication="true"/>
        <Channel className="org.apache.catalina.tribes.group.GroupChannel">
          <Membership className="org.apache.catalina.tribes.membership.StaticMembershipService">
            <Member className="org.apache.catalina.tribes.membership.StaticMember" host="127.0.0.1" port="4004" uniqueId="{0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,1}"/>
            <Member className="org.apache.catalina.tribes.membership.StaticMember" host="127.0.0.1" port="4005" uniqueId="{0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,2}"/>
          </Membership>
          <Receiver className="org.apache.catalina.tribes.transport.nio.NioReceiver" address="127.0.0.1" port="4004" autoBind="0" selectorTimeout="5000" maxThreads="6"/>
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
XML
S=/opt/tomcat/base/conf/server.xml
sudo sed -i 's|<Engine name="Catalina" defaultHost="localhost">|<Engine name="Catalina" defaultHost="localhost" jvmRoute="node1">|' $S
sudo sed -i '/jvmRoute="node1">/r /home/student/cluster.xml' $S
sudo grep -cE 'jvmRoute="node1">|channelSendOptions="6"|port="4004" autoBind' $S
```

**Expected:** `3`.

| Setting | What it means |
|---|---|
| `jvmRoute="node1"` | this node's name; Tomcat appends it to every session id (`...ABC.node1`) |
| `StaticMembershipService` with two `Member` | the nodes are listed by address. The default finds members by multicast, which most company networks (and all clouds) block |
| `Receiver ... port="4004"` | where this node listens for the other's messages. The only line that differs per node |
| `channelSendOptions="6"` | a request is answered only after the other node has confirmed the copy |
| `DeltaManager` | every session is copied to every node: right for two to four nodes |

The database limit: two nodes will each have a pool. Ten each would be twenty, and the DBA allows ten. Halve it:

```bash
X=/opt/tomcat/base/conf/Catalina/localhost/requests.xml
sudo sed -i 's|maxTotal="10"|maxTotal="5"|; s|maxIdle="10"|maxIdle="5"|; s|minIdle="2"|minIdle="1"|' $X
sudo grep -oE '(maxTotal|maxIdle|minIdle)="[0-9]+"' $X | tr '\n' ' '; echo
```

**Expected:** `maxTotal="5" maxIdle="5" minIdle="1"`. `maxIdle` stays equal to `maxTotal`: the lesson of module 09.

## Exercise 2: Node 2 is a copy with four differences

`Exercise 2 of 7` ●●○○○○○

```mermaid
%%{init: {"flowchart": {"htmlLabels": false}, "themeVariables": {"fontFamily": "arial"}}}%%
flowchart TB
  H["/opt/tomcat/<br/>home<br/>ONE program"] --> B1["base · node1<br/>connector<br/>8080 · receiver<br/>4004"]
  H --> B2["base of node<br/>2 · node2<br/>connector<br/>8081 · receiver<br/>4005 ·<br/>shutdown<br/>port 8006"]
  B1 <-->|"sessions copied"| B2
  class B2 today
  class H,B1 there
  classDef today fill:#FEF3C7,stroke:#F59E0B,color:#1B1444
  classDef there fill:#E0E7FF,stroke:#4F46E5,color:#1B1444
  classDef later fill:#F8FAFC,stroke:#CBD5E1,color:#94A3B8,stroke-dasharray:4
  classDef bad fill:#FEE2E2,stroke:#DC2626,color:#1B1444
  classDef good fill:#DCFCE7,stroke:#16A34A,color:#1B1444
```

*In words: one program, two installations. Node 2 is a copy of node 1 with four values changed, so the two can live on one machine.*


One program (`/opt/tomcat/home`), two installations. This is what `CATALINA_BASE` was for.

```bash
sudo systemctl stop tomcat
sudo cp -a /opt/tomcat/base /opt/tomcat/base2
sudo find /opt/tomcat/base2/logs /opt/tomcat/base2/work /opt/tomcat/base2/temp -mindepth 1 -delete
S2=/opt/tomcat/base2/conf/server.xml
sudo sed -i 's|<Server port="8005"|<Server port="8006"|; s|<Connector port="8080" address="127.0.0.1"|<Connector port="8081" address="127.0.0.1"|; s|jvmRoute="node1">|jvmRoute="node2">|; s|port="4004" autoBind|port="4005" autoBind|' $S2
sudo sed -i 's|/opt/tomcat/base/|/opt/tomcat/base2/|g' /opt/tomcat/base2/bin/setenv.sh
sudo diff /opt/tomcat/base/conf/server.xml $S2 | grep '^>' | cut -c1-90
sudo sed 's|Employee Request Portal)|Employee Request Portal, node 2)|; s|CATALINA_BASE=/opt/tomcat/base|CATALINA_BASE=/opt/tomcat/base2|' /etc/systemd/system/tomcat.service | sudo tee /etc/systemd/system/tomcat2.service >/dev/null
sudo systemctl daemon-reload
sudo systemctl start tomcat
sudo systemctl enable --now tomcat2
sleep 20
systemctl is-active tomcat tomcat2
sudo ss -ltn | grep -E ':(8080|8081|4004|4005) ' | awk '{print $4}' | sort
```

**Expected:** four changed lines (shutdown port 8006, connector 8081, `node2`, receiver 4005); `active` twice; listeners on 8080, 8081, 4004 and 4005, all on this machine only.

```bash
sudo journalctl -u tomcat -u tomcat2 --no-pager --since "-2 min" | grep -oE 'Replication member added[^$]{0,60}|memberAdded[^$]{0,60}' | cut -c1-90 | sort | uniq -c
for p in 8080 8081; do curl -s -o /dev/null -w "node on $p: %{http_code}\n" http://127.0.0.1:$p/requests/; done
```

**Expected:** each node reports the other as a member, and both answer `200`.

## Exercise 3: The proxy balances, and keeps each person on their node

`Exercise 3 of 7` ●●●○○○○

```mermaid
%%{init: {"flowchart": {"htmlLabels": false}, "themeVariables": {"fontFamily": "arial"}}}%%
flowchart LR
  A(["a request with<br/>a session<br/>cookie<br/>its name ends<br/>in .node1"]) --> PX{"Nginx reads<br/>the ending"}
  PX -->|"node1 answers"| N1["node1"]
  PX -.->|"node1 does not answer"| N2["node2"]
  NEW(["a request<br/>without a<br/>session"]) --> PX2{"Nginx picks<br/>a node"} --> N1
  PX2 --> N2
  class PX,PX2 today
  class N1,N2 there
  classDef today fill:#FEF3C7,stroke:#F59E0B,color:#1B1444
  classDef there fill:#E0E7FF,stroke:#4F46E5,color:#1B1444
  classDef later fill:#F8FAFC,stroke:#CBD5E1,color:#94A3B8,stroke-dasharray:4
  classDef bad fill:#FEE2E2,stroke:#DC2626,color:#1B1444
  classDef good fill:#DCFCE7,stroke:#16A34A,color:#1B1444
```

*In words: a person with a session is sent to the node named at the end of their cookie. If that node does not answer, the other one gets the request. A newcomer is sent to either.*


Nginx gets the list of nodes. A person with a session is sent to the node named in their cookie; if that node does not answer, to the other one.

```bash
sudo sed -i '1i # Which node first? The one named at the end of the session cookie. Without a cookie: either.\nmap $cookie_JSESSIONID $portal_pool {\n    ~\\.node1$  node1_first;\n    ~\\.node2$  node2_first;\n    default    portal_nodes;\n}\nupstream portal_nodes { server 127.0.0.1:8080; server 127.0.0.1:8081; }\nupstream node1_first  { server 127.0.0.1:8080; server 127.0.0.1:8081 backup; }\nupstream node2_first  { server 127.0.0.1:8081; server 127.0.0.1:8080 backup; }\n' /etc/nginx/conf.d/portal.conf
sudo sed -i 's|proxy_pass http://127.0.0.1:8080;|proxy_pass http://$portal_pool;|' /etc/nginx/conf.d/portal.conf
sudo head -9 /etc/nginx/conf.d/portal.conf
sudo nginx -t && sudo systemctl reload nginx
for i in $(seq 20); do curl -skI https://localhost/requests/portal/home | grep -io 'JSESSIONID=[^;]*' | sed 's/.*\.//'; done | sort | uniq -c
```

**Expected:** the `map` and three `upstream` blocks, `test is successful`, then two lines, one for `node1` and one for `node2`: twenty visitors without a session each got a new one, and its name ends with the node that made it. The two counts are not equal (on the test run 5 to 1 of six): Nginx runs several worker processes, and each takes turns on its own.

## Exercise 4: A person signs in, and stays on one node

`Exercise 4 of 7` ●●●●○○○

A sign-in from the shell, so that you can see the cookie. (Her password goes into a file without a line break: module 05.)

```bash
(umask 077; lab passwords | awk '$1=="alice"{print $2}' | tr -d '\n' > ~/perf/alice.pass)
signin() { J=~/perf/session.jar; rm -f $J
  curl -sk -c $J -b $J -o /dev/null https://localhost/requests/portal/home
  curl -sk -c $J -b $J -o /dev/null -w 'sign-in: %{http_code}\n' --data-urlencode j_username=alice --data-urlencode "j_password@$HOME/perf/alice.pass" https://localhost/requests/j_security_check; }
node()   { awk '$6=="JSESSIONID"{print $7}' ~/perf/session.jar | sed 's/.*\.//'; }
mypage() { curl -sk -c ~/perf/session.jar -b ~/perf/session.jar https://localhost/requests/portal/home | grep -c 'My requests' || true; }
signin
echo "the session lives on $(node)"
for i in 1 2 3 4 5; do mypage; done | tr '\n' ' '; echo "<- 1 means: her own page"
```

**Expected:** `sign-in: 302`, `the session lives on node1` (or `node2`), and `1 1 1 1 1`: every request went to her node.

## Exercise 5: Her node stops (with the WAR as delivered)

`Exercise 5 of 7` ●●●●●○○

> **Predict first.** The cluster is configured and each node reports the other as a member. Alice's node stops. Is she still signed in when the other node answers?

```bash
FIRST=$(node); echo "stopping $FIRST"
[ "$FIRST" = node1 ] && sudo systemctl stop tomcat || sudo systemctl stop tomcat2
sleep 3
mypage
```

**Expected:** `0`. The proxy did its part: the other node answered. But it answered with the sign-in form. Alice has lost her session, and whatever she was typing.

### Break-fix challenge
The cluster is configured, both members saw each other, and the session was still not copied. Why? One file is the reason, and you looked inside it in module 02. Compare what the supplier delivered:

```bash
[ "$FIRST" = node1 ] && sudo systemctl start tomcat || sudo systemctl start tomcat2
ls /opt/lab/kit/prebuilt/*.war
diff <(unzip -p /opt/lab/kit/prebuilt/requests.war WEB-INF/web.xml) <(unzip -p /opt/lab/kit/prebuilt/requests-cluster.war WEB-INF/web.xml) || true
```

**Expected:** two WARs, and one line of difference.

**The case file.** Fill in the last line before you open the fix.

| | What you have |
|---|---|
| **The symptom** | after her node stopped, alice got the sign-in form: the session was not copied |
| **What works** | both members see each other; the proxy sent her to the other node |
| **Where to look** | one file, and you looked inside it in module 02 |
| **The evidence** | two WARs from the supplier, one line of difference |
| **Your suspect** | ................................................ |

<details><summary>The fix</summary>

`<distributable/>`. An application must *declare* that its sessions may be copied to another JVM; without it Tomcat keeps them in the node's memory, cluster or not. It is a promise by the supplier that everything the application puts into a session can be written to a stream. That is why it is the supplier's WAR to deliver, and not a line for you to add: "the WAR is supported only unchanged".

Deploy the cluster WAR on both nodes, under the same name:

```bash
sudo systemctl stop tomcat tomcat2
for b in base base2; do
  sudo rm -rf /opt/tomcat/$b/webapps/requests /opt/tomcat/$b/webapps/requests.war
  sudo install -o tomcat -g tomcat -m 640 /opt/lab/kit/prebuilt/requests-cluster.war /opt/tomcat/$b/webapps/requests.war
done
sudo systemctl start tomcat tomcat2
sleep 20
for p in 8080 8081; do curl -s -o /dev/null -w "node on $p: %{http_code}\n" http://127.0.0.1:$p/requests/; done
```

**Expected:** `200` from both nodes.
</details>

## Exercise 6: Her node stops (with the cluster WAR)

`Exercise 6 of 7` ●●●●●●○

```mermaid
%%{init: {"flowchart": {"htmlLabels": false}, "themeVariables": {"fontFamily": "arial"}}}%%
flowchart LR
  S["alice's session<br/>on node1"] -->|"every change is copied<br/>(the WAR says distributable)"| C["a copy<br/>on node2"]
  X(["node1 stops"]) --> T["node2 takes the<br/>session over<br/>and renames<br/>it: ...node2"]
  C --> T --> OK["alice is still<br/>signed in"]
  class X bad
  class OK good
  classDef today fill:#FEF3C7,stroke:#F59E0B,color:#1B1444
  classDef there fill:#E0E7FF,stroke:#4F46E5,color:#1B1444
  classDef later fill:#F8FAFC,stroke:#CBD5E1,color:#94A3B8,stroke-dasharray:4
  classDef bad fill:#FEE2E2,stroke:#DC2626,color:#1B1444
  classDef good fill:#DCFCE7,stroke:#16A34A,color:#1B1444
```

*In words: with the cluster WAR every change to a session is sent to the other node. When her node stops, the other one already has her session and takes it over.*


```bash
signin
FIRST=$(node); echo "the session lives on $FIRST; stopping it"
mypage
[ "$FIRST" = node1 ] && sudo systemctl stop tomcat || sudo systemctl stop tomcat2
sleep 3
mypage
echo "the session now lives on $(node)"
[ "$FIRST" = node1 ] && sudo systemctl start tomcat || sudo systemctl start tomcat2
sleep 20
systemctl is-active tomcat tomcat2
```

**Expected:** `1` before the stop, `1` after it: she is still signed in. The session's name now ends with the other node's name: the surviving node took the session over and renamed it, so the proxy keeps sending her there. Then `active` twice.

**Why it matters.** The on-call engineer can sleep: one node stopping is no longer an outage, and nobody is signed out. The price: every change to a session is sent to the other node before the answer goes out. Keep sessions small.

## Exercise 7: What still is one, and keep the configuration

`Exercise 7 of 7` ●●●●●●●

```bash
sha256sum /opt/lab/kit/prebuilt/requests.war /opt/tomcat/staging/requests.war | cut -c1-64 | uniq | wc -l
for b in base base2; do sudo tar -czf /opt/tomcat/backup/conf-$(date +%F-%H%M)-cluster-$b.tgz -C /opt/tomcat/$b conf bin/setenv.sh; done
sudo chown tomcat:tomcat /opt/tomcat/backup/conf-*.tgz
rm -f ~/cluster.xml
```

**Expected:** `1`: the delivered WAR is still the delivered WAR; you deployed a second supplied file, you changed none.

Two nodes share one machine, one database, one directory, one broker and one proxy. Each of those is still a single point of failure. The cluster protects against the failure it was built for: a Tomcat that stops.

## Ticket LF-110: what changed

|  | Before | Now |
|---|---|---|
| One Tomcat stops at night | the portal is down; the on-call engineer is called | the other node answers |
| People who were signed in | signed out, their typing lost | stay signed in |
| Connections to the database | one pool of 10 | two pools of 5: still 10 |
| The delivered WAR |  | unchanged; the supplier's cluster WAR is deployed beside your settings |
| Still single |  | the machine, the database, the directory, the broker, the proxy |

## Before you move on

Answer from memory first. Then open the answers.

1. Members see each other, and sessions are still not copied. What is missing, and where?
2. Why did each pool go from 10 connections to 5?
3. What does the cluster not protect against?

<details><summary>Answers</summary>

1. `<distributable/>` in the application's `web.xml`: the application must declare that its sessions may be copied.
2. Two nodes have a pool each. Ten each would be twenty, and the DBA allows ten.
3. Anything that is still one: the machine, the database, the directory, the broker, the proxy.

</details>

## Check your work

```bash
lab check m10
```

**Expected:** `PASS  module 10: every check passed`.

## Clean-up
Nothing to remove. Both nodes stay.

## Troubleshooting
| Symptom | Cause | Fix |
|---|---|---|
| `tomcat2` does not start: `Address already in use` | a port was not changed in `base2` | the four differences of Exercise 2 |
| no "member added" line | the two `Receiver` ports are the same, or a node is down | `sudo ss -ltn \| grep 400`; Exercise 2 |
| `nginx: [emerg] invalid number of arguments in "map"` | a backslash was lost when the lines were added | compare with the `head -9` of Exercise 3 |
| after the stop: `0` although the cluster WAR is deployed | the WAR was replaced on one node only, or the expanded folder `webapps/requests` of the old WAR was left | the fix of Exercise 5, both nodes |
| the database refuses connections (`ORA-12516`) | both pools together are over the limit, or `maxIdle` is below `maxTotal` | Exercise 1, last block |

---

[← Module 09](../m09/README.md) · [All modules](../README.md) · [Module 11 →](../m11/README.md)
