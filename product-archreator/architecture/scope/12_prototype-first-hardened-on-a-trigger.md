# Project Scope — A prototype first, hardened on a trigger

_[← Scope index](./README.md) · [Model home](../README.md)_

**ArchiMate viewpoint:** Implementation & Migration.
**Delivered as:** branch `ccr-f3bd47d0-vk1571` here and in
[`archreator`](https://github.com/roanboc/archreator), taking the method to
0.10.

The owner is about to start a data quality application as a prototype, and
asked for a way of building one that stays easy to change and test. Two
applications built on the method had grown heavier than expected. This
initiative gives a project a declared phase, Prototype, in which it runs at
a lighter weight and writes down every shortcut it takes; a procedure that
hardens it when a trigger calls the shortcuts due; and a procedure for a
spike, the smallest unit of finding out. The method still keeps out of how
software is built: the test budget ships as a default delivery profile that
the project copies and owns.

## EA alignment (assessed top-down before implementing)

| Layer | Impact | Confirmed |
| ----- | ------ | --------- |
| 0_business-design | No change | — |
| 1_strategy | `ASM9` added, evidencing `DRV1`: the method weighs the same on a question as on a product. `G8` added against it, serving `ORG.G5`: a project learns before it pays for permanence | Not yet |
| 2_business | `BSVC1` restated: change alignment runs lighter while a project declares it is still learning, and a spike may come first | Not yet |
| 3_information | `DOBJ1.1` counts twenty skills and the templates they emit | Not yet |
| 4_application | `ACMP1` counts twenty skills, five rulebooks and the default prototype profile; seventeen invoked by name | Not yet |
| 5_technology | No change | — |

## What the evidence said

| Source | What it said |
| ------ | ------------ |
| The owner's two applications built on the method | One holds about 42,000 lines of code against 30,000 of tests and runs every store test on two database engines; the other about 75,000 against 79,000, with two user interfaces side by side. Both wrote their invariants as tests before they had users |
| Practitioner write-ups on agent-assisted prototyping | A spike comes first and answers one question; a time-boxed spike pinned to one hypothesis gives a verdict that rests on evidence rather than the agent's account |
| The method's scope 8 | How software is designed, built and verified belongs to the delivery framework a project names. A test budget written into a skill would reverse that, so it ships as an asset the project owns |

**The gap is the weight, not the steps.** The method had one posture, the
one a product needs. A project still asking whether it is worth building paid
that weight before anyone had looked at it, and nothing recorded which
corners were safe to cut or when they would come due.

## Plateaus

| Plateau | State |
| ------- | ----- |
| **Baseline** (0.9) | Every project runs the full posture from its first change; nothing names a spike; a project with no delivery framework has no guidance on verification |
| **Target** (0.10) | `AGENTS.md` § Delivery may declare `Phase: Prototype`, with a question and a time box; the prototype keeps one scope document with a change log, a decision log and an owed table; six triggers end it; a spike answers one question and lands only its verdict |

## Work packages and deliverables

### WP1 — The posture

- **Deliverables:** `prototype-posture` (rulebook, new);
  `assets/delivery/prototype-profile.md` (new); `align-change-through-layers`
  Steps 1a, 3 and 7 and its hand-offs; `establish-project` Step 1;
  `write-scope-document`; the scaffold's `AGENTS.md` § Delivery.
- **Outcome:** a project declares it is learning, runs lighter, and every
  shortcut has a row.

### WP2 — The spike and the hardening

- **Deliverables:** `run-spike` and `harden-prototype` (procedures, new); the
  process model's `BPROC2.4` and `BPROC2.5`, the focus table and the five
  rulebooks that realize no process.
- **Outcome:** a question is answered in hours, and a prototype becomes a
  product by paying what it owed and nothing else.

### WP3 — The method's documents and these trees

- **Deliverables:** `docs/method.md` § A prototype first, hardened on a
  trigger; `docs/adopting.md` § Pairing it with a delivery framework; the
  skill counts in the catalogue, `docs/skill-format.md`, the guidance site
  and both repositories' `AGENTS.md`; the plugin manifests at 0.10.0; the
  elements named in the alignment table.
- **Outcome:** both models count the corpus as it ships.

## In scope / out of scope

| In scope | Out of scope (gaps, candidate future work) |
| -------- | ------------------------------------------- |
| The phase, its scope document, its triggers, and the default profile | A validator check that a prototype's scope document carries its three tables |
| The spike and the hardening procedures | A prototype phase for a Depth 2 or 3 model; the posture is written for an application |
| Keeping the delivery framework the project's, by shipping the profile as an asset | Generating the owed table from the code — skipped tests, hard-coded values |

## Gap notes

- **Nothing checks the owed table.** The posture's price is a row per
  shortcut, and only the agent's discipline writes it. A check that a
  prototype's scope document carries the table is cheap; whether every
  shortcut has a row is not checkable.
- **The posture is untried.** The data quality prototype is its first use;
  its retrospective is where the triggers and the budget are tested.
