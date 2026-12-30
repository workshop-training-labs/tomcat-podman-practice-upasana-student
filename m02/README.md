# Module 02: Deploy the application, and go back a version

> **Ticket LF-102** · from: the security officer
> "One shared password deploys everything today. Give deployment its own account, and show me you can go back a version."
> **Done when:** the Manager lists the version you expect as running, after a roll-back (Exercise 5).

**Time:** 1.5 hours · **Day 1, session 2**

## Objectives
- Stage the supplier's WAR (the application as one archive file) and prove it is the file that was delivered.
- Look inside it without changing it: what it protects, and which roles it expects.
- Give deployment its own account with only the rights it needs.
- Deploy two versions side by side and roll back.

## Starting state
Tomcat from module 01 runs as a service.

```bash
lab check m01 | tail -1
```

**Expected:** `PASS  module 01: every check passed`.

## Exercise 1: Stage the delivery and prove it is unchanged

The supplier supports the application only as delivered. So the first habit is: copy it to a staging folder, and compare checksums.

```bash
sudo install -d -o tomcat -g tomcat -m 750 /opt/tomcat/staging
sudo install -o tomcat -g tomcat -m 640 /opt/lab/kit/prebuilt/requests.war /opt/tomcat/staging/requests.war
sha256sum /opt/lab/kit/prebuilt/requests.war | cut -d' ' -f1
sudo sha256sum /opt/tomcat/staging/requests.war | cut -d' ' -f1
```

**Expected:** the same value twice.

## Exercise 2: Look inside without changing it

```bash
mkdir -p ~/look && cd ~/look && unzip -q -o /opt/lab/kit/prebuilt/requests.war && ls
grep -o '<url-pattern>[^<]*' WEB-INF/web.xml
grep -o '<role-name>[^<]*' WEB-INF/web.xml | sort -u
grep -o '<auth-method>[^<]*' WEB-INF/web.xml
cd ~
```

**Expected:** the patterns `/portal/*` and `/manage/*`, the roles `EMPLOYEE` and `MANAGER`, and the method `FORM`.

**Why it matters.** `web.xml` is the application's contract with the server. It says: these addresses need a signed-in person with one of these roles. Who the people are, and where roles come from, is the server's job (module 05). You now know what to expect before anyone signs in.

## Exercise 3: A deployment account with only the rights it needs

The Manager is Tomcat's own application for deploying. Out of the box no account may use it. Tomcat has four Manager roles; a deployment script needs exactly one, `manager-script`.

Make a password and keep it in a file only you can read. It never appears on the screen or in your command history.

```bash
umask 077
openssl rand -base64 15 > ~/deployer.pass
sudo python3 - "$(cat ~/deployer.pass)" <<'PY'
import sys, re
p = "/opt/tomcat/base/conf/tomcat-users.xml"; s = open(p).read()
s = re.sub(r'\s*<role rolename="manager-script"/>\s*<user username="deployer"[^>]*/>', "", s)
s = s.replace("</tomcat-users>", '  <role rolename="manager-script"/>\n  <user username="deployer" password="%s" roles="manager-script"/>\n</tomcat-users>' % sys.argv[1])
open(p, "w").write(s)
PY
sudo systemctl restart tomcat
sleep 8
curl -s -u "deployer:$(cat ~/deployer.pass)" http://localhost:8080/manager/text/list
```

**Expected:** `OK - Listed applications for virtual host [localhost]` and five lines, one for each default application.

**Why it matters.** `manager-script` may use the text interface and nothing else. The browser pages need `manager-gui`. Tomcat's documentation says not to give one account both: a person signed in to the browser pages could then be tricked into running script commands.

## Exercise 4: Deploy version 001, then 002 beside it

```bash
D="deployer:$(cat ~/deployer.pass)"
sudo cat /opt/tomcat/staging/requests.war | curl -s -u "$D" -T - "http://localhost:8080/manager/text/deploy?path=/requests&version=001"
curl -s -u "$D" http://localhost:8080/manager/text/list | grep requests
curl -s -o /dev/null -w '%{http_code}\n' http://localhost:8080/requests/
```

**Expected:** `OK - Deployed application at context path [/requests##001]`, then `/requests:running:0:requests##001`, then `200`.

In Firefox, the bookmark **Portal (Tomcat, port 8080)** now shows the portal's first page. Signing in does not work yet: there is no directory to ask (module 04).

Now the "new release". For the exercise it is the same file with a new version number.

```bash
D="deployer:$(cat ~/deployer.pass)"
sudo cat /opt/tomcat/staging/requests.war | curl -s -u "$D" -T - "http://localhost:8080/manager/text/deploy?path=/requests&version=002"
curl -s -u "$D" http://localhost:8080/manager/text/list | grep requests
```

**Expected:** two lines, `requests##001` and `requests##002`, both `running`.

**Why it matters.** This is parallel deployment. A person already signed in stays on 001 until their session ends. Everyone new gets 002. Nobody is thrown out by a release.

## Exercise 5: Roll back

Version 002 "has a fault". Going back is one command, because 001 never stopped.

```bash
D="deployer:$(cat ~/deployer.pass)"
curl -s -u "$D" "http://localhost:8080/manager/text/undeploy?path=/requests&version=002"
curl -s -u "$D" http://localhost:8080/manager/text/list | grep requests
curl -s -o /dev/null -w '%{http_code}\n' http://localhost:8080/requests/
```

**Expected:** `OK - Undeployed application at context path [/requests##002]`, one line `requests##001`, and `200`.

### Break-fix challenge
A colleague gets an account to *look* at the Manager. They report: "My password is right, and I still cannot list the applications."

```bash
umask 077
openssl rand -base64 15 > ~/viewer.pass
sudo sed -i "s|</tomcat-users>|  <role rolename=\"manager-status\"/>\n  <user username=\"viewer\" password=\"$(cat ~/viewer.pass)\" roles=\"manager-status\"/>\n</tomcat-users>|" /opt/tomcat/base/conf/tomcat-users.xml
sudo systemctl restart tomcat
sleep 8
curl -s -o /dev/null -w '%{http_code}\n' -u "viewer:$(cat ~/viewer.pass)" http://localhost:8080/manager/text/list
curl -s -o /dev/null -w '%{http_code}\n' -u "viewer:wrong" http://localhost:8080/manager/text/list
```

**Expected:** `403`, then `401`. Which one is "wrong password", and which is "you are known, but not allowed"?

<details><summary>The answer</summary>

`401` is "I do not know you": the password is wrong. `403` is "I know you, and you may not do this": the account has `manager-status`, which only opens the status page. The colleague's password was right all along.

```bash
curl -s -o /dev/null -w '%{http_code}\n' -u "viewer:$(cat ~/viewer.pass)" http://localhost:8080/manager/status
```

**Expected:** `200`. The account does what it was made for, and no more.
</details>

## Check your work

```bash
lab check m02
```

**Expected:** `PASS  module 02: every check passed`.

## Clean-up

```bash
rm -rf ~/look
```

Version 001 stays deployed. Module 03 replaces it with the real deployment and its settings.

## Troubleshooting
| Symptom | Cause | Fix |
|---|---|---|
| `401` with the deployer account | the password in `tomcat-users.xml` is not the one in `~/deployer.pass`, or Tomcat was not restarted | repeat Exercise 3 |
| `403` on `/manager/text/...` | the account lacks `manager-script` | read the `roles=` of the user |
| `FAIL - Application already exists at path [/requests]` | this version is deployed already | list first; undeploy that version or use the next number |
| `403` from another machine, with the right account | the Manager only answers to this machine itself (`RemoteAddrValve` in its `context.xml`) | intended; module 07 comes back to it |
| the service does not come back after editing `tomcat-users.xml` | the file is not well-formed XML | `sudo journalctl -u tomcat -n 40` |
