# Application components

_[← Application layer](./README.md) · [Front door](../README.md)_

The pieces of software that ship the method, each naming its path in the
archreator repository. Every component is shipping code.

**ArchiMate viewpoint:** Application: Application Component.

**Status:** ◐ Draft catalogue, not yet validated.

## The components

```mermaid
flowchart TB
  subgraph corpus["The method"]
    c1["⊞ The skill corpus [ACMP1]"]:::app
    c7["⊞ The corpus validator [ACMP7]"]:::app
  end
  subgraph project["What a project carries"]
    c8["⊞ The scaffold [ACMP8]"]:::app
    c2["⊞ The link checker [ACMP2]"]:::app
    c3["⊞ The element-ID validator [ACMP3]"]:::app
    c4["⊞ The model parser [ACMP4]"]:::app
    c13["⊞ The prose validator [ACMP13]"]:::app
  end
  subgraph plugin["What the plugin carries"]
    c9["⊞ The asset library [ACMP9]"]:::app
    c5["⊞ The model reader [ACMP5]"]:::app
    c6["⊞ The brief generator [ACMP6]"]:::app
    c14["⊞ The preview generator [ACMP14]"]:::app
    c16["⊞ The overview generator [ACMP16]"]:::app
  end
  subgraph public["What the public sees"]
    c12["⊞ The guidance site [ACMP12]"]:::app
    c15["⊞ The film source [ACMP15]"]:::app
  end

  c7 -->|checks| c1
  c8 -->|aggregates| c2
  c8 -->|aggregates| c3
  c8 -->|aggregates| c4
  c8 -->|aggregates| c13
  c2 -->|imports| c4
  c3 -->|imports| c4
  c5 -->|imports the project's| c4
  c6 -->|imports the project's| c4
  c14 -->|imports the project's| c4
  c16 -->|reads the model with| c14
  c12 -->|shows an example written by| c14
  c12 -->|shows an example written by| c16
  c15 -->|writes the film into| c12
  c1 -->|emits from| c9

  classDef app fill:#9adcf0,stroke:#0277bd,color:#333
```

One box has six arrows into it and ships in every project. The scaffold
copies `ACMP4` into each project, where two validators import it, and the
three reading tools in the plugin import it too: one parse of the document
convention, and not two. A change to it is the change with the widest reach
in the product.

| ID | Component | Realizes | Lives at |
| -- | --------- | -------- | -------- |
| `ACMP1` | **The skill corpus**: twenty skills, their references, the five rulebooks and the default prototype delivery profile; three listed for the agent, seventeen invoked by name | [`ASVC1`] Method execution, [`ASVC2`] Document generation | `plugins/archreator/skills/` |
| `ACMP2` | **The link checker** | [`ASVC3`] Self-checking | `plugins/archreator/scaffold/scripts/check_links.py`, copied into every project |
| `ACMP3` | **The element-ID validator**: references, status, views, and a validated register whole with its technical description declared | [`ASVC3`] Self-checking | `plugins/archreator/scaffold/scripts/check_model.py`, copied into every project |
| `ACMP4` | **The model parser**: one parse of the document convention, imported by every consumer, caching nothing | [`ASVC3`] Self-checking, [`ASVC7`] Model interrogation | `plugins/archreator/scaffold/scripts/model_graph.py`, copied into every project |
| `ACMP5` | **The model reader**: trace, coverage, health, names, inventory, export, portal configuration | [`ASVC7`] Model interrogation, [`ASVC8`] Portal configuration | `plugins/archreator/scripts/model.py`, reading a project through `--project` |
| `ACMP6` | **The brief generator**: one focused question, answered verbatim from the model, disposable; one focus draws each component on a line from its goal to its platform | [`ASVC7`] Model interrogation | `plugins/archreator/scripts/build_brief.py` |
| `ACMP7` | **The corpus validator** | [`ASVC4`] Corpus self-checking | `plugins/archreator/scripts/check_skills.py` |
| `ACMP8` | **The scaffold**: the thirteen files a project starts with | [`ASVC5`] Project emission | `plugins/archreator/scaffold/` |
| `ACMP9` | **The asset library**: the templates a skill emits when the project first has content for them | [`ASVC5`] Project emission | `plugins/archreator/assets/` |
| `ACMP10` | **The plugin package**: the manifests, held byte-identical by the corpus validator | [`ASVC6`] Plugin distribution | `plugins/archreator/plugin.json`, `.claude-plugin/` |
| `ACMP11` | **The skills installer**: for a host that installs no plugin | [`ASVC6`] Plugin distribution | `plugins/archreator/scripts/install_skills.py` |
| `ACMP12` | **The guidance site**: a landing page for a reader who has never heard of the method, a get-started page, the loop drawn once for both the page and the film, an example preview that is the preview generator's own output, and the film with its captions | [`ASVC9`] Public guidance serving | `site/` |
| `ACMP13` | **The prose validator**: fails a model page that speaks about its governance, the method or itself, from a word list the project tunes | [`ASVC3`] Self-checking | `plugins/archreator/scaffold/scripts/check_prose.py` and `prose-denylist.json`, copied into every project |
| `ACMP14` | **The preview generator**: what a branch changes, drawn by the question each element answers, with what it touches, every call taken and the one question | [`ASVC10`] Change preview | `plugins/archreator/scripts/build_preview.py`, drawing with `plain_view.py` |
| `ACMP15` | **The film source**: the film's words, its picture as a function of time, and the two tools that voice it and render it | [`ASVC9`] Public guidance serving | `film/` |
| `ACMP16` | **The overview generator**: a whole model on one self-contained page, a tab for each question it answers, in the words its documents use | [`ASVC7`] Model interrogation | `plugins/archreator/scripts/build_overview.py`, drawing with `plain_view.py` |
