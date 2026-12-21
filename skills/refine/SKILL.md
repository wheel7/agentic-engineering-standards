---
name: refine
description: Turns a rough idea into a worked-out GitHub issue by interviewing the user, one question at a time, until nothing is left open. Use this whenever somebody has an idea, wish or draft issue that has to be thought through before it is built - for example "I have an idea for a screen", "refine issue 25", "werk dit idee uit" or "grill me on this". Works for people who are not developers. It writes an issue and never code. Do not use it to design a screen (use prototype) or to build an issue that is ready (use implement).
---

# Refining an idea into an issue

This is step 2 of `@.standards/general/from-idea-to-code.md`. The result is an issue that
somebody who was not in this conversation can build and test.

> The `.standards/` paths below assume this project has the standards as a git submodule.
> Without it, the same documents are in the repository this skill was installed from.

**Write no code in this skill**, also not when the user asks for it halfway. Say that the
issue comes first and finish the interview.

## 1. Read before you ask

1. The project `CLAUDE.md`: the domain, the agreed words, the language and who holds which
   role.
2. The issue, when the user names one, with its comments.
3. Other issues about the same subject, open and closed: `gh issue list --state all --search "<words>"`.
4. The existing screens in `docs/screens/` and the code, when the idea changes something that
   is already there.

Never ask what you can look up. A closed issue or an old note is not a decision. When you use
one, say where it comes from and ask whether it still holds.

Find out who you are talking to: compare `gh api user --jq .login` with the roles in
`CLAUDE.md`. If the roles are not recorded, ask whether the user is a developer.

## 2. Interview

Start with one or two sentences that say what you think the idea is. Then ask.

- **Treat the idea as a tree of decisions.** Every answer opens the decisions that hang off it.
  Ask only what can be answered now. A question that depends on an answer you do not have yet
  waits, and you never guess that answer to get on.
- **One question at a time**, to everybody. Wait for the answer before you ask the next one.
- **With answers to choose from.** Give two to four real options, each with what it means in
  practice. Put your own proposal first, marked as recommended, and say why. Another answer is
  always possible.
- **Use the question tool** (`AskUserQuestion`) when it is available, with one question per call.
  Everything needed to answer is in the question itself. Without the tool, write the options as
  A, B and C.
- **No made-up options.** When a question is really open, such as what goes wrong now, ask it
  open and give an example of an answer.
- **Facts are yours, decisions are theirs.** Look a fact up, in a subagent when it takes a lot of
  reading. Put every decision to the user, also when the answer looks obvious to you.
- **In the language of the user and in everyday words.** To somebody who is not a developer,
  no words such as endpoint, entity, state or RBAC. Ask "who may see this?".
- **Use examples.** "A teacher has two groups and opens this on Monday morning. What do they
  see first?" gets a better answer than "what are the requirements?".
- **Push on vague answers.** "Clear", "easy", "fast" and "as usual" are not answers. Ask what
  somebody would see.
- **Say it when two answers contradict each other**, or when an answer contradicts an existing
  issue. Do not pick one yourself.
- **"I don't know" is an answer.** Give your proposal. If it stays undecided, it is an open
  question with the name of the person who has to answer it.

Technical questions do not go to somebody who is not a developer. Collect them for the
section "For the developer" in the issue. When the developer is the one talking, ask them.

Check the tree against this list, so no branch is forgotten. It is not a questionnaire: follow
the order of the conversation and skip what does not apply.

| Subject | What you need to know |
|---|---|
| Problem | What goes wrong or takes too long now? What happens if we do not build this? |
| Who | Which role is this for? Who else notices it? |
| Situation | When, where and on which device do they use it? |
| Course | What do they do, step by step, when all goes well? |
| Rules | What is allowed, what is not, and who decides that? |
| Exceptions | Nothing there yet, very much there, a mistake, stopping halfway, two people at once |
| Rights | Who may see it, who may change it, who may certainly not? |
| Personal data | Which data about people is shown or stored? Is all of it needed? Extra care with children. |
| Boundaries | What looks like part of this but is not? |
| Proof | How do we see that it works? |

**Too big?** When there are more than about eight acceptance criteria, or two parts that are
useful without each other, propose a split. Refine the first part now and note the rest as
short `draft` issues, if the user agrees.

**Stop when every branch is settled**, so when no answer would still change what gets built and
nothing is silently assumed. Not after a fixed number of questions. Then sum up what was decided
in a few lines and ask whether you understood each other. Write the issue only after a yes.

When the user wants to stop earlier, stop and write down what is still open.

## 3. Write the issue

Use [`issue-template.md`](issue-template.md), in the language the project uses for issues.
Translate the headings too.

- Every acceptance criterion describes something that can be seen or tried. "The teacher sees
  only their own groups", not "rights are handled correctly".
- Write down only what the user said or agreed to. An assumption of yours that nobody
  confirmed goes under open questions.
- No real names or data of customers, pupils or users. Make up examples.

Show the whole text and ask whether it is right. Create the issue only after a yes.

- **From a `draft` issue**: create a new issue that links to it. Close the draft only when all
  of it was taken over and the user agrees. Say what was not taken over.
- **An issue that was refined before**: edit it. If it had the label `ready`, take the label
  off and say so.

Give it the label `refined` when there are no open questions left, and otherwise `draft`.
Create a label that does not exist yet. Never add `ready`, that is gate 1.

## 4. Wrap up

Give the link, and say in a few lines what was decided, what is still open and for whom.
Then the next step:

- There is a screen: propose `/wheel7:prototype` with the issue number.
- There is no screen: the developer can judge whether it is `ready`.

---

The way of interviewing, with a tree of decisions and a proposal per question, comes from the `grilling` skill in [mattpocock/skills](https://github.com/mattpocock/skills) (MIT).
