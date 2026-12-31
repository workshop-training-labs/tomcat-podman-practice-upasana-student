# Tomcat with Podman

Lab guides for the 5-day course: 23 modules, done in order on your own lab VM.

On the lab VM the same guides are in `/opt/lab/guide`: type `lab guide m01` in a terminal to open Module 1, and `lab check m01` to see which steps of it are done.

## Day 1

| Module | Ticket | Done when |
|---|---|---|
| [Module 01: Install Tomcat the supported way](m01/README.md) | LF-101 | Tomcat runs as a non-root service and you have restored its configuration from a backup (Exercise 6). |
| [Module 02: Deploy the application, and go back a version](m02/README.md) | LF-102 | the Manager lists the version you expect as running, after a roll-back (Exercise 5). |
| [Module 03: Connect Tomcat to the database](m03/README.md) | LF-103 | the portal is deployed with its connection pool `jdbc/PortalDB`, and you have read three different connection failures (Exercises 3 and 5). |
| [Module 04: Guided lab: one request, kept safe](m04/README.md) | LF-104 | the request you submitted is still there after a restart of Tomcat (Exercise 4). |

## Day 2

| Module | Ticket | Done when |
|---|---|---|
| [Module 05: Sign-ins and roles from the company directory](m05/README.md) | LF-105 | an employee, a manager and a person without a role each get the right answer, and a new colleague you added can sign in (Exercises 4 and 5). |
| [Module 06: Approvals that are not lost: the message broker](m06/README.md) | LF-106 | an approval has travelled through the queue and the payroll worker has written its notification (Exercise 6). |
| [Module 07: HTTPS in front, and less to attack](m07/README.md) | LF-107 | HTTP is redirected to HTTPS, the security headers are there, the default applications are gone, and the Manager is refused through the proxy (Exercises 3 to 6). |
| [Module 08: Guided lab: the whole path, secured](m08/README.md) | LF-108 | one request is approved and delivered to payroll, one is rejected, nothing is left waiting, and you have seen and ended a directory outage (Exercises 2 to 5). |

## Day 3

| Module | Ticket | Done when |
|---|---|---|
| [Module 09: Monday at nine: watch, measure, tune](m09/README.md) | LF-109 | a measured run before and after exists, and the change you made is in the configuration (Exercises 4 to 6). |
| [Module 10: A second node, and people stay signed in](m10/README.md) | LF-110 | a signed-in person keeps working when their node is stopped (Exercise 6). |
| [Module 11: The portal as an image](m11/README.md) | LF-111 | the image `localhost/portal:1.0` exists, built from a file anyone can read, and a container from it runs without root (Exercises 4 to 6). |
| [Module 12: Guided lab: a node stops while people work](m12/README.md) | LF-112 | a load test ran through the stop of a node, a signed-in person stayed signed in, and the image is tagged and archived (Exercises 2 to 5). |

## Day 4

| Module | Ticket | Done when |
|---|---|---|
| [Module 13: Containers that find each other, and data that stays](m13/README.md) | LF-113 | containers reach each other by name on a network of yours, and the directory's data survives the replacement of its container (Exercises 1 and 4). |
| [Module 14: The portal as a stack of containers](m14/README.md) | LF-114 | two portal containers and a proxy run on your network, only the proxy publishes a port, and no password is in any file of the stack (Exercises 3 to 6). |
| [Module 15: A container that can do less](m15/README.md) | LF-115 | both nodes run without root, without capabilities, with a read-only file system and limits, each reports its own health, and the image has been scanned (Exercises 1 to 5). |
| [Module 16: Guided lab: the switch](m16/README.md) | LF-116 | the old processes are stopped, people work on the containers over `https://localhost/`, a bad release has been rolled back, and a checkpoint of the stack is saved (Exercises 1 to 5). |

## Day 5

| Module | Ticket | Done when |
|---|---|---|
| [Module 17: Is everything from yesterday up?](m17/README.md) | LF-117 | all containers and what they depend on are up, and your smoke test passes (Exercises 1 and 2). |
| [Module 18: The database, and the wrong one](m18/README.md) | LF-118 | the endpoint is right again and a new request is in the database (Exercises 2 and 3). |
| [Module 19: Who may open what](m19/README.md) | LF-119 | the access tests give the expected answers, the groups are as they were this morning, and the request is approved (Exercises 1 to 3). |
| [Module 20: The broker was restarted at lunch](m20/README.md) | LF-120 | the queue is empty, no event is left waiting, and each approval has exactly one notification (Exercise 4). |
| [Module 21: One change, one node at a time](m21/README.md) | LF-121 | both nodes run with the change, a session survived the roll-out and the stop of a node, and the way back is written down (Exercises 1 to 4). |
| [Module 22: Faster than Thursday, or not?](m22/README.md) | LF-122 | results from before and after exist, and the running configuration is the one you chose (Exercises 1 to 3). |
| [Module 23: One request, start to end. Then it is yours.](m23/README.md) | LF-123 | the new request has its notification, the rejected one has no event, the evidence files exist, and the hand-over is signed (Exercises 1 to 4). |

## Working through a module

Each module opens with a ticket: what someone at the company needs, and when it counts as done. Do the exercises in order and by hand; the check tells you what is still open.

**Copying commands.** Copy them from this guide in a browser (each block has a copy button) or from the guide inside the lab VM (`lab guide m01`, or the Course guides icon on its desktop). Do not copy from a downloaded file on your own computer: pasted from a file on Windows, a command that runs over several lines arrives as separate commands, and a block that writes a file can arrive with empty lines in it.
