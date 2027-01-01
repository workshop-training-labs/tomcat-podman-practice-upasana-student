# Module 05: Sign-ins and roles from the company directory

> **Ticket LF-105** · from: the security officer
> "Logins in a file are an audit finding. The portal must ask the company directory, and a person without a role gets nothing."
> **Done when:** an employee, a manager and a person without a role each get the right answer, and a new colleague you added can sign in (Exercises 4 and 5).

**Time:** 2 hours · **Day 2, session 1**

## Where you are

The whole portal as it will stand at the end of the week. **Amber** is what you work on in this module, blue is there already, grey comes later.

```mermaid
%%{init: {"flowchart": {"htmlLabels": false}, "themeVariables": {"fontFamily": "arial"}}}%%
flowchart LR
  B([Browser])
  PX["Nginx<br/>proxy"]
  T1["Tomcat<br/>+ the portal"]
  T2["Tomcat<br/>node 2"]
  LDAP[("directory<br/>(LDAP)<br/>people<br/>and roles")]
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
  class T1,DB there
  class B,PX,T2,MQ,W later
  classDef today fill:#FEF3C7,stroke:#F59E0B,color:#1B1444
  classDef there fill:#E0E7FF,stroke:#4F46E5,color:#1B1444
  classDef later fill:#F8FAFC,stroke:#CBD5E1,color:#94A3B8,stroke-dasharray:4
  classDef bad fill:#FEE2E2,stroke:#DC2626,color:#1B1444
  classDef good fill:#DCFCE7,stroke:#16A34A,color:#1B1444
```

*In words: today is about the line between Tomcat and the directory: what Tomcat asks, with which account, and what the directory answers.*


## Your route

```mermaid
%%{init: {"flowchart": {"htmlLabels": false}, "themeVariables": {"fontFamily": "arial"}}}%%
flowchart LR
  E1["1 · Read<br/>the directory<br/>as Tomcat does"] --> E2["2 · A sign-in<br/>is a bind"] --> E3["3 · What<br/>each realm<br/>setting asks"] --> E4["4 · A new<br/>colleague<br/>joins"] --> E5["5 · Three<br/>people,<br/>three answers"]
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
- Read the directory the way Tomcat does: search for people and groups, and test a sign-in (a "bind").
- Understand each setting of Tomcat's `JNDIRealm` and what it asks the directory.
- Add a person from an LDIF file (the directory's text format) and give them a role through a group.
- See how roles from the directory open and close the portal's pages.

## Starting state
Day 1 is done; the LDAP server runs.

```bash
lab check m04 | tail -1
lab status | sed -n 2p
```

**Expected:** `PASS  module 04: every check passed` and `running      LDAP server (port 1389)`.

## Exercise 1: Read the directory as Tomcat does

`Exercise 1 of 5` ●○○○○

Tomcat does not search as an administrator. It has its own account, `portal-reader`, which may read and nothing else.

```bash
READER_PW=$(lab passwords | awk '$1=="portal-reader"{print $2}')
R="-x -LLL -H ldap://127.0.0.1:1389 -D cn=portal-reader,dc=lab,dc=example"
ldapsearch $R -y <(printf '%s' "$READER_PW") -b ou=people,dc=lab,dc=example uid cn
ldapsearch $R -y <(printf '%s' "$READER_PW") -b ou=groups,dc=lab,dc=example cn uniqueMember
```

**Expected:** four people (`alice`, `bob`, `charlie`, `guest`) and two groups: `EMPLOYEE` with alice, bob and charlie, `MANAGER` with bob. `guest` is in no group.

**Why it matters.** `-y` reads the password from a file (here a temporary one that exists only for this command), so it is not in the process list. The reader account is what an intruder gets if they read Tomcat's settings: a list of names, no password hashes, no right to change anything.

## Exercise 2: A sign-in is a "bind"

`Exercise 2 of 5` ●●○○○

> **Predict first.** To check alice's password, does Tomcat read her password out of the directory and compare it?

```bash
ALICE_PW=$(lab passwords | awk '$1=="alice"{print $2}')
A="-x -H ldap://127.0.0.1:1389 -D uid=alice,ou=people,dc=lab,dc=example"
ldapwhoami $A -y <(printf '%s' "$ALICE_PW")
ldapwhoami $A -w not-her-password || true
ldapsearch $A -LLL -y <(printf '%s' "$ALICE_PW") -b uid=alice,ou=people,dc=lab,dc=example cn
ldapsearch $A -LLL -y <(printf '%s' "$ALICE_PW") -b uid=bob,ou=people,dc=lab,dc=example cn || true
```

**Expected:** `dn:uid=alice,ou=people,dc=lab,dc=example`; then `ldap_bind: Invalid credentials (49)`; then her own entry with `cn: Alice Employee`; then `No such object (32)` for bob.

**Why it matters.** Tomcat never reads a password out of the directory. It tries to bind as the person with what they typed, and the directory answers yes or no. The directory's own rules decide what alice may see: only herself. For her, bob's entry does not exist; the directory does not even say "not allowed".

```mermaid
%%{init: {"flowchart": {"htmlLabels": false}, "themeVariables": {"fontFamily": "arial"}}}%%
sequenceDiagram
  actor alice
  participant T as Tomcat (the realm)
  participant D as the directory
  alice->>T: name and password
  T->>D: as portal-reader: where is uid=alice?
  D-->>T: her entry's name (the DN)
  T->>D: bind as that DN with what she typed
  D-->>T: yes, or "Invalid credentials (49)"
  T->>D: which groups list her as a member?
  D-->>T: EMPLOYEE
  T-->>alice: signed in, with the role EMPLOYEE
```

*In words: three questions to the directory. Where is this person? Does the directory accept this password for them? Which groups are they in? Tomcat never sees a stored password.*


## Exercise 3: What each realm setting asks

`Exercise 3 of 5` ●●●○○

```bash
sudo sed -n '/<Realm/,/\/>/p' /opt/tomcat/base/conf/Catalina/localhost/requests.xml | sed 's/assword="[^"]*"/assword="(hidden)"/'
```

| Setting | Value | What Tomcat does with it |
|---|---|---|
| `connectionURL` | `ldap://127.0.0.1:1389` | where the directory is |
| `connectionName`, `connectionPassword` | `cn=portal-reader,...` | the account for searching (Exercise 1) |
| `userPattern` | `uid={0},ou=people,dc=lab,dc=example` | builds the person's name from what they typed, then binds as them (Exercise 2) |
| `roleBase` | `ou=groups,dc=lab,dc=example` | where groups are |
| `roleSearch` | `(uniqueMember={0})` | "which groups list this person?" `{0}` is the person's full name |
| `roleName` | `cn` | the group's `cn` is the role: `EMPLOYEE`, `MANAGER` |

The two role names are exactly the ones you found in the WAR's `web.xml` in module 02. That is the whole link between the directory and the application.

## Exercise 4: A new colleague joins

`Exercise 4 of 5` ●●●●○

Dana starts in the Pune depot today. Write her entry as LDIF and add it as the directory's administrator.

```bash
ADMIN_PW=$(lab passwords | awk '$1=="admin"{print $2}')
M="-x -H ldap://127.0.0.1:1389 -D cn=admin,dc=lab,dc=example"
cat > ~/dana.ldif <<'LDIF'
dn: uid=dana,ou=people,dc=lab,dc=example
objectClass: inetOrgPerson
uid: dana
cn: Dana Depot
sn: Depot
LDIF
sed -i '/^$/d' ~/dana.ldif
ldapadd $M -y <(printf '%s' "$ADMIN_PW") -f ~/dana.ldif
(umask 077; openssl rand -base64 12 | tr -d '\n' > ~/dana.pass)
ldappasswd $M -y <(printf '%s' "$ADMIN_PW") -T ~/dana.pass uid=dana,ou=people,dc=lab,dc=example
ldapwhoami -x -H ldap://127.0.0.1:1389 -D uid=dana,ou=people,dc=lab,dc=example -y ~/dana.pass
```

**Expected:** `adding new entry "uid=dana,ou=people,dc=lab,dc=example"`, then `dn:uid=dana,...`: she can bind.

The password file must not end with a line break (`tr -d '\n'` above): the LDAP tools take the whole file as the password, and nobody can type a line break into a sign-in page.

> **Predict first.** Dana can bind, and she is in no group yet. What will the portal show her: the sign-in page again, "Access denied", or "My requests"?

In Firefox, sign in to the portal as `dana`. Show her password on a line of its own:

```bash
cat ~/dana.pass; echo
```

The `echo` matters: the file has no line break at its end, so without it the shell's prompt would follow the password on the same line and be easy to copy along with it. If another person is still signed in to the portal in this Firefox window, sign out first (or use a private window).

**Expected:** the sign-in is accepted, and the portal answers `403`, "Access denied". Dana is a known person without a role.

Give her the role by adding her to the group:

```bash
cat > ~/dana-employee.ldif <<'LDIF'
dn: cn=EMPLOYEE,ou=groups,dc=lab,dc=example
changetype: modify
add: uniqueMember
uniqueMember: uid=dana,ou=people,dc=lab,dc=example
LDIF
sed -i '/^$/d' ~/dana-employee.ldif
ldapmodify $M -y <(printf '%s' "$ADMIN_PW") -f ~/dana-employee.ldif
```

**Expected:** `modifying entry "cn=EMPLOYEE,..."`. Sign out and in again in Firefox: Dana sees "My requests". Nothing was changed in Tomcat and nothing was restarted.

**Why it matters.** People and roles are managed in one place, by the people whose job it is. The server only asks.

## Exercise 5: Three people, three answers

`Exercise 5 of 5` ●●●●●

```mermaid
%%{init: {"flowchart": {"htmlLabels": false}, "themeVariables": {"fontFamily": "arial"}}}%%
flowchart LR
  P(["a person asks<br/>for a page"]) --> Q1{"Does the<br/>directory<br/>accept the<br/>sign-in?"}
  Q1 -->|no| R1["back to the<br/>sign-in page"]
  Q1 -->|yes| Q2{"Do they<br/>hold a role<br/>this page<br/>asks for?"}
  Q2 -->|no| R2["403 · Access<br/>denied"]
  Q2 -->|yes| R3["the page"]
  class R1,R2 bad
  class R3 good
  classDef today fill:#FEF3C7,stroke:#F59E0B,color:#1B1444
  classDef there fill:#E0E7FF,stroke:#4F46E5,color:#1B1444
  classDef later fill:#F8FAFC,stroke:#CBD5E1,color:#94A3B8,stroke-dasharray:4
  classDef bad fill:#FEE2E2,stroke:#DC2626,color:#1B1444
  classDef good fill:#DCFCE7,stroke:#16A34A,color:#1B1444
```

*In words: two gates. The directory decides whether you are who you say. The role decides whether this page is for you. A known person without the role gets 403.*


In Firefox, try each of these, signing out in between:

| Sign in as | Open | Expected |
|---|---|---|
| `alice` | Manage requests | Access denied (403): she is an employee, not a manager |
| `bob` | Manage requests | the manager's page |
| `guest` | Sign in to the portal | Access denied (403): no role at all |


### Break-fix challenge
After a "clean-up" of the settings, everyone can still sign in, and everyone gets "Access denied", even bob.

> **Predict first.** Look at the two gates in the diagram above. Which gate still works, and which one fails for everybody?

```bash
sudo sed -i 's|roleSearch="(uniqueMember={0})"|roleSearch="(member={0})"|' /opt/tomcat/base/conf/Catalina/localhost/requests.xml
sudo systemctl restart tomcat
sleep 10
```

**Expected:** `403` for both. The password check still works. What does Tomcat ask the directory now, and what does the directory answer? Try the question yourself with `ldapsearch` before you open the fix.

**The case file.** Fill in the last line before you open the fix.

| | What you have |
|---|---|
| **The symptom** | everyone can sign in, and everyone gets `403`, even bob |
| **What works** | the password check (the bind) |
| **What changed** | a "clean-up" of the realm's settings |
| **How to test your suspect** | ask the directory Tomcat's own question with `ldapsearch` |
| **Your suspect** | ................................................ |

<details><summary>The fix</summary>

```bash
ldapsearch $R -y <(printf '%s' "$READER_PW") -b ou=groups,dc=lab,dc=example '(member=uid=bob,ou=people,dc=lab,dc=example)' cn | grep -c '^cn:' || true
ldapsearch $R -y <(printf '%s' "$READER_PW") -b ou=groups,dc=lab,dc=example '(uniqueMember=uid=bob,ou=people,dc=lab,dc=example)' cn | grep '^cn:'
sudo sed -i 's|roleSearch="(member={0})"|roleSearch="(uniqueMember={0})"|' /opt/tomcat/base/conf/Catalina/localhost/requests.xml
sudo systemctl restart tomcat
sleep 10
```

**Expected:** `0` groups for `member`, then `cn: EMPLOYEE` and `cn: MANAGER` for `uniqueMember`, and bob is back on the manager's page. This directory's groups are of the kind `groupOfUniqueNames`, whose member attribute is `uniqueMember`. Other directories use `member`. A sign-in that works with roles that are empty is almost always this search.
</details>

## Ticket LF-105: what changed

|  | Before | Now |
|---|---|---|
| Where logins are checked | a file on the server (an audit finding) | the company directory, asked through an account that may only read |
| A person without a role | nobody had checked | is known, and gets `403` |
| A new colleague | an edit on the server and a restart | one LDIF entry and one group; nothing restarted |

## Before you move on

Answer from memory first. Then open the answers.

1. Does Tomcat ever read a person's password from the directory?
2. Dana could sign in and still got "Access denied". What was missing?
3. Everyone signs in and everyone gets `403`. Where do you look first?

<details><summary>Answers</summary>

1. No. It tries to bind as the person with what they typed; the directory answers yes or no.
2. A role. She was in no group until you added her to `EMPLOYEE`.
3. At the role search: which attribute the realm asks for. This directory's groups use `uniqueMember`, not `member`.

</details>

## Check your work

```bash
lab check m05
```

**Expected:** `PASS  module 05: every check passed`.

## Clean-up

```bash
rm -f ~/dana.ldif ~/dana-employee.ldif
```

Dana stays in the directory. (`lab ldap reset` would bring back the original four people; do not run it now.)

## Troubleshooting
| Symptom | Cause | Fix |
|---|---|---|
| `ldap_sasl_bind(SIMPLE): Can't contact LDAP server (-1)` | the LDAP server is not running | `lab ldap start` |
| `ldap_result: Can't contact LDAP server (-1)` although it runs | you wrote `localhost`: that is tried over IPv6 first, and the container's port answers on IPv4 only | use `127.0.0.1`, as Tomcat's settings do |
| `ldap_bind: Invalid credentials (49)` as admin or reader | wrong password or wrong `-D` name | `lab passwords`; the names are in Exercise 1 and 4 |
| Dana binds with `ldapwhoami -y ~/dana.pass` but cannot sign in to the portal | her password file ended with a line break, which became part of the password | set it again from a file without one (Exercise 4) |
| `ldap_add: Already exists (68)` | Dana was added before | nothing; go on |
| `ldap_modify: Type or value exists (20)` | Dana is in the group already | nothing; go on |
| everyone signs in and gets 403 | the role search finds no group | the break-fix above |

---

[← Module 04](../m04/README.md) · [All modules](../README.md) · [Module 06 →](../m06/README.md)
