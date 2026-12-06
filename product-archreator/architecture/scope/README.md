# Scope documents

_[← Front door](../README.md)_

One document per initiative, numbered chronologically. The layer documents
describe the **current** state; each document here describes one **change** —
what it delivered, what it deliberately left out, who confirmed what it
claims, and the pull request that landed it.

An initiative spanning this tree and
[the organization's](../../../org-archreator/architecture/README.md) is one
initiative with one document, here.

**The pre-0.2 initiatives — seventeen of them — live at
[`pre-02-2026-08`](https://github.com/roanboc/architecture-archreator/tree/pre-02-2026-08/product-archreator/architecture/scope),
immutable prior art.** Numbering restarts with the rebuild that drew that
line, because these documents record the model that exists now.

## Initiatives

| # | Scope document | Delivered as | Summary |
| - | -------------- | ------------ | ------- |
| 1 | [Rebuild the models on method 0.2](./1_rebuild-the-models-on-method-02.md) | The pull request for this initiative | Both trees rebuilt from scratch on the 0.2 method, the previous corpus preserved as reference, the guidance site folded into the product, and every deleted module gone from the model |
| 2 | [Interrupt less and explain less](./2_interrupt-less-and-explain-less.md) | The pull request for this initiative | The method to 0.3: the Design gate deleted, an ungranted gate no longer written down, the open-questions log retired for a call the agent takes and marks draft, `ORG.P8` added, and the skill corpus cut by a tenth |
| 3 | [Skills by name, and a lighter listing](./3_skills-by-name.md) | The pull request for this initiative | The method to 0.4: fifteen skills invoked by name and three listed, what a session loads cut from 7,678 characters to 291, the corpus validator holding the rule, and `model.py health` printing whether a granted gate ever moved a status line |
| 4 | [Relationships in one catalogue, and documents written plainly](./4_relationships-in-one-catalogue-and-plain-language.md) | The pull request for this initiative | The method to 0.5: every relationship declared once in a catalogue agents read, human pages free of machine data and of legends, the notation written once per layer in the layer README's metamodel, processes in one document with a flat folder of activities for level 3, and every page written plainly |
| 5 | [The two models move to 0.5](./5_the-two-models-move-to-05.md) | The same pull request as scope 4 | Both trees on the 0.5 method: one relationship catalogue per tree, no legend and no relationship table in an element document, references in the type-identifier-name shape, nine layer READMEs in one shape with a metamodel and a layer view, the third validator with a word list tuned to these models, and every page written plainly. One element added, the prose validator |
| 6 | [The gates are gone](./6_the-gates-are-gone.md) | The pull request for this initiative, alongside the method's own 0.6 in [archreator](https://github.com/roanboc/archreator) | Direction and Understanding retired as mandatory pre-implementation gates, in both trees and in the method itself; three named stops — Contradiction, Ambiguity, Authorization — replace them, and the owner's pull-request merge is the only approval. `BSVC1`, `PREL1` and `VS1.3` renamed and restated; no element added or retired |
| 7 | [Previews in the conversation](./7_previews-in-the-conversation.md) | Branch `ccr-a18fcfba-bdmhgn`, alongside the method's own 0.7 in [archreator](https://github.com/roanboc/archreator) | The agent previews what a change claims and every call it took, in the conversation or at a session; the Requester's confirmation validates a document and the merge lands it. A new rulebook, `conversation-previews`; `G2`, `OUT2` and the business services restated; no element added or retired |
| 8 | [Intention first, realization handed over](./8_intention-first-realization-handed-over.md) | The same branch as scope 7 | Layers 4 and 5 become a register linked to the delivery framework's specification, the principles carried into its standing file, and `stack-selection` and `shard-stories` retired. The organization's `G2` restated for a handover that carries meaning; no element added or retired |
| 9 | [The technical architecture, described end to end](./9_technical-architecture-end-to-end.md) | Branch `ccr-89cc65be-vffo8n`, alongside the method's own 0.8 in [archreator](https://github.com/roanboc/archreator) | The delivery framework owes back a technical description in seven agreed sections, declared once in `AGENTS.md` § Delivery, held by the validator once the register is validated, and drawn on one line per component from goal to platform. `OUT5` added; `BSVC1`, `ACMP3` and `ACMP6` restated |
| 10 | [A preview comes with its picture](./10_a-preview-comes-with-its-picture.md) | Branch `ccr-89cc65be-vffo8n`, alongside the method's own 0.9 in [archreator](https://github.com/roanboc/archreator) | A preview's views are generated from the branch — what is new, changed and taken away, and what each touches — as a page, a picture and a diagram's source, in the subject's own words. The same drawing shows a whole model on one page. `ASVC10`, `ACMP14`, `ACMP16` and `OUT6` added; `G2`, `G5`, `BSVC1`, `BSVC2`, `BSVC7` and `ASVC7` restated |
| 11 | [An introduction anyone can follow](./11_an-introduction-anyone-can-follow.md) | Branches `ccr-89cc65be-vffo8n-site` and `ccr-89cc65be-vffo8n-film` in [archreator](https://github.com/roanboc/archreator), one pull request each | The landing page rebuilt around pictures a visitor can touch — the loop, a live example of a preview, a map of the repository — and a two-minute narrated film drawn from source. `ACMP15` added; `BSVC8`, `ASVC9` and `ACMP12` restated |
| 12 | [A prototype first, hardened on a trigger](./12_prototype-first-hardened-on-a-trigger.md) | Branch `ccr-f3bd47d0-vk1571` here and in [archreator](https://github.com/roanboc/archreator), the method's 0.10 | Every application declares `Phase: Prototype` or `Production`, asked when unknown; a prototype runs on one scope document, draft layers and a small test budget the project owns, with every shortcut owed, until one of six triggers hardens it, and the validator refuses production while a row is still owed; a spike stops at its evidence and lands only its verdict. Organizations and enterprises keep their own gates. `ASM9` and `G8` added; `BSVC1`, `DOBJ1.1` and `ACMP1` restated |
