# Research

What we have learned from outside Signboard's own documents: the tools businesses use today, and what they tell us about what Signboard needs. Research is evidence, not a decision. What Signboard does is decided only in the [requirements](../product/index.md), [design documents](../engineering/design/index.md) and [ADRs](../engineering/decisions/index.md) ([ADR 0011](../engineering/decisions/0011-documentation-first.md)).

| Section | What it holds |
|---|---|
| [Design partner proof of concept](design-partner-poc/index.md) | What the design partner shop's own proof of concept does, one page per area, and how it changes over time |

## From research to requirements

Research raises questions, decisions and requirements, and each has one home ([ADR 0052](../engineering/decisions/0052-from-research-to-backlog.md#from-research-to-stories)):

- **Questions only a business can answer**, such as how it prices or how its customers approve proofs, go in [open questions](../product/open-questions.md). The answer is recorded there, then written into the PRD it affects.
- **Choices only the maintainer can make** about Signboard, such as whether to add a module, become GitHub issues with the `decision` label ([ADR 0040](../engineering/decisions/0040-backlog-and-issues.md)). The decision is recorded in an ADR or PRD, and the pull request that records it closes the issue.
- **Something Signboard should do** becomes a Proposed story in the PRD of its product area, with the research page as its Source.

```mermaid
flowchart LR
  R[Research page] -->|question for a business| Q[Open questions]
  R -->|choice for the maintainer| D[Decision issue]
  R -->|something Signboard should do| S[Proposed story]
  Q -->|answer| P[PRD or design doc]
  D -->|decision| A[ADR or PRD]
```
