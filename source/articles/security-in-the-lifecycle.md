# Building security into every phase

**Covers:** security testing, vulnerability, security patch

## Working is not the same as safe {#overview}
A program can do everything its users ask and still let a stranger read their data. Nobody writes "let strangers in" as a requirement, so ordinary tests rarely notice. Security has to be asked about on purpose, and in every phase. The US standards body NIST makes this point in its Secure Software Development Framework: the usual lifecycle models say little about security, so teams need to add it to whichever model they use.

## vulnerability {#vulnerability}
Think of a house with a window that does not latch. Nothing has been stolen yet, but the weakness is there. In software, such a weakness is called a vulnerability. It may sit in your own code, in a setting, in a routine your staff follow, or in a library someone else wrote.

Most programs borrow a great deal of code. That saves months of work, but it also means a flaw in a borrowed part becomes your flaw. So keep a list of what you use, and watch for notices about those parts.

## security testing {#security-testing}
How do you find the loose window before a burglar does? You go around and push on every window. Security testing does this to software. Testers try to reach pages without signing in, open another person's record, enter hostile text into forms and check that secrets are not stored in plain view.

Some of this is automated. Tools scan code and borrowed libraries on every change. People still matter, because a tool does not know that one customer should never see another's invoice. Start early: a question asked during design costs far less than a fix after release.

## security patch {#security-patch}
Once a weakness is known, someone has to repair it. The change that does so is a security patch. It goes through the same review and testing as other changes, only faster. After release, confirm that users actually receive it, since a patch that is never installed protects nobody.

Then ask why the weakness got in. A missing check in one place often hints at the same gap elsewhere.

## A worked example {#example}
A clinic's booking site lets patients view appointments. Here is how security appears in each phase.

| Phase | What the team does |
|---|---|
| Requirements | Writes "a patient can see only their own appointments" |
| Design | Decides the server checks the signed-in user on every request |
| Build | Reviews code for that check, and scans borrowed libraries |
| Test | Signs in as one patient and tries to open another's booking |
| Deploy | Keeps passwords and keys out of the code |
| Maintain | A library notice arrives, and the team patches and releases within days |

Suppose the test step shows that changing a number in the address opens someone else's booking. The team adds the missing check, then adds an automatic test so the mistake cannot quietly return.

## A common mistake {#mistake}
A common slip is treating security as one inspection just before launch. By then the design is fixed, and a serious problem means late, costly rework.

A second slip is believing that a small project will not be attacked. Automated attacks do not check how big you are.

## Key points {#key-points}
- Security needs its own questions in every phase of the lifecycle.
- A vulnerability is a weakness that could be exploited, in your code or in borrowed code.
- Security testing tries to misuse the software before an attacker does.
- A security patch repairs a known weakness, and it only helps once it is installed.
