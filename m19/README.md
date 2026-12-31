# Module 19: Who may open what

> **Ticket LF-119** · from: the security officer
> "Show me that people see only what is theirs. Then give somebody a role, take it away again, and show me that it is gone."
> **Done when:** the access tests give the expected answers, the groups are as they were this morning, and the request is approved (Exercises 1 to 3).

**Time:** 1.25 hours · **Day 5, session 3**

## Where you are

The whole portal as it will stand at the end of the week. **Amber** is what you work on in this module, blue is there already, grey comes later.

```mermaid
%%{init: {"flowchart": {"htmlLabels": false}, "themeVariables": {"fontFamily": "arial"}}}%%
flowchart LR
  B([Browser])
  PX["portal-proxy<br/>container"]
  T1["portal1<br/>container"]
  T2["portal2<br/>container"]
  LDAP[("portal-ldap<br/>directory")]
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
  class LDAP,T1,T2 today
  class PX,DB,MQ,W there
  class B later
  classDef today fill:#FEF3C7,stroke:#F59E0B,color:#1B1444
  classDef there fill:#E0E7FF,stroke:#4F46E5,color:#1B1444
  classDef later fill:#F8FAFC,stroke:#CBD5E1,color:#94A3B8,stroke-dasharray:4
  classDef bad fill:#FEE2E2,stroke:#DC2626,color:#1B1444
  classDef good fill:#DCFCE7,stroke:#16A34A,color:#1B1444
```

*In words: today is about the line from the nodes to the directory: who may see what, and what happens to a person who is signed in when their groups change.*


## Your route

```mermaid
%%{init: {"flowchart": {"htmlLabels": false}, "themeVariables": {"fontFamily": "arial"}}}%%
flowchart LR
  E1["1 · Four people,<br/>three pages"] --> E2["2 · Give a role,<br/>take it away"] --> E3["3 · The<br/>request of<br/>this morning"]
  class E1,E3 there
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

`Exercise 1 of 3` ●○○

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

`Exercise 2 of 3` ●●○

> **Predict first.** Charlie is signed in. You make him a manager in the directory, and he opens the manager's page at once. What does he get?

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


```mermaid
%%{init: {"flowchart": {"htmlLabels": false}, "themeVariables": {"fontFamily": "arial"}}}%%
sequenceDiagram
  actor charlie
  participant T as a node (Tomcat)
  participant D as the directory
  charlie->>T: sign in
  T->>D: which groups?
  D-->>T: EMPLOYEE
  Note over T: the session keeps this answer
  Note over D: you add charlie to MANAGER
  charlie->>T: open the manager's page
  T-->>charlie: 403 (the session still says EMPLOYEE)
  charlie->>T: sign in again
  T->>D: which groups?
  D-->>T: EMPLOYEE, MANAGER
  charlie->>T: open the manager's page
  T-->>charlie: 200
```

*In words: Tomcat asks the directory for a person's groups once, at sign-in, and the session keeps the answer. A change in the directory reaches a person at their next sign-in.*


### Break-fix challenge
The test is over. Take the role away, and prove to the security officer that it is gone.

> **Predict first.** You will remove charlie from the group, and the directory will be exactly as it was this morning. Charlie is still signed in. Can he still approve requests?

```bash
role delete
groups | diff - ~/handover/.groups-before && echo "the groups are as before"
page charlie manage/home
```

**Expected:** `1`, `the groups are as before`, and `charlie opens manage/home: 200`. The directory is restored, the proof is on the screen, and charlie can still approve requests. What do you tell the security officer? Think before you open the fix.

**The case file.** Fill in the last line before you open the fix.

| | What you have |
|---|---|
| **The symptom** | the directory is as before, and charlie still opens the manager's page: `200` |
| **What you saw in this exercise** | the groups are read once, at sign-in |
| **The question** | what do you tell the security officer, truthfully? |
| **And** | what ends it, and when at the latest? |
| **Your suspect** | ................................................ |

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

`Exercise 3 of 3` ●●●

`Dock light` is still waiting for a decision. In Firefox, as `bob`: **Manage requests**, approve `Dock light`. Do not publish: payroll's ticket is next.

**Expected:** `Decision saved.`

## Ticket LF-119: what you showed

| The security officer asked | You showed |
|---|---|
| "people see only what is theirs" | four people, three pages, the expected answers; alice does not see charlie's request |
| "give somebody a role" | charlie in `MANAGER`: it counted from his next sign-in |
| "take it away again" | the groups are as they were this morning |
| "show me that it is gone" | `403` after a new sign-in, and the honest sentence: taking a role away stops the *next* sign-in, not the current session |

## Before you move on

Answer from memory first. Then open the answers.

1. `guest` signs in and gets `403`. Which two questions were asked, and which one failed?
2. You remove a person from a group. When does it take effect?
3. Why were the saved session files removed at the end?

<details><summary>Answers</summary>

1. "Are you who you say?" passed. "May you see this page?" failed: `403` is the answer to the second.
2. At their next sign-in. A session keeps the groups of its sign-in until it ends.
3. A session file is as good as a password while the session lives.

</details>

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

---

[← Module 18](../m18/README.md) · [All modules](../README.md) · [Module 20 →](../m20/README.md)
