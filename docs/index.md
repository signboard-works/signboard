# Signboard

Open-source job management, built for sign and print shops and open to any made-to-order business: quotes, sales orders, jobs, a production kanban, invoices and accounting sync.

In a small business that makes things to order, the people do the skilled work and the software does the rest: the typing up, copying across, checking, chasing and remembering. Signboard takes over as much of that routine work as it can, and people stay in charge of anything that matters.

Signboard is being **documented before it is built**. This site holds the product requirements, technical design and architecture decisions that the code will follow, and a journal of how it is being built.

## Where to start

| Tab | What it holds | For |
|---|---|---|
| **Overview** | This page, the [vision](project/vision.md), the [glossary](project/glossary.md) of Signboard's terms and trade terms, and [how we work](project/how-we-work/index.md) | Anyone who wants to know what Signboard is, why, and how it is being built |
| [**Research**](project/research/index.md) | What we learn from outside Signboard, starting with the design partner shop's own proof of concept. Evidence, not decisions | Anyone shaping the requirements |
| [**Product**](project/product/index.md) | The [product map](project/product/map.md) and the requirements (PRDs) for each area of Signboard | Anyone asking "what will Signboard do?" |
| [**Engineering**](project/engineering/index.md) | Architecture, design documents and architecture decisions (ADRs) | Contributors, and anyone asking "why did we build it this way?" |
| [**API reference**](api/index.md) | The public API's conventions, then one page per module | Integrators and front-end developers |
| [**Journal**](project/journal/index.md) | A dated record of how Signboard is being built with AI assistance, mistakes included | Anyone curious about the process |

## Document status

Every document carries a status in its header:

- **Draft**: being written; expect change.
- **In review**: complete enough for feedback.
- **Approved**: agreed; changes go through a pull request with a reason.
- **Superseded**: replaced by a newer document, which it links to.

## Contributing to the docs

Docs change through pull requests, exactly like code. Every page has an edit link to its source on GitHub, and templates for new documents are in [`docs/project/how-we-work/templates/`](https://github.com/signboard-works/signboard/tree/main/docs/project/how-we-work/templates).
