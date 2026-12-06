# Business services

_[← Business layer](./README.md) · [Front door](../README.md)_

What the product does for an adopting project, as eight services.

**ArchiMate viewpoint:** Business: Business Service.

**Status:** ◐ Draft catalogue, not yet validated.

## The services

```mermaid
flowchart LR
  b8(["⬭ Public guidance [BSVC8]"]):::business
  b5(["⬭ Method distribution [BSVC5]"]):::business

  subgraph guided["The guided route — the builder explains, the agent runs the method"]
    b2(["⬭ Subject discovery [BSVC2]"]):::business
    b1(["⬭ Change alignment [BSVC1]"]):::business
    b6(["⬭ Restatement and learning [BSVC6]"]):::business
  end

  subgraph expert["The expert route — the same model, no agent required"]
    b3(["⬭ Model validation [BSVC3]"]):::business
    b7(["⬭ Reading beyond the repository [BSVC7]"]):::business
  end

  b4(["⬭ Decision and scope recording [BSVC4]"]):::business

  b8 -->|serves| b5
  b5 -->|serves| b2
  b2 -->|flows to| b1
  b4 -->|serves| b1
  b6 -->|serves| b1
  b3 -->|serves| b1
  b7 -->|serves| b1

  classDef business fill:#fffbb5,stroke:#c8c04a,color:#333
```

Five of the eight services point at one. `BSVC1` is where the method
happens; everything else exists to reach it, feed it, record it or read what
it produced, so a change to it is the most expensive change in the product.

| ID | Service | Delivers | Realized by |
| -- | ------- | -------- | ----------- |
| `BSVC1` | **Change alignment** | A requirement walked top-down through the layers, each one changed or explicitly declared unchanged, built directly, previewed for the Requester's confirmation with a picture of what changed, drawn from the branch, its realization handed to the delivery framework, which owes back a specification per component and a declared place for each section of the technical description, and opened as a pull request whose merge lands it. A project still proving it is worth building runs it lighter — one scope document, draft layers, a small test budget and every shortcut owed — until a trigger hardens it; a question only running code can answer gets a spike first | [`ACMP1`] The skill corpus, [`ACMP14`] The preview generator |
| `BSVC2` | **Subject discovery** | A company or an application turned into canvases, a strategy and, where one already runs, a described estate, each confirmed before the next begins | [`ACMP1`] The skill corpus, [`ACMP14`] The preview generator |
| `BSVC3` | **Model validation** | Mechanical proof that references resolve, identifiers are never reused, links point at something, and every defining document declares how far it has been validated, offline and with no plugin | [`ACMP2`] The link checker, [`ACMP3`] The element-ID validator, [`ACMP4`] The model parser, [`ACMP13`] The prose validator |
| `BSVC4` | **Decision and scope recording** | A durable record of what changed and why — the scope document, who confirmed what it claims, and the pull request that landed it — and of the calls too small to be initiatives | [`ACMP1`] The skill corpus |
| `BSVC5` | **Method distribution** | An installable plugin, and a scaffold that is a working project on its first commit: thirteen files, every one of them used | [`ACMP8`] The scaffold, [`ACMP9`] The asset library, [`ACMP10`] The plugin package, [`ACMP11`] The skills installer |
| `BSVC6` | **Restatement and learning** | A model that stopped reading as a description of today turned back into one, and what the method failed to cover captured before it evaporates | [`ACMP1`] The skill corpus |
| `BSVC7` | **Reading beyond the repository** | Answers a table cannot give, such as what a change would touch and what names no realizing artifact, plus a portal generated on request, the whole model on one self-contained page with none of its notation, and a brief for one question, converted to PDF by the agent when a reader asks | [`ACMP5`] The model reader, [`ACMP6`] The brief generator, [`ACMP16`] The overview generator |
| `BSVC8` | **Public guidance** | Why the method exists and what it does for somebody who has never heard of it, shown more than told — the loop to step through, an example preview to select things in, a two-minute narrated film, and where everything is kept in a repository — with the install steps, for the reader who has not adopted anything yet | [`ACMP12`] The guidance site |

Two ways in, one model. `BSVC1`, `BSVC2` and `BSVC6` are the guided route:
the independent builder explains the business and the agent runs the method.
`BSVC3` and `BSVC7` serve the expert route without an agent in the loop: an
enterprise architect navigates the standard structure directly, and the
validators and readers answer to them too.
