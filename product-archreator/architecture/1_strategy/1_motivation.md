# Motivation

_[← Strategy layer](./README.md) · [Front door](../README.md)_

What the product adds to
[the organization's motivation](../../../org-archreator/architecture/1_strategy/1_motivation.md):
the adopting project's roles, what presses on them, and what must be true of
the method itself. An element of the organization's is cited as `ORG.<ID>`,
never restated.

**ArchiMate viewpoint:** Motivation: Stakeholder, Driver, Assessment, Goal,
Outcome.

**Status:** ◐ Draft catalogue, not yet validated.

## Stakeholders

```mermaid
flowchart LR
  s1(["◍ Requester in an adopting project [STK1]"]):::stakeholder
  s2(["◍ Agent in an adopting project [STK2]"]):::stakeholder
  s3(["◍ Reviewer in an adopting project [STK3]"]):::stakeholder
  s4(["◍ Method maintainer [STK4]"]):::stakeholder
  s5(["◍ Reader outside the repository [STK5]"]):::stakeholder

  subgraph org["ORG — the organization's own catalogue"]
    o1(["◍ Independent builder [ORG.CS1]"]):::parent
    o2(["◍ Enterprise architect [ORG.CS2]"]):::parent
    o3(["◍ Business owner [ORG.CS3]"]):::parent
    o4(["◍ The Requester [ORG.STK4]"]):::parent
  end

  s1 -->|refines| o1
  s1 -->|refines| o3
  s2 -->|refines| o1
  s2 -->|refines| o2
  s3 -->|refines| o1
  s3 -->|refines| o2
  s4 -->|refines| o4
  s5 -->|refines| o3

  classDef stakeholder fill:#f4ecfc,stroke:#9575cd,color:#333
  classDef parent fill:#ede4f8,stroke:#6f4bb2,color:#333,stroke-dasharray: 4 3
```

Three of the five roles refine the same segment: in a solo project, one
segment [`ORG.CS1`] [Independent builder](../../../org-archreator/architecture/0_business-design/1_value-proposition-canvas.md#segments)
owns the subject, runs the agent and reviews the branch. The stakeholders
are the three roles of every adopting project, plus the two people outside
the loop.

| ID | Stakeholder | What they want |
| -- | ----------- | -------------- |
| `STK1` | **Requester in an adopting project** | To own a subject and have it modeled without doing the modeling; to decide at points they choose, shown enough to decide honestly |
| `STK2` | **Agent in an adopting project**, the coding agent each of those segments already works with | To know the business context before writing code, and to be stopped from acting on a fact that is no longer true |
| `STK3` | **Reviewer in an adopting project** | To read a whole branch and see what it claims to change, against documents that were true before it started |
| `STK4` | **Method maintainer**, the organization's Requester wearing the maintainer hat | To change the method without silently falsifying the models built on it |
| `STK5` | **Reader outside the repository**, the owner evaluating the method before adopting it | To read the architecture they are asked to agree with, fund or audit, without cloning anything |

## Drivers and assessments

```mermaid
flowchart LR
  a1>"⌕ Requirements reach code without passing through architecture [ASM1]"]:::assessment
  a6>"⌕ Nothing says which change matters more than another [ASM6]"]:::assessment
  a3>"⌕ Modeling tools produce files agents cannot read [ASM3]"]:::assessment
  a4>"⌕ AI as a tool has decisions with no owner [ASM4]"]:::assessment
  a5>"⌕ A running estate is context nothing asks for [ASM5]"]:::assessment
  a2>"⌕ An agent cannot tell a deleted element from a live one [ASM2]"]:::assessment
  a7>"⌕ An unconfirmed element looks exactly like a confirmed one [ASM7]"]:::assessment
  a8>"⌕ A claim outlives the conversation it came from [ASM8]"]:::assessment
  a9>"⌕ The method weighs the same on a question as on a product [ASM9]"]:::assessment

  d1{{"✳ Agents build faster than anyone can specify [DRV1]"}}:::driver
  d2{{"✳ The context an agent needs is not written down [DRV2]"}}:::driver
  d3{{"✳ Documentation stops being true when code moves [DRV3]"}}:::driver

  subgraph org["ORG — the general case, cited and never restated"]
    o5{{"✳ AI can do the work, with no framework [ORG.DRV5]"}}:::parent
    o3{{"✳ Knowledge decays and leaves with people [ORG.DRV3]"}}:::parent
  end

  a1 -->|evidences| d1
  a6 -->|evidences| d1
  a9 -->|evidences| d1
  a3 -->|evidences| d2
  a4 -->|evidences| d2
  a5 -->|evidences| d2
  a2 -->|evidences| d3
  a7 -->|evidences| d3
  a8 -->|evidences| d3

  d1 -->|sharpens| o5
  d2 -->|sharpens| o3
  d3 -->|sharpens| o3

  classDef assessment fill:#d8c3f0,stroke:#7e57c2,color:#333
  classDef driver fill:#e6d6f5,stroke:#8e63c8,color:#333
  classDef parent fill:#ede4f8,stroke:#6f4bb2,color:#333,stroke-dasharray: 4 3
```

Nine assessments narrow to three drivers, and two of the three sharpen the
same driver of the organization's. What the organization calls knowledge
decaying splits into two failures, context that was never written and
context that stopped being true, and they need different machinery.

| ID | Driver | Pressing on |
| -- | ------ | ----------- |
| `DRV1` | **Agents build faster than anyone can specify**: the constraint moved from writing code to deciding what should be written | stakeholders `STK1`, `STK3` |
| `DRV2` | **The context an agent needs is not written down**: an agent with none of it fills the gap with something plausible | stakeholder `STK2` |
| `DRV3` | **Documentation stops being true when code moves**: a model describing last quarter is worse than none, because it is trusted | stakeholders `STK2`, `STK3` |

| ID | Assessment |
| -- | ---------- |
| `ASM1` | Requirements reach code without passing through architecture, because nothing stops the skip |
| `ASM2` | An agent cannot tell a deleted element from a live one, and will reason from the ghost |
| `ASM3` | Modeling tools produce files agents cannot read or diff |
| `ASM4` | **AI modeled as a tool has decisions with no owner**: nothing records what it may decide alone, or who it escalates to |
| `ASM5` | **An estate that predates the model is context nothing will ask for**: no requirement ever asks for the applications already running |
| `ASM6` | Nothing says which change matters more than another, so the method can judge coherence but never priority |
| `ASM7` | An unconfirmed element looks exactly like a confirmed one on the page |
| `ASM8` | A claim outlives the conversation it came from, and eighteen months later nobody can say why the model says so |
| `ASM9` | **The method weighs the same on a question as on a product**: a project still finding out whether it is worth building pays for a full model, a scope document per change and a production test suite, and slows down before anyone has looked at it. Two applications built on the method grew test suites as large as their code before their first users |

## Goals and outcomes

```mermaid
flowchart LR
  g1("◎ An agent reads the business context natively [G1]"):::goal
  g2("◎ A person confirms what reaches the model [G2]"):::goal
  g3("◎ The model still describes today after the merge [G3]"):::goal
  g4("◎ An adopter starts without learning a tool [G4]"):::goal
  g5("◎ The model reaches people who never open the repository [G5]"):::goal
  g6("◎ The model says where the subject is going [G6]"):::goal
  g7("◎ What the model is worth is written on the model [G7]"):::goal
  g8("◎ A project learns before it pays for permanence [G8]"):::goal

  subgraph org["ORG — the organization's seven goals"]
    o1("◎ The problem is understood before it is answered [ORG.G1]"):::parent
    o2("◎ The design is what gets built [ORG.G2]"):::parent
    o3("◎ One shared source that outlives the people [ORG.G3]"):::parent
    o4("◎ Architectural quality without scarce expertise [ORG.G4]"):::parent
    o5("◎ A change of direction does not discard the work [ORG.G5]"):::parent
    o6("◎ Human knowledge improves while AI builds [ORG.G6]"):::parent
    o7("◎ Cheaper to run the longer it runs [ORG.G7]"):::parent
  end

  g1 -->|serves| o3
  g2 -->|serves| o1
  g3 -->|serves| o3
  g4 -->|serves| o4
  g5 -->|serves| o3
  g6 -->|serves| o5
  g7 -->|serves| o1
  g8 -->|serves| o5

  classDef goal fill:#c6aae9,stroke:#6f4bb2,color:#333
  classDef parent fill:#ede4f8,stroke:#6f4bb2,color:#333,stroke-dasharray: 4 3
```

Three of the organization's goals have nothing pointing at them: `ORG.G2`,
`ORG.G6` and `ORG.G7`. The method plainly works towards two of them; the
third is the one nothing measures on either side. Whether a goal is missing
or a link is missing is still to be settled.

| ID | Goal | Against | Realized by |
| -- | ---- | ------- | ----------- |
| `G1` | **An agent reads the business context natively**: Markdown in git, nothing exported before it can be used | assessments `ASM3`, `ASM5` | The document conventions; the landscape sweep |
| `G2` | **A person confirms what reaches the model**: shown in the conversation they are already having, not left to a merge nobody read | assessment `ASM1` | The preview the Requester confirms, in the conversation or at a session, with its views generated from the branch, and the rule that a merge alone validates nothing |
| `G3` | **The model still describes today after the merge** | assessments `ASM2`, `ASM7`, `ASM8` | The validators; the status glyphs; the rule that a change updates whatever it falsifies |
| `G4` | **An adopter starts without learning a tool**: thirteen files on the first commit, every one of them used | assessment `ASM3` | The scaffold, installed as a plugin |
| `G5` | **The model reaches the people who never open the repository**: a portal generated on request, the whole model on one page in its own words, a brief for one question, a PDF of one brief converted by the agent | assessment `ASM3` | The stock portal configuration, the overview generator and the brief generator; nothing published lives in the repository |
| `G6` | **The model says where the subject is going, not only where it is**: target plateaus, a derived gap register, a sequence, confirmed as direction | assessment `ASM6` | The transition-planning skill |
| `G7` | **What the model is worth is written on the model**: a status glyph on every defining document, provenance beside every draft claim | assessments `ASM7`, `ASM8` | The draft-catalogue discipline and its validator |
| `G8` | **A project learns before it pays for permanence**: a prototype names its question, runs on a lighter model and a small test budget, writes down every shortcut, and pays it when a trigger calls it due | assessment `ASM9` | The prototype posture, the spike and the hardening procedure, and the default delivery profile |

| ID | Outcome | Checked by | Mechanical? |
| -- | ------- | ---------- | ----------- |
| `OUT1` | Every element names what realizes it, or says it is Pending | The plugin's coverage report, read by a person — no validator can tell a repository path from a team name | No; a report, not a blocker |
| `OUT2` | Every document the model calls validated names who confirmed it and when, and nothing unconfirmed claims to be validated | The status line and the scope document's `Confirmed` column, beside the merge in the repository's own history | Partly; git records the merge, the documents record the confirmation |
| `OUT3` | No reference resolves to something that was deleted | The element-ID validator, on every pull request | Yes |
| `OUT4` | Every document that defines an element declares how far it has been validated | The same validator, checked on the glyph and never the words, so it holds in any language | Yes |
| `OUT5` | Every application component a validated model registers reaches a technical description, or says it is Pending, and the project says where each of the seven sections of that description is written | The same validator, on the shape of the register row and the declared table, never on what the description says | Yes for reach; no for content |
| `OUT6` | A Requester confirms what a change claims without opening its pull request | The preview generator writes the views from the branch; that they were shown is recorded only by the confirmation the scope document carries | No; nothing counts how often a pull request had to be read first |
