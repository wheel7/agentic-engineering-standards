---
name: implement
description: Builds a GitHub issue that was approved for building, following its acceptance criteria and its approved screen, and opens a pull request. Use this whenever somebody asks to build, implement or pick up an issue - for example "implement issue 31", "bouw issue 31" or "pick up the next ready issue". It refuses an issue without the label `ready` and never merges. Do not use it for an idea that still has to be worked out (use refine) or for a screen that still has to be designed (use prototype).
---

# Building an approved issue

This is step 5 of `@.standards/general/from-idea-to-code.md`. The decisions were made in the
issue and the screen. This skill carries them out and does not make new ones.

> The `.standards/` paths below assume this project has the standards as a git submodule.
> Without it, the same documents are in the repository this skill was installed from.

## 1. Check the gate

Before you change a file, and without exception for a small change:

```bash
gh issue view <n> --json title,body,state,labels,comments
gh api --paginate repos/<owner>/<repo>/issues/<n>/timeline \
  --jq '.[] | select(.event == "labeled" and .label.name == "ready") | "\(.actor.login) \(.created_at)"'
```

- [ ] The issue is open and has the label `ready`.
- [ ] The label was last added by the developer named in the project `CLAUDE.md`.
- [ ] There are acceptance criteria and no open questions.
- [ ] The screen is approved and its files are on `main`. Or the issue says there is no screen.
- [ ] The screen did not change after the approval:
      `git log <approved commit>..origin/main -- docs/screens/<screen>` prints nothing.
- [ ] No open pull request builds this issue already.

**Something missing? Stop.** Say what is missing, who can fix it and with which skill. Do not
fill the gap yourself and do not add the label. Only the developer can say, in so many words,
that this issue is `ready` now. Then add the label, note in the issue who said so, and check
the rest of the list again.

No solution in the repository yet? Then `/wheel7:project-setup` comes first.

## 2. Make a plan

Read the project `CLAUDE.md`, the layout, the prototype and the code this touches. Then show
a short plan:

- per acceptance criterion: what changes and how it is tested;
- new domain concepts and external systems, with a proposed name. The developer chooses it, see
  `@.standards/general/language.md`;
- what is not clear or cannot be built as described.

Wait for an answer when there is a question in it. Otherwise go on.

**The issue turns out to be wrong or incomplete?** Stop at that point and put the question in
the issue, for the person who decides it. A question about what the user sees is for the
product owner or the developer. A technical one is for the developer. Do not build your own
answer and mention it afterwards.

## 3. Build

1. Branch from an up-to-date `main`: `feature/<n>-<short-description>`.
2. Backend: follow `/wheel7:dotnet-feature`.
3. Frontend: follow `/wheel7:react-component`.
4. A commit per step, so the diff can be read a step at a time.

The layout says which parts, actions, roles and states there are. Build all of them, the empty
and the failed state included. The prototype shows how it is meant to look. **Do not copy its
code**: use the components of the project.

Build nothing that is not in the issue. Something you notice along the way is a proposal for a
new `draft` issue.

Rights are checked in the API. Hiding a button is not a check.

## 4. Prove it

- Go through the acceptance criteria one by one. Each has a test, or a reason why not.
- Start the application with `/wheel7:aspire-run` and put the real screen next to the
  prototype, in every state and for every role from the layout.
- Run all tests, and the automated review from `@.standards/general/testing.md` chapter 3.

## 5. Open the pull request

One pull request for this issue. The description has:

- `Refs #<n>`. Not `Closes`, because the issue is closed after the test.
- A table with every acceptance criterion and what proves it.
- Every difference from the approved screen, with the reason. "None" if there are none.
- Screenshots of the screen, if you could make them.
- How the product owner can test it, in steps and in everyday words.
- The test evidence block from `@.standards/general/testing.md`.

**Never merge it**, and never approve it. The developer reads the diff and merges.

## 6. Wrap up

Give the link. Say what works, what you could not verify and where the reviewer should look
first.
