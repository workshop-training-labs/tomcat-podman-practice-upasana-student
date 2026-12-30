# Module 16: Guided lab: the switch

> **Ticket LF-116** · from: the on-call engineer
> "Tonight the containers take over port 443. I am on call. I want to know before I go to bed how I get back if a release is bad."
> **Done when:** the old processes are stopped, people work on the containers over `https://localhost/`, a bad release has been rolled back, and a checkpoint of the stack is saved (Exercises 1 to 5).

**Time:** 2 hours · **Day 4, session 4** · a guided lab: less text, the same care.

## Objectives
- Switch port 443 from the hand-built portal to the containers, with seconds of interruption and a way back.
- Measure the new stack before the old one is let go.
- Release a new image to one node first, judge it, and roll it back.
- Save what is needed to build this stack again.

## Starting state
Module 15 is done. Both portals run: the hand-built one on 443, the containers on 8443.

```bash
lab check m15 | tail -1
```

**Expected:** `PASS  module 15: every check passed`.

## Exercise 1: The proxy takes port 443

Only the front door moves. The hand-built Tomcat services keep running, untouched: if anything goes wrong in the next minutes, the way back is two commands.

Port 443 is below 1024, and a user who is not root may not open such a port. Try:

```bash
sudo systemctl stop nginx
podman rm -f portal-proxy
proxy() { podman run -d --name portal-proxy --network portal-net --restart=always -p 127.0.0.1:$1:443 \
  --secret portal-tls-key \
  -v ~/portal-stack/proxy/portal.conf:/etc/nginx/conf.d/default.conf:ro,Z \
  -v ~/portal-stack/proxy/portal.crt:/etc/nginx/tls/portal.crt:ro,Z \
  docker.io/library/nginx:1.26-alpine; }
proxy 443 2>&1 | tail -1 | cut -c1-140 || true
podman rm -f portal-proxy >/dev/null 2>&1 || true
```

**Expected:** `Error: rootlessport cannot expose privileged port 443, you can add 'net.ipv4.ip_unprivileged_port_start=443' to /etc/sysctl.conf ...`. The administrator of the machine decides from which port number on ordinary users may listen. Lower it to 443, permanently, and start the proxy:

```bash
echo 'net.ipv4.ip_unprivileged_port_start=443' | sudo tee /etc/sysctl.d/90-portal-proxy.conf
sudo sysctl -p /etc/sysctl.d/90-portal-proxy.conf
proxy 443
sleep 3
curl -sk -o /dev/null -w 'https://localhost/requests/ answers: %{http_code}\n' https://localhost/requests/
podman port portal-proxy
```

**Expected:** the setting, twice; a container id; `answers: 200`; `443/tcp -> 127.0.0.1:443`. The portal was away for the seconds between `systemctl stop nginx` and here. Your Firefox bookmark has not changed.

The way back, while the old Tomcat services still run: `podman rm -f portal-proxy; sudo systemctl start nginx`.

## Exercise 2: Measure, then let go of the old

The Monday test of module 09, now against the containers:

```bash
cd ~/perf && rm -f stack.jtl
jmeter -n -t /opt/lab/jmeter/portal-read.jmx -q load.properties -Jthreads=100 -Jloops=200 -Jramp=10 -l stack.jtl -j /dev/null | grep '^summary ='
jtl-summary cluster.jtl stack.jtl
cd ~
```

**Expected:** `errors 0` in `stack.jtl`, and response times in the range of `cluster.jtl`, the hand-built cluster of module 12. That is your baseline: the containers carry Monday.

(Why not measure on port 8443 *before* the switch? Because the answer to a sign-in sends the browser on to `https://localhost/...` without a port number, which was the old portal. On the test run 20,000 of 20,400 requests failed that way. A portal has one address; test it on that address.)

Now nobody uses the hand-built portal any more. Stop it, and keep it from coming back at the next start of the machine:

```bash
sudo systemctl disable --now nginx tomcat tomcat2 2>&1 | grep -c Removed
systemctl is-active nginx tomcat tomcat2 || true
lab status
```

**Expected:** `3`; `inactive` three times; and five lines `running`, with Tomcat now `(containers: portal1 portal2)`. Nothing of the old portal is deleted: `/opt/tomcat` and its backups are your way back to day 3 (`podman rm -f portal-proxy; sudo systemctl enable --now tomcat tomcat2 nginx`).

## Exercise 3: People work

In Firefox (**Portal (HTTPS, from module 07)**): sign in as `charlie` and create the request `Pallet jack` with the details `For bay 4`. Sign out; sign in as `bob`, open **Manage requests**, approve it, press **Publish next event**.

**Expected:** `Request submitted.`, `Decision saved.`, and the message that an event was published.

Payroll's worker, as in module 08:

```bash
PORTAL_PW=$(lab passwords | awk '$1=="portal_lab"{print $2}')
cd ~/payroll && . ./worker-env.local
timeout 15 bash scripts/run-worker.sh 2>/dev/null || true
cd ~
sqlplus -s /nolog <<SQL
connect portal_lab/"$PORTAL_PW"@//localhost:1521/FREEPDB1
select (select count(*) from request_outbox where status='PENDING') as waiting,
       (select count(*) from request_outbox where status='SENT') as sent,
       (select count(*) from request_notifications) as notified from dual;
SQL
```

**Expected:** the worker's line for the event; `WAITING` 0, and `SENT` equal to `NOTIFIED`. The whole path of day 2 (browser, proxy, node, directory, database, broker, worker) now runs through containers, and nobody outside noticed more than a pause.

## Exercise 4: A release, and the way back

A colleague hands you release 1.1: "a smaller image; the database driver in Tomcat's `lib` is not needed". Build it as delivered, and release it to **one** node.

```bash
mkdir -p ~/portal-image/release-1.1 && cd ~/portal-image/release-1.1
cat > Containerfile <<'CF'
# Release 1.1: a smaller image; the database driver in lib is not needed.
FROM localhost/portal:1.0
USER 0
RUN rm /usr/local/tomcat/lib/ojdbc11.jar
USER 10001
CF
podman build -q -t localhost/portal:1.1 . >/dev/null && echo "built portal:1.1"
cd ~
NET=$(podman network inspect portal-net --format '{{(index .Subnets 0).Subnet}}' | cut -d. -f1-3)
hnode() { podman rm -f $1 >/dev/null 2>&1
  podman run -d --name $1 --hostname $1 --network portal-net --ip $NET.$2 --restart=always \
  --env-file ~/portal-stack/portal.env -e JVM_ROUTE=$1 \
  --secret db-password,type=env,target=DB_PASSWORD \
  --secret ldap-reader-password,type=env,target=LDAP_READER_PASSWORD \
  --secret mq-password,type=env,target=MQ_PASSWORD \
  -v ~/portal-stack/conf/server.xml:/usr/local/tomcat/conf/server.xml:ro,z \
  -v ~/portal-stack/conf/requests.xml:/usr/local/tomcat/conf/Catalina/localhost/requests.xml:ro,z \
  -v $1-logs:/usr/local/tomcat/logs \
  --read-only --tmpfs /tmp --tmpfs /usr/local/tomcat/temp --tmpfs /usr/local/tomcat/work \
  --cap-drop=ALL --security-opt no-new-privileges \
  --memory 768m --pids-limit 256 \
  --health-cmd 'curl -fs -o /dev/null http://localhost:8080/requests/ || exit 1' --health-interval 10s --health-retries 3 --health-start-period 20s \
  $3; }
hnode portal2 102 localhost/portal:1.1; sleep 40
podman ps --filter name=portal2 --format '{{.Names}}  {{.Image}}  {{.Status}}'
```

**Expected:** `built portal:1.1`, a container id, and `portal2  localhost/portal:1.1  Up 40 seconds (healthy)`.

### Break-fix challenge
Healthy. Would you release it to node 1 now and go to bed? Test what a person does, on that node alone: sign in and open a page.

```bash
nodetest() { podman exec -i $1 sh -c 'cd /tmp && rm -f j; curl -s -c j -b j -o /dev/null http://localhost:8080/requests/portal/home; curl -s -c j -b j -o /dev/null --data-urlencode j_username=alice --data-urlencode j_password@- http://localhost:8080/requests/j_security_check; curl -s -c j -b j -o /dev/null -w "%{http_code}" http://localhost:8080/requests/portal/home; rm -f j' < ~/perf/alice.pass; }
echo "portal1 (1.0), alice's page: $(nodetest portal1)"
echo "portal2 (1.1), alice's page: $(nodetest portal2)"
```

**Expected:** `200` on portal1, and `503` on portal2. The release is bad, the node says "healthy", and every person the proxy sends to node 2 has just lost their page. Decide what to do *first*, before you open the fix.

<details><summary>The fix</summary>

First get people working again; find the cause afterwards. That order is what the name `known-good` is for:

```bash
hnode portal2 102 localhost/portal:known-good; sleep 40
echo "portal2 (known-good), alice's page: $(nodetest portal2)"
podman ps --filter name=portal --format '{{.Names}}  {{.Image}}  {{.Status}}' | sort
```

**Expected:** `200`; both nodes `(healthy)`, node 2 on `localhost/portal:known-good`.

Now the cause, at leisure, without a running container:

```bash
podman run --rm localhost/portal:1.1 ls /usr/local/tomcat/lib | grep -c ojdbc || true
podman run --rm localhost/portal:known-good ls /usr/local/tomcat/lib | grep -c ojdbc || true
```

**Expected:** `0` and `1`. The pool `jdbc/PortalDB` belongs to Tomcat, not to the application, so Tomcat itself must be able to load the driver (module 03). The colleague looked inside the WAR and drew the wrong conclusion.

Three lessons for the on-call engineer:
1. **One node first.** Node 1 never ran 1.1. Half the people were hit for a minute, not all for a night.
2. **The health check was too shallow.** The first page needs no database. A health check should ask for something that needs what the application needs; ask the developers for such a page.
3. **Rolling back was one line**, because the last good image had a name that does not move by itself, and because settings and data are outside the image.
</details>

## Exercise 5: A checkpoint

Save what is needed to build this stack again, and nothing secret in clear text.

```bash
C=~/checkpoints/day4; mkdir -p $C && chmod 700 ~/checkpoints $C
tar -czf $C/portal-stack.tgz -C ~ portal-stack
for c in portal1 portal2 portal-proxy; do podman inspect $c --format '{{range .Config.CreateCommand}}{{.}} {{end}}' > $C/run-$c.txt; done
podman images --format '{{.Repository}}:{{.Tag}}  {{.ID}}' | grep 'localhost/portal' | sort > $C/images.txt
podman secret ls --format '{{.Name}}' | sort > $C/secret-names.txt
cp ~/portal-image/portal-1.0.tar.sha256 $C/
jtl-summary ~/perf/stack.jtl > $C/baseline.txt
lab ldap stop && podman volume export ldap-state -o $C/ldap-state.tar && lab ldap start
chmod 600 $C/*
ls -l $C | awk 'NR>1{print $1, $5, $NF}'
echo "passwords in the text files of the checkpoint: $(cat $C/*.txt | grep -cFf <(lab passwords | awk 'NR>2{print $2}') || true)"
```

**Expected:** nine files, all `-rw-------`; `PASS` lines for the directory's stop and start; and `0` passwords.

| In the checkpoint | Why |
|---|---|
| `portal-stack.tgz` | the settings of the nodes and the proxy (they hold names of secrets, not values) |
| `run-*.txt` | the exact command each container was made with |
| `images.txt`, `portal-1.0.tar.sha256` | which image is `known-good`, and the checksum of its archive (the archive itself is in `~/portal-image`) |
| `secret-names.txt` | which secrets must exist. Their values are not here: they belong in the company's password store |
| `ldap-state.tar` | the directory's data (it holds password hashes: keep it as carefully as a password file) |
| `baseline.txt` | what "normal" looked like on the day of the switch |

Not in it, and not yours to save: the database (the DBA's backup) and the broker's messages.

## Check your work

```bash
lab check m16
```

**Expected:** `PASS  module 16: every check passed`.

`lab check` for modules 01 to 12 describes the hand-built portal. After this module it reports the stopped services as failures; that is correct, and expected.

## Recap of day 4
- A network gives containers names; a volume keeps data when the container is replaced.
- Settings are mounted, passwords are secrets, the image holds neither.
- A container gets only what it needs: no root, no capabilities, no writable program, limits.
- `Up` is not `healthy`, and `healthy` is only as good as the question it asks.
- A release goes to one node first; the way back has a name.

## Clean-up
Nothing to remove. The image `localhost/portal:1.1` stays as the evidence for the colleague.

## Troubleshooting
| Symptom | Cause | Fix |
|---|---|---|
| the proxy does not start on 443: `address already in use` | the old Nginx still runs | `sudo systemctl stop nginx` |
| the proxy does not start on 443: privileged port | the setting was not lowered | Exercise 1, second block |
| `502` right after the proxy starts | it started before the nodes were ready | wait; `podman ps` |
| portal2 is `(unhealthy)` after the roll-back | it was looked at too early | wait a minute; `podman healthcheck run portal2; echo $?` |
| the worker prints nothing | no event was published | press **Publish next event** as `bob` |
| you want the hand-built portal back | | `podman rm -f portal-proxy; sudo systemctl enable --now tomcat tomcat2 nginx` |
