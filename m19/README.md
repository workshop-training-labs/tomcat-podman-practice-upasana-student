# Module 19: Who may open what

> **Ticket LF-119** · from: the security officer
> "Show me that people see only what is theirs. Then give somebody a role, take it away again, and show me that it is gone."
> **Done when:** the access tests give the expected answers, the groups are as they were this morning, and the request is approved (Exercises 1 to 3).

**Time:** 1.25 hours · **Day 5, session 3**

## Objectives
- Test access as four different people, and keep the result as evidence.
- Change a role in the directory and restore it, with proof that the directory is unchanged.
- Know when a role change reaches a person who is already signed in.

## Starting state

```bash
lab check m18 | tail -1
~/handover/smoke.sh | tail -1
```

**Expected:** `PASS  module 18: every check passed` and `PASS  smoke test, ...`.

## Exercise 1: Four people, three pages

Two small functions, so that each person keeps their own session:

```bash
B=https://localhost/requests
signin() { J=~/handover/.jar-$1; rm -f $J; curl -sk -c $J -b $J -o /dev/null $B/portal/home
  lab passwords | awk -v u=$1 '$1==u{printf "%s",$2}' | curl -sk -c $J -b $J -o /dev/null -w "$1 signs in: %{http_code}\n" --data-urlencode j_username=$1 --data-urlencode j_password@- $B/j_security_check; }
page() { curl -sk -c ~/handover/.jar-$1 -b ~/handover/.jar-$1 -o /dev/null -w "$1 opens $2: %{http_code}\n" $B/$2; }
{ for u in alice bob charlie guest; do signin $u; page $u portal/home; page $u manage/home; done
  echo "alice sees charlie's request Dock light: $(curl -sk -b ~/handover/.jar-alice $B/portal/home | grep -c 'Dock light' || true) time(s)"
  echo "charlie sees his request Dock light: $(curl -sk -b ~/handover/.jar-charlie $B/portal/home | grep -c 'Dock light' || true) time(s)"
} | tee ~/handover/03-roles.txt
```

**Expected:**

| Person | signs in | `portal/home` | `manage/home` | why |
|---|---|---|---|---|
| alice | 302 | 200 | 403 | EMPLOYEE |
| bob | 302 | 200 | 200 | EMPLOYEE and MANAGER |
| charlie | 302 | 200 | 403 | EMPLOYEE |
| guest | 302 | 403 | 403 | a right password, and no group |

and alice sees `Dock light` `0` times, charlie at least once. `guest` is the instructive line: signing in and being allowed are two different questions, and `403` is the answer to the second.

## Exercise 2: Give a role, take it away

Write down the groups as they are, then make `charlie` a manager.

```bash
R="-x -H ldap://127.0.0.1:1389 -D cn=portal-reader,dc=lab,dc=example"; READER_PW=$(lab passwords | awk '$1=="portal-reader"{print $2}')
M="-x -H ldap://127.0.0.1:1389 -D cn=admin,dc=lab,dc=example"; ADMIN_PW=$(lab passwords | awk '$1=="admin"{print $2}')
groups() { ldapsearch $R -y <(printf '%s' "$READER_PW") -b ou=groups,dc=lab,dc=example -LLL cn uniqueMember | grep -v '^$' | sort; }
groups > ~/handover/.groups-before; grep -c uniqueMember ~/handover/.groups-before
role() { printf 'dn: cn=MANAGER,ou=groups,dc=lab,dc=example\nchangetype: modify\n%s: uniqueMember\nuniqueMember: uid=charlie,ou=people,dc=lab,dc=example\n' $1 | ldapmodify $M -y <(printf '%s' "$ADMIN_PW") | grep -c modifying; }
signin charlie; page charlie manage/home
role add
page charlie manage/home
```

**Expected:** the number of memberships (5 with Dana from module 05); `charlie signs in: 302`, `403`; `1` (the group was modified); and then, although charlie *is* a manager now: `charlie opens manage/home: 403`.

Tomcat asks the directory for a person's groups once, at sign-in, and keeps the answer in the session. Charlie signs in again:

```bash
signin charlie; page charlie manage/home
```

**Expected:** `302`, and now `200`.

### Break-fix challenge
The test is over. Take the role away, and prove to the security officer that it is gone.

```bash
role delete
groups | diff - ~/handover/.groups-before && echo "the groups are as before"
page charlie manage/home
```

**Expected:** `1`, `the groups are as before`, and `charlie opens manage/home: 200`. The directory is restored, the proof is on the screen, and charlie can still approve requests. What do you tell the security officer? Think before you open the fix.

<details><summary>The fix</summary>

The same rule, from the other side: the session still carries the groups of its sign-in. Removing a person from a group stops their *next* sign-in, not their current one.

```bash
unzip -p /opt/lab/kit/prebuilt/requests-cluster.war WEB-INF/web.xml | grep -o '<session-timeout>[0-9]*'
signin charlie; page charlie manage/home
```

**Expected:** `<session-timeout>20`: the application ends a session after 20 minutes without activity. And after a new sign-in: `charlie opens manage/home: 403`.

What you tell the security officer, truthfully:
- A role that is taken away is gone at the person's next sign-in, at the latest when the session ends: after 20 minutes without activity, or at sign-out. A person who keeps clicking keeps the role.
- Restarting a node does **not** end it: the other node holds a copy of the session. That is what you built the cluster for.
- This stack has no tool yet to end one person's session at once. If the company needs that (a dismissed employee), it is a requirement for the developers or for a session tool, and it goes on your hand-over list as an open point.

```bash
{ echo; echo "Role test, $(date '+%F %H:%M'): charlie was a member of MANAGER and is not any more."; groups | diff - ~/handover/.groups-before >/dev/null && echo "The groups equal the state before the test."
  page charlie manage/home
  echo "OPEN POINT: a removed role stays in a session that is already signed in, until sign-out or the session timeout. No tool to end one session at once."; } | tee -a ~/handover/03-roles.txt
```

**Expected:** the four lines, with `charlie opens manage/home: 403`.
</details>

## Exercise 3: The request of this morning

`Dock light` is still waiting for a decision. In Firefox, as `bob`: **Manage requests**, approve `Dock light`. Do not publish: payroll's ticket is next.

**Expected:** `Decision saved.`

## Check your work

```bash
rm -f ~/handover/.jar-*
lab check m19
```

**Expected:** `PASS  module 19: every check passed`. (The first line removes the saved sessions: a session file is as good as a password while the session lives.)

## Clean-up
Done above.

## Troubleshooting
| Symptom | Cause | Fix |
|---|---|---|
| every `signs in` answers `200` | the directory is not running | `lab ldap start` |
| `ldap_modify: Type or value exists (20)` | charlie is already in the group | go on; or `role delete` first |
| `ldap_modify: No such attribute (16)` | charlie is not in the group | nothing to take away |
| `diff` shows a difference after the test | a role was added twice or to another group | `groups`; compare with `~/handover/.groups-before` |
