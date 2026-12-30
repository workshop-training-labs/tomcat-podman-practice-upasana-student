# Module 05: Sign-ins and roles from the company directory

> **Ticket LF-105** · from: the security officer
> "Logins in a file are an audit finding. The portal must ask the company directory, and a person without a role gets nothing."
> **Done when:** an employee, a manager and a person without a role each get the right answer, and a new colleague you added can sign in (Exercises 4 and 5).

**Time:** 2 hours · **Day 2, session 1**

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

## Exercise 3: What each realm setting asks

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
ldapadd $M -y <(printf '%s' "$ADMIN_PW") -f ~/dana.ldif
umask 077; openssl rand -base64 12 | tr -d '\n' > ~/dana.pass
ldappasswd $M -y <(printf '%s' "$ADMIN_PW") -T ~/dana.pass uid=dana,ou=people,dc=lab,dc=example
ldapwhoami -x -H ldap://127.0.0.1:1389 -D uid=dana,ou=people,dc=lab,dc=example -y ~/dana.pass
```

**Expected:** `adding new entry "uid=dana,ou=people,dc=lab,dc=example"`, then `dn:uid=dana,...`: she can bind.

The password file must not end with a line break (`tr -d '\n'` above): the LDAP tools take the whole file as the password, and nobody can type a line break into a sign-in page.

In Firefox, sign in to the portal as `dana` with the password in `~/dana.pass` (`cat ~/dana.pass`).

**Expected:** the sign-in is accepted, and the portal answers `403`, "Access denied". Dana is a known person without a role.

Give her the role by adding her to the group:

```bash
cat > ~/dana-employee.ldif <<'LDIF'
dn: cn=EMPLOYEE,ou=groups,dc=lab,dc=example
changetype: modify
add: uniqueMember
uniqueMember: uid=dana,ou=people,dc=lab,dc=example
LDIF
ldapmodify $M -y <(printf '%s' "$ADMIN_PW") -f ~/dana-employee.ldif
```

**Expected:** `modifying entry "cn=EMPLOYEE,..."`. Sign out and in again in Firefox: Dana sees "My requests". Nothing was changed in Tomcat and nothing was restarted.

**Why it matters.** People and roles are managed in one place, by the people whose job it is. The server only asks.

## Exercise 5: Three people, three answers

In Firefox, try each of these, signing out in between:

| Sign in as | Open | Expected |
|---|---|---|
| `alice` | Manage requests | Access denied (403): she is an employee, not a manager |
| `bob` | Manage requests | the manager's page |
| `guest` | Sign in to the portal | Access denied (403): no role at all |


### Break-fix challenge
After a "clean-up" of the settings, everyone can still sign in, and everyone gets "Access denied", even bob.

```bash
sudo sed -i 's|roleSearch="(uniqueMember={0})"|roleSearch="(member={0})"|' /opt/tomcat/base/conf/Catalina/localhost/requests.xml
sudo systemctl restart tomcat
sleep 10
```

**Expected:** `403` for both. The password check still works. What does Tomcat ask the directory now, and what does the directory answer? Try the question yourself with `ldapsearch` before you open the fix.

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
