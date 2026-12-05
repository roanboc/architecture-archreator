# AGENTS.md

This repository holds **the worked models**: archreator applied to real
subjects, so that a prospective adopter can read a filled-in model rather than
an empty scaffold. The method itself is the sibling repository
[`archreator`](https://github.com/roanboc/archreator): skills, scaffold and
docs there, models here. The models run on method **0.10**.

This is the one guide for the whole repository. Each tree carries its own
`AGENTS.md` with only what is the tree's, its subject and its declared depth,
because the skills read a project's `AGENTS.md` as its entry point; the
`CLAUDE.md` and `GEMINI.md` beside each one import it for the hosts that read
those names, and say nothing else.

## How a change happens here

The owner says what they want, in plain words. The agent works out which
layers the change touches, edits them, writes a short note under
[`product-archreator/architecture/scope/`](./product-archreator/architecture/scope/README.md),
shows the owner a preview of what the change claims — what changed, and every
call it took for them — and opens a pull request. **The owner's confirmation
of that preview is what validates it, and the merge lands it.** The agent
never stops the conversation to ask for anything else.

The agent stops to ask only when the change contradicts a principle or a
decision already written down, or when two readings of the request would
build different things. It does not ask about the future, and it does not
ask the owner to decide what the model already settles.

A pure correction — a broken link, a stale path, a validator brought level
with the method — is just fixed, together with whatever it falsifies.

The Requester for every tree here is the repository owner.

## Who decides

The three roles, Requester, Agent and Reviewer, are in
[`CONTRIBUTING.md`](./CONTRIBUTING.md#actors). The Requester and the Reviewer
for every tree are the repository owner; the Agent works at co-pilot autonomy.

## Layout

**One tree per federated project.** Each thing the organization builds keeps
a model of its own rather than becoming a folder inside the organization's,
and the prefix says which kind of thing it is.

| Tree | Subject | Depth |
| ---- | ------- | ----- |
| [`org-archreator/`](./org-archreator/architecture/README.md) | The organization that publishes archreator — its customers, capabilities and value stream | 2 — Organization |
| [`product-archreator/`](./product-archreator/architecture/README.md) | archreator the method, as a product: its skills, validators, tools, scaffold and guidance site | 1 — Application |
| [`scripts/`](./scripts/README.md) | The three validators and the parse two of them share, one copy for the whole repository, serving both trees |

**A tree is a subject, an organization or a product, never a component.**
One product commonly spans several repositories: the method's repository and
the guidance site it carries are components of the same product, and a
component gets no tree here. Its architecture lives at the product level; a
component's own repository may carry whatever design detail it likes, as long
as it aligns with the product's model.

## What is modeled where

The method's **motivation**, why archreator exists, who it serves and what
must be true of it, is modeled here, in `product-archreator/1_strategy/`.

The method's **process model** is not. It lives in `docs/process/` of the
`archreator` repository, beside the skills that realize it, where CI proves
that every process has a skill and every skill a process.

## Commands

```bash
python3 scripts/check_links.py    # relative links and HTML anchors resolve
python3 scripts/check_model.py    # element-ID references resolve, per tree
python3 scripts/check_prose.py    # every model page speaks about its subject, per tree
```

All three must be green before pushing; CI runs the same three. The reading tools
live in the plugin, not here, and take `--project <tree>`:

```bash
model.py --project product-archreator trace ACMP1
model.py --project product-archreator coverage
model.py --project org-archreator portal
build_brief.py --project product-archreator --element BSVC1 --focus impact
build_preview.py --project product-archreator      # what this branch changes, for the owner to confirm
build_overview.py --project org-archreator         # a whole model on one page
```

Everything they generate lands under gitignored `.archreator/`; nothing is
cached, and every run parses the Markdown fresh.

## Conventions

- Conventional Commits (`feat:`, `fix:`, `docs:`, `chore:`, …).
- **Documentation language: English.**
- Element IDs are scoped per tree, so each tree may own its own `G1`. An ID
  is renumbered freely while the change carrying it is unmerged, and assigned
  once and never reused after that change merges.
- A cross-model reference leads with the target's **federation ID** —
  `ORG.G1`, `PRD_MTD.BSVC1` — declared on that model's front door
  (`ORG` for the organization, `PRD_MTD` for the method as a product) and
  mapped in the citing model's `architecture/federation.md`. A child model
  refines its parent's elements and never restates them, and a child cannot
  define a stakeholder the parent has never heard of.
- Inside the page that defines an element, cite its bare identifier; from
  any other page, its type, identifier and name — the component [`ACMP1`]
  The skill corpus. The identifier leads only in a definition.
- Every relationship of a model is declared once, in its
  `architecture/relationships.md`, as rows of `From | To | Relationship |
  Notes` grouped by the document that defines the source. A page draws and
  names its relationships and never declares them, and no table a person
  reads carries a bare identifier list.
- A model page speaks about its subject. Who approves what and when lives
  in `CONTRIBUTING.md` and in the scope documents; how far a page is
  validated, in its status line. `scripts/check_prose.py` fails a page on
  the vocabulary that gives away a sentence about its approval, its
  construction or its layout. The list in `scripts/prose-denylist.json` is
  tuned to these two models, whose subject is the method itself, so the
  method's own words stay off it.
- A layer README has one shape: title, one sentence, the viewpoint line,
  `## Documents`, `## Metamodel`, `## Layer view`.
- The skills come from the [archreator](https://github.com/roanboc/archreator)
  plugin, enabled in [`.claude/settings.json`](./.claude/settings.json). Three
  surface on their own — `align-change-through-layers`,
  `architecture-document-style`, `document-style`. The other seventeen are out
  of the agent's listing: a person invokes one as `/archreator:<skill>`, and
  the agent reaches one by reading `<corpus>/<skill>/SKILL.md` — never by
  selecting it, because it cannot see one.
- **Where no plugin loaded, the skills are not there**, whatever
  `.claude/settings.json` declares: a host that never fetched the marketplace
  starts with none of them. Say so rather than improvising a skill from memory
  or reconstructing it from a repository nothing named. `.agents/skills/` is
  the corpus every host reads — fill it by running the method's
  `install_skills.py --repo` from a checkout of
  [archreator](https://github.com/roanboc/archreator). It is generated and
  gitignored, which is a local installation and not the method vendored here;
  the method is never committed into this repository.
