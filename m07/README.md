# Module 07: HTTPS in front, and less to attack

> **Ticket LF-107** · from: the security officer
> "Passwords cross the network in clear text. HTTPS in front, and the Manager closed to everyone but you."
> **Done when:** HTTP is redirected to HTTPS, the security headers are there, the default applications are gone, and the Manager is refused through the proxy (Exercises 3 to 6).

**Time:** 2 hours · **Day 2, session 3**

## Where you are

The whole portal as it will stand at the end of the week. **Amber** is what you work on in this module, blue is there already, grey comes later.

```mermaid
%%{init: {"flowchart": {"htmlLabels": false}, "themeVariables": {"fontFamily": "arial"}}}%%
flowchart LR
  B([Browser])
  PX["Nginx proxy<br/>HTTPS,<br/>port 443"]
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
  class PX today
  class T1,LDAP,DB,MQ,W there
  class B,T2 later
  classDef today fill:#FEF3C7,stroke:#F59E0B,color:#1B1444
  classDef there fill:#E0E7FF,stroke:#4F46E5,color:#1B1444
  classDef later fill:#F8FAFC,stroke:#CBD5E1,color:#94A3B8,stroke-dasharray:4
  classDef bad fill:#FEE2E2,stroke:#DC2626,color:#1B1444
  classDef good fill:#DCFCE7,stroke:#16A34A,color:#1B1444
```

*In words: today Nginx goes in front. It speaks HTTPS to the browser and passes requests to Tomcat, which stops listening to the network itself.*


## Your route

```mermaid
%%{init: {"flowchart": {"htmlLabels": false}, "themeVariables": {"fontFamily": "arial"}}}%%
flowchart LR
  E1["1 · A certificate"] --> E2["2 · The proxy<br/>(and a<br/>real fault)"] --> E3["3 · Redirect<br/>and headers"] --> E4["4 · Tell<br/>Tomcat, close<br/>its own door"] --> E5["5 · Remove<br/>what<br/>nobody needs"] --> E6["6 · The<br/>Manager,<br/>for you only"]
  class E1,E3,E4,E5,E6 there
  class E2 bad
  classDef today fill:#FEF3C7,stroke:#F59E0B,color:#1B1444
  classDef there fill:#E0E7FF,stroke:#4F46E5,color:#1B1444
  classDef later fill:#F8FAFC,stroke:#CBD5E1,color:#94A3B8,stroke-dasharray:4
  classDef bad fill:#FEE2E2,stroke:#DC2626,color:#1B1444
  classDef good fill:#DCFCE7,stroke:#16A34A,color:#1B1444
```


The red step is where something breaks on purpose.

Where you see **Predict first**, say your answer aloud or write it down *before* you run the command. Being wrong first is how this sticks.

## Objectives
- Put Nginx in front of Tomcat as a reverse proxy (a server that takes the request and passes it on) with TLS.
- Redirect HTTP to HTTPS and add the standard security headers.
- Tell Tomcat it sits behind a proxy (`RemoteIpValve`) and close its own port to the network.
- Remove what is not needed: the default applications. Keep the Manager for yourself only.

## Starting state
Module 06 is done. Nginx is installed and not set up.

```bash
lab check m06 | tail -1
nginx -v
systemctl is-active nginx || true
```

**Expected:** `PASS  module 06: every check passed`, `nginx version: nginx/1.26...`, `inactive`.

## Exercise 1: A certificate

`Exercise 1 of 6` ●○○○○○

A real server gets its certificate from the company's certificate authority. For the lab you sign your own. The browser will warn about it, and that warning is correct.

> **Reading the command.** A long command is written as a list in brackets (`cert=( ... )`) and then run with `"${cert[@]}"`. It does the same as one long line, it is easier to read, and it can be pasted from any laptop without breaking. You will meet this form again from Module 14 on.

```bash
sudo install -d -m 750 /etc/nginx/tls
cert=(sudo openssl req -x509 -newkey rsa:2048 -nodes -days 30 -subj "/CN=localhost"
  -addext "subjectAltName=DNS:localhost,IP:127.0.0.1"
  -keyout /etc/nginx/tls/portal.key -out /etc/nginx/tls/portal.crt)
"${cert[@]}" 2>/dev/null
sudo chmod 600 /etc/nginx/tls/portal.key
sudo openssl x509 -in /etc/nginx/tls/portal.crt -noout -subject -enddate -ext subjectAltName
```

**Expected:** `subject=CN=localhost`, an end date 30 days from today, and `DNS:localhost, IP Address:127.0.0.1`.

**Why it matters.** Browsers ignore the `CN` and check the "subject alternative name". A certificate without it fails in every current browser. The key is readable by root only: whoever has it can pretend to be the portal.

## Exercise 2: The proxy

`Exercise 2 of 6` ●●○○○○

> **Predict first.** The proxy's settings will pass the syntax test, and Tomcat runs. What will the first request through the proxy answer?

```bash
sudo tee /etc/nginx/conf.d/portal.conf >/dev/null <<'NGINX'
# The Employee Request Portal behind HTTPS. Tomcat listens on 127.0.0.1:8080.
server {
    listen 80;
    listen [::]:80;
    server_name localhost;
    return 301 https://$host$request_uri;
}
server {
    listen 443 ssl;
    listen [::]:443 ssl;
    server_name localhost;
    ssl_certificate     /etc/nginx/tls/portal.crt;
    ssl_certificate_key /etc/nginx/tls/portal.key;
    ssl_protocols       TLSv1.2 TLSv1.3;

    add_header Strict-Transport-Security "max-age=31536000" always;
    add_header X-Content-Type-Options    "nosniff" always;
    add_header X-Frame-Options           "DENY" always;

    # Tomcat's own tools are not for the network
    location /manager      { return 403; }
    location /host-manager { return 403; }

    location / {
        proxy_pass http://127.0.0.1:8080;
        proxy_set_header Host              $host;
        proxy_set_header X-Forwarded-For   $remote_addr;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_read_timeout 30s;
    }
}
NGINX
sudo nginx -t
sudo systemctl enable --now nginx
sleep 2
curl -sk -o /dev/null -w '%{http_code}\n' https://localhost/requests/
```

**Expected:** `syntax is ok` and `test is successful`, then `502`. Not `200`.

### Break-fix challenge (this one is real, nobody staged it)
`502 Bad Gateway` means: Nginx is up, and could not reach the server behind it. Check each side on its own, then look at what stands between them, before you open the fix.

```bash
curl -s -o /dev/null -w 'Tomcat itself: %{http_code}\n' http://127.0.0.1:8080/requests/
sudo tail -1 /var/log/nginx/error.log | grep -o '([0-9]*: [A-Za-z ]*) while connecting to upstream'
getenforce
```

**Expected:** `Tomcat itself: 200`; `(13: Permission denied) while connecting to upstream`; `Enforcing`.

**The case file.** Fill in the last line before you open the fix.

| | What you have |
|---|---|
| **The symptom** | `502 Bad Gateway` through the proxy |
| **Tomcat, asked directly** | answers `200` |
| **Nginx** | runs, and its settings passed the test |
| **Nginx's error log** | `(13: Permission denied) while connecting to upstream` |
| **Still to explain** | who on this server may forbid a *running* program to open a connection? |
| **Your suspect** | ................................................ |

<details><summary>The fix</summary>

Tomcat answers. Nginx is *not permitted* to connect: that is not a firewall message and not a file permission. It is SELinux, which by default lets a web server serve files and nothing more. One switch allows it to open network connections:

```bash
getsebool httpd_can_network_connect
sudo setsebool -P httpd_can_network_connect 1
curl -sk -o /dev/null -w '%{http_code}\n' https://localhost/requests/
```

**Expected:** `off`, then (after some seconds, `-P` writes the policy to disk so it survives a restart) `200`. The wrong fix is `setenforce 0`: it makes the 502 go away and switches off every other protection on the server with it.
</details>

## Exercise 3: Redirect and headers

`Exercise 3 of 6` ●●●○○○

```bash
curl -s -o /dev/null -w '%{http_code} -> %{redirect_url}\n' http://localhost/requests/
curl -skI https://localhost/requests/ | grep -iE '^HTTP|strict-transport|x-content-type|x-frame'
```

**Expected:** `301 -> https://localhost/requests/`; `HTTP/1.1 200`, and the three headers.

In Firefox, open the bookmark **Portal (HTTPS, from module 07)**. Accept the warning about the self-signed certificate (Advanced, Accept the Risk and Continue): on this lab machine you know who signed it.

**Why it matters.** `Strict-Transport-Security` tells a browser to use HTTPS for this site from now on, even if someone types `http://`. `nosniff` stops a browser from guessing a file's type. `X-Frame-Options: DENY` stops another site from showing the portal inside its own page and tricking a click.

## Exercise 4: Tell Tomcat about the proxy, and close its own door

`Exercise 4 of 6` ●●●●○○

```mermaid
%%{init: {"flowchart": {"htmlLabels": false}, "themeVariables": {"fontFamily": "arial"}}}%%
flowchart TB
  subgraph BEFORE["this morning"]
    direction LR
    N1(["the network"]) -->|"port 8080 · clear text"| T1["Tomcat"]
  end
  subgraph AFTER["after this exercise"]
    direction LR
    N2(["the network"]) -->|"port 443 · HTTPS"| PX["Nginx"]
    N2 -.->|"port 80: sent to HTTPS"| PX
    PX -->|"127.0.0.1:8080<br/>+ X-Forwarded headers"| T2["Tomcat<br/>this machine<br/>only"]
    N2 -.-x|"port 8080: closed"| T2
  end
  BEFORE ~~~ AFTER
  class T1 bad
  class PX today
  class T2 good
  classDef today fill:#FEF3C7,stroke:#F59E0B,color:#1B1444
  classDef there fill:#E0E7FF,stroke:#4F46E5,color:#1B1444
  classDef later fill:#F8FAFC,stroke:#CBD5E1,color:#94A3B8,stroke-dasharray:4
  classDef bad fill:#FEE2E2,stroke:#DC2626,color:#1B1444
  classDef good fill:#DCFCE7,stroke:#16A34A,color:#1B1444
```

*In words: this morning anyone on the network could talk to Tomcat directly, in clear text. Afterwards the only way in is Nginx over HTTPS; Tomcat listens on this machine only and learns from the proxy's headers who the real client is.*


Tomcat still believes every request comes from 127.0.0.1 over plain HTTP. Look at the session cookie it sends:

```bash
curl -skI https://localhost/requests/portal/home | grep -i '^set-cookie'
```

**Expected:** `Set-Cookie: JSESSIONID=...; Path=/requests; HttpOnly`. No `Secure`: Tomcat thinks the connection is unencrypted, so a browser would also send this cookie over plain HTTP.

Back up first (the habit from module 01), then make two changes in `server.xml`: bind the connector to this machine only, and add the valve that reads the proxy's headers.

```bash
sudo tar -czf /opt/tomcat/backup/conf-$(date +%F-%H%M)-before-proxy.tgz -C /opt/tomcat/base conf bin/setenv.sh
sudo sed -i 's|<Connector port="8080" protocol="HTTP/1.1"|<Connector port="8080" address="127.0.0.1" protocol="HTTP/1.1"|' /opt/tomcat/base/conf/server.xml
sudo sed -i 's|^\( *\)</Host>|\1  <Valve className="org.apache.catalina.valves.RemoteIpValve" remoteIpHeader="X-Forwarded-For" protocolHeader="X-Forwarded-Proto" />\n\1</Host>|' /opt/tomcat/base/conf/server.xml
sudo grep -nE 'address="127.0.0.1"|RemoteIpValve' /opt/tomcat/base/conf/server.xml | cut -c1-110
sudo systemctl restart tomcat
sleep 10
curl -skI https://localhost/requests/portal/home | grep -i '^set-cookie'
sudo ss -ltn | grep ':8080 '
```

**Expected:** both lines in `server.xml`; the cookie now ends with `; Secure; HttpOnly`; the listener is on `127.0.0.1:8080` (written `[::ffff:127.0.0.1]:8080`), no longer on every address.

**Why it matters.** The valve trusts `X-Forwarded-*` only from proxies it knows (by default this machine and private networks). The application now sees the real client address and "https", so its cookies and redirects are right. With the connector on 127.0.0.1, the only way in from the network is through Nginx, where the rules are.

## Exercise 5: Remove what nobody needs

`Exercise 5 of 6` ●●●●●○

```bash
sudo ls /opt/tomcat/base/webapps
sudo rm -rf /opt/tomcat/base/webapps/ROOT /opt/tomcat/base/webapps/docs /opt/tomcat/base/webapps/examples /opt/tomcat/base/webapps/host-manager
sudo systemctl restart tomcat
sleep 10
for p in docs/ examples/ host-manager/html requests/; do curl -sk -o /dev/null -w "/$p %{http_code}\n" https://localhost/$p; done
```

**Expected:** `/docs/ 404`, `/examples/ 404`, `/host-manager/html 403`, `/requests/ 200`.

**Why it matters.** The examples are real programs written to show features, not to be safe. Every default application is something to patch and something to attack. The copies in `home` are untouched; only this installation stops serving them.

## Exercise 6: The Manager, for you only

`Exercise 6 of 6` ●●●●●●

> **Predict first.** From the network, through the proxy, with the *right* password: does the Manager open?

```bash
curl -sk -o /dev/null -w 'through the proxy: %{http_code}\n' -u "deployer:$(cat ~/deployer.pass)" https://localhost/manager/text/list
curl -s  -o /dev/null -w 'on the server itself: %{http_code}\n' -u "deployer:$(cat ~/deployer.pass)" http://127.0.0.1:8080/manager/text/list
```

**Expected:** `through the proxy: 403`, `on the server itself: 200`. Even the right password does not open the Manager from the network. You deploy from a shell on the server, as you did in module 02.

Keep the new configuration:

```bash
sudo tar -czf /opt/tomcat/backup/conf-$(date +%F-%H%M)-with-proxy.tgz -C /opt/tomcat/base conf bin/setenv.sh
sudo chown tomcat:tomcat /opt/tomcat/backup/conf-*.tgz
```

### A habit: test before you reload

```mermaid
%%{init: {"flowchart": {"htmlLabels": false}, "themeVariables": {"fontFamily": "arial"}}}%%
flowchart LR
  E["edit the<br/>proxy's file"] --> T{"nginx -t"}
  T -->|"test failed"| K["nothing<br/>changes:<br/>the last good<br/>settings keep<br/>serving"]
  T -->|"successful"| R["systemctl<br/>reload nginx"]
  K --> E
  class K,R good
  class T today
  classDef today fill:#FEF3C7,stroke:#F59E0B,color:#1B1444
  classDef there fill:#E0E7FF,stroke:#4F46E5,color:#1B1444
  classDef later fill:#F8FAFC,stroke:#CBD5E1,color:#94A3B8,stroke-dasharray:4
  classDef bad fill:#FEE2E2,stroke:#DC2626,color:#1B1444
  classDef good fill:#DCFCE7,stroke:#16A34A,color:#1B1444
```

*In words: a change goes live only through the test. If the test fails, the proxy keeps running with its last good settings and nobody notices your mistake.*

A colleague edits the proxy's file and forgets a semicolon.

```bash
sudo sed -i 's|proxy_read_timeout 30s;|proxy_read_timeout 30s|' /etc/nginx/conf.d/portal.conf
sudo nginx -t 2>&1 | head -2 || true
curl -sk -o /dev/null -w 'the portal meanwhile: %{http_code}\n' https://localhost/requests/
```

**Expected:** `nginx: [emerg] ... in /etc/nginx/conf.d/portal.conf:` with a line number, `test failed`, and the portal still answers `200`. Nginx keeps running with the last good configuration until a reload succeeds. Had the colleague restarted without testing, the portal would be down.

<details><summary>Put it right</summary>

```bash
sudo sed -i 's|proxy_read_timeout 30s$|proxy_read_timeout 30s;|' /etc/nginx/conf.d/portal.conf
sudo nginx -t && sudo systemctl reload nginx
```

**Expected:** `test is successful`. `nginx -t && systemctl reload nginx` is the only way a change goes live.
</details>

## Ticket LF-107: what changed

|  | This morning | Now |
|---|---|---|
| Passwords on the network | in clear text, on port 8080 | HTTPS on 443; port 80 only redirects |
| Tomcat's own port | open to every address | this machine only |
| The session cookie | without `Secure` | `Secure; HttpOnly` |
| Default applications | served | `404` |
| The Manager | reachable by anyone with a password | refused through the proxy; you deploy from a shell on the server |

## Before you move on

Answer from memory first. Then open the answers.

1. `502` from Nginx, and Tomcat answers `200` when asked directly. Name the wrong fix, and say why it is wrong.
2. Why does the session cookie carry `Secure` only after the valve is added?
3. What happens to the running portal when `nginx -t` fails?

<details><summary>Answers</summary>

1. `setenforce 0`. It makes the 502 go away by switching off every other protection of the server too. The right fix is the one SELinux switch that lets the web server open network connections.
2. Before it, Tomcat believed every request came over plain HTTP from 127.0.0.1. The valve reads the proxy's headers, so Tomcat knows the browser's connection is HTTPS.
3. Nothing. Nginx keeps serving with the last good settings until a reload succeeds.

</details>

## Check your work

```bash
lab check m07
```

**Expected:** `PASS  module 07: every check passed`.

## Clean-up
Nothing to remove.

## Troubleshooting
| Symptom | Cause | Fix |
|---|---|---|
| `502` through the proxy, Tomcat answers on 8080 | SELinux does not let Nginx connect | `sudo setsebool -P httpd_can_network_connect 1` |
| `502` and Tomcat does not answer on 8080 | Tomcat is down | `systemctl status tomcat` |
| `http://localhost/requests/` answers `404`, no redirect | your server block has no `listen [::]:80;`, so `localhost` over IPv6 reached Nginx's stock server | add both `listen` lines for each port (Exercise 2) |
| `nginx: [emerg] cannot load certificate key` | the key's path or name is wrong | `sudo ls -l /etc/nginx/tls` |
| the cookie has no `Secure` after Exercise 4 | the valve is not inside `<Host>`, or Tomcat was not restarted | `sudo grep -n RemoteIpValve /opt/tomcat/base/conf/server.xml` |
| Tomcat does not start after the edit | `server.xml` is not well-formed | restore the "before-proxy" backup (module 01, Exercise 6) |
| `lab check m01` now fails on the backup line | the newest backup must match the running configuration | take the "with-proxy" backup of Exercise 6 |

---

[← Module 06](../m06/README.md) · [All modules](../README.md) · [Module 08 →](../m08/README.md)
