# Module 10: A second node, and people stay signed in

> **Ticket LF-110** · from: the on-call engineer
> "If that one Tomcat stops at night, I am called. Give me a second one, and keep people signed in."
> **Done when:** a signed-in person keeps working when their node is stopped (Exercise 6).

**Time:** 2 hours · **Day 3, session 2**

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

A sign-in from the shell, so that you can see the cookie. (Her password goes into a file without a line break: module 05.)

```bash
umask 077
lab passwords | awk '$1=="alice"{print $2}' | tr -d '\n' > ~/perf/alice.pass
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

```bash
sha256sum /opt/lab/kit/prebuilt/requests.war /opt/tomcat/staging/requests.war | cut -c1-64 | uniq | wc -l
for b in base base2; do sudo tar -czf /opt/tomcat/backup/conf-$(date +%F-%H%M)-cluster-$b.tgz -C /opt/tomcat/$b conf bin/setenv.sh; done
sudo chown tomcat:tomcat /opt/tomcat/backup/conf-*.tgz
rm -f ~/cluster.xml
```

**Expected:** `1`: the delivered WAR is still the delivered WAR; you deployed a second supplied file, you changed none.

Two nodes share one machine, one database, one directory, one broker and one proxy. Each of those is still a single point of failure. The cluster protects against the failure it was built for: a Tomcat that stops.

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
