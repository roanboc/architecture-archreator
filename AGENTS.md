# AGENTS.md

**The organisation behind [ArChreator](https://github.com/roanboc/archreator)**: one person, a method that is given away, and
the help that some businesses buy. Whom it serves, how it pays and what it has to be good at stand in
[`architecture/`](./architecture/README.md). It is a real model, for somebody who wants to read one before writing their own.

There is no software here to build. The method, and the model of the method, are in
[its own repository](https://github.com/roanboc/archreator): what the method asks of a project changes there.

## The rule

**A change is said in the model, shown, and confirmed. Then it is merged.**

- **It adds, removes or re-relates something the model names, or goes against a principle:** say it in `architecture/`, show it
  before and after, and wait for the yes.
- **It says the same thing better,** or puts a link right: just do it.
- **Three things stop the work, with one question:** the request goes against something that is written, it can be read in two
  ways that build different things, or it commits somebody to something they have not agreed to. The agent decides the rest,
  and says what it decided in the note of the change.

## Who says yes

| Role | Who |
| ---- | --- |
| Decides what the organisation is | The owner of this repository |
| Reviews the work | The same person |

A yes that is not written down did not happen: who, when and what they saw, in the note of the change.

## Commands

```bash
node architecture/archreator.mjs check           # the model holds together
node architecture/archreator.mjs show --change   # what a change makes different, as a page to look at
node architecture/archreator.mjs show            # all of it on one page
node architecture/archreator.mjs about NAME      # one thing and what it is joined to, or what a file belongs to
node architecture/archreator.mjs words           # the words the model is written in
```
