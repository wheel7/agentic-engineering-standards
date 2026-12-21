# From idea to code

Applies to every project where features start as an idea and an agent writes the code.

An agent builds whatever it is asked for, right away and with confidence. That makes the
thinking before the code the scarce part. This document says how an idea becomes an issue,
how a screen gets its layout and what has to be true before anybody writes code.

> Nothing is built without an approved design. Nothing is merged without a reviewed diff.

---

## 1. The two roles

| Role | Decides |
|---|---|
| **Product owner** | what we make, for whom, and what is on the screen |
| **Developer** | whether it can be built like this, the technical choices, and what is merged |

One person can hold both. A product owner does not have to be a developer, so nothing they
have to read, answer or approve is written in technical terms.

**The developer can approve everything the product owner can.** That includes the screen. It
does not work the other way around: `ready` and the merge belong to the developer.

The project `CLAUDE.md` records who holds which role, with their GitHub login.

---

## 2. The flow

| Step | Who | Skill | Result |
|---|---|---|---|
| 1. Idea | anyone | none | a short issue, label `draft` |
| 2. Refine | product owner or developer | `/wheel7:refine` | an issue without open questions, label `refined` |
| 3. Screen | product owner or developer | `/wheel7:prototype` | a layout and a clickable prototype in the repository |
| 4. **Gate 1** | see chapter 3 | none | label `ready` |
| 5. Build | agent | `/wheel7:implement` | one pull request |
| 6. **Gate 2** | developer | none | reviewed and merged |
| 7. Test | product owner | none | compared with the prototype and the criteria, issue closed |

Steps 3 and the screen part of gate 1 are skipped when the change has no screen. The issue
then says so.

**One issue, one pull request.** The product owner tests per issue and the developer reviews
per issue, so that is the size of a change. An issue too big for that is split during
refinement. This replaces the one open pull request per stretch of work from
[`git-workflow.md`](git-workflow.md) chapter 4, which is for a developer working alone.

**The issue is closed after the test, not by the merge.** The pull request says `Refs #12`
and not `Closes #12`. Merged only means the code is right.

---

## 3. Gate 1: ready to build

An issue gets the label `ready` when all of this is true:

- [ ] It says who it is for, what they want and why.
- [ ] Every acceptance criterion can be checked by somebody who did not write the code.
- [ ] It says what is not part of it.
- [ ] There are no open questions left, technical ones included.
- [ ] The screen is approved by the product owner or the developer, and it is on `main`. Or
      the issue says there is no screen.

The developer adds the label. An agent adds it only when the developer says so in that
session, in so many words. "Looks good" about a prototype approves the prototype.

**An approval holds for what was approved.** The issue names the commit of the screen that
was approved. When the layout or the criteria change afterwards, `ready` comes off and the
gate is passed again.

---

## 4. Where it is recorded

| What | Where |
|---|---|
| Purpose, rules, criteria, approvals | the issue |
| Layout of a screen | `docs/screens/<screen>/layout.md` |
| Prototype of a screen | `docs/screens/<screen>/prototype.html` |

One folder per screen, not per issue. The next issue about the same screen changes the same
files, so the folder always shows the latest approved design and git shows how it got there.

The prototype is a picture that can be clicked. It is never the start of the real code: it
has no architecture, no tests and no real data. Where prototype and layout disagree, the
layout is right.

---

## 5. What enforces this

Not much yet. The skills keep to the gates and `implement` refuses an issue without `ready`.
Somebody who does not use the skill is not stopped by anything.

Gate 2 can be enforced with the ruleset from [`git-workflow.md`](git-workflow.md) chapter 3.
What is still open is in [`../ROADMAP.md`](../ROADMAP.md).
