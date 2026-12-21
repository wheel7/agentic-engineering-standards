---
name: prototype
description: Designs a screen together with the user before it is built - first which parts are on it and in what order, then a clickable HTML prototype with made-up data. Use this whenever a screen has to be thought out, drawn, changed or approved before any real code exists - for example "design the screen for issue 31", "make a prototype", "hoe moet dit scherm eruitzien" or "what should be on the dashboard". Works for people who are not developers. Do not use it to build the real screen (use implement or react-component) or when it is not clear yet what the feature is for (use refine).
---

# Designing a screen

This is step 3 of `@.standards/general/from-idea-to-code.md`. It decides what is on a screen
before anybody builds it, because moving a block costs a sentence now and a pull request
later.

> The `.standards/` paths below assume this project has the standards as a git submodule.
> Without it, the same documents are in the repository this skill was installed from.

**Layout first, prototype second.** A prototype made too early turns the conversation to
colors, while nobody has asked yet whether a block should be there at all.

## 1. Read

1. The issue. No issue, or one with open questions about what the feature does? Propose
   `/wheel7:refine` first. If the user only wants a quick sketch, make it, call it a sketch
   and do not save it in the repository.
2. The project `CLAUDE.md`: roles, agreed words, language, component library.
3. `docs/screens/`: does this screen exist already? Then change it. Look at the other screens
   too, so the same thing looks the same everywhere.
4. The look of the existing application, if there is one: colors, font, logo.

## 2. Agree on the layout

Ask one question at a time, in the language of the user and in everyday words. Give two to four
answers to choose from, with your own proposal first and why. Use the question tool
(`AskUserQuestion`) when it is available, with one question per call. What the issue already
answers is not asked again.

- **What does somebody come here to do?** One thing. That gets the best place. Two equally
  important things are often two screens.
- **Which parts are on it, in order of importance?** For every part: what does somebody do
  with it? A part without an answer goes off.
- **What is deliberately not on it?**
- **Which actions are there?** Which one is the main action? Which cannot be undone?
- **What does each role see that another does not?**
- **What is there when it is empty, very full, or when something goes wrong?** The first time
  somebody opens a screen it is usually empty.
- **On which device?** Design for the smallest one that really gets used.
- **Where does somebody come from and where do they go next?**

Write the result in [`layout-template.md`](layout-template.md) form and show it. Go on to the
prototype only when the user agrees with the layout.

## 3. Make the prototype

One HTML file that opens with a double click.

- **Everything in the file**: CSS and JavaScript inline, no build, no CDN, no fonts or images
  from the internet, no requests.
- **Made-up data only**, but believable: long names, a zero, a list of thirty. Never data of
  real people.
- **All parts from the layout and nothing else.** An idea you get along the way is a question
  for the user, not an extra block.
- **The main course can be clicked through.** What does nothing yet says so when clicked.
- **A small bar at the top, clearly not part of the design**, that says "Prototype" and
  switches between the states and roles from the layout.
- **Real texts in the language of the users.** No lorem ipsum. Labels and messages are part of
  the design. See the writing style in `@.standards/general/language.md`.
- **Usable by everybody**: works with the keyboard, readable contrast, buttons big enough for
  a finger, never color alone to say something.

Make two variants only when the layout leaves a real choice open. Then say what the
difference is and which one you would take.

Open it in a browser if you have one, at the smallest and the largest size, and go through
every state. Fix what is broken before you show it. If you could not look at it, say that.

## 4. Go through it together

Give the full path of the file and say what to look at. Ask about the layout first: is
something missing, can something go, is the order right? Then the details.

Change `layout.md` with every change to the prototype, in the same round. When a remark
changes what the feature does and not only how it looks, the issue changes too. Say that and
propose the new text.

## 5. Save and ask for approval

```
docs/screens/<screen>/
├── layout.md
├── prototype.html
└── screenshot.png     if you could make one, shown in layout.md
```

`<screen>` is the name the users give the screen, in kebab-case.

Ask in so many words: "Do you approve this screen?" The product owner and the developer can
both do that. Praise is not approval.

After approval, ask whether you may put it in a pull request with only these files. Use a
branch `feature/<issue>-screen-<screen>`. The developer merges it. After the merge, fill in
the section about the screen in the issue: the path, who approved it, the date and the commit
on `main`.

If the approved screen changes later, it needs approval again and the label `ready` comes off
the issue.

## 6. Wrap up

Say what was approved and by whom, what is still open, and that the developer decides whether
the issue is `ready`. Never add that label yourself unless the developer says so in this
session, in so many words. Do not start building.
