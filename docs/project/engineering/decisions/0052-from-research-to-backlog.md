# 0052. From research to backlog

| | |
|---|---|
| **Status** | Proposed |
| **Date** | 2026-12-19 |
| **Deciders** | Stuart Meeks |

## Context

Signboard now has research to work from: the design partner shop's own proof of concept, described in [Research](../../research/index.md). It also has a [product map](../../product/map.md) with thirteen product areas, each with a PRD that is still a skeleton.

[ADR 0011](0011-documentation-first.md) says nothing is built without an approved story and design document, and [ADR 0040](0040-backlog-and-issues.md) says specs live in the docs and work lives in GitHub issues. Neither says how a research finding becomes a story, when a story counts as agreed, or when the issues for it appear.

To set priorities, the maintainer also needs to see what each story depends on. Most stories rest on the platform the ADRs describe (tenancy, sign-in, money, the audit trail, documents and PDFs), but that platform is spread across fifty ADRs, not listed as pieces that can be built and depended on. Without that list, it is hard to see which foundation unblocks the most work, or which stories could be built now.

## Decision

We will move work through four stages, record each story's source and dependencies in its PRD, list the foundations on a page of their own, and mirror the stages and dependencies on the project board.

### The pipeline

```mermaid
flowchart LR
  R[Research] -->|question for a business| Q[Open questions]
  R -->|choice for the maintainer| D[Decision issue]
  R -->|something Signboard should do| S[Proposed story]
  Q -->|answer| S
  D -->|decision| S
  S -->|approved| G[Design doc]
  G -->|approved| F[Feature issues]
  F --> C[Code]
```

| Stage | What happens | Where it is written |
|---|---|---|
| **Research** | Evidence is gathered and described | [Research](../../research/index.md) |
| **Requirements** | Findings become stories; questions are answered and decisions made | PRDs, [open questions](../../product/open-questions.md), decision issues |
| **Design** | Approved stories get a design document | Design documents and ADRs |
| **Build** | Approved designs become Feature issues, then code | Issues, pull requests |

### From research to stories

A review of research sorts every finding into one of three kinds:

- **A question only a business can answer** goes in [open questions](../../product/open-questions.md).
- **A choice only the maintainer can make** becomes a GitHub issue with the `decision` label, settled in an ADR or PRD by the pull request that closes it.
- **Something Signboard should do** becomes a **Proposed** story in the PRD of its product area.

Each research page lists what it raised: open questions, decision issues and story IDs. A story can be traced back to its research, and research forward to its stories.

### Stories

Every story has:

- **An ID**, given when the story is written: the area's four-letter code and a number, such as `QUOT-012` ([product map](../../product/map.md#product-areas)). An ID is never reused.
- **A status:**
    - **Proposed:** written down, not yet agreed.
    - **Ready for review:** acceptance criteria complete, and nothing in Depends on still open.
    - **Approved:** agreed by the maintainer.
- **Source:** the research page, open question or person it came from.
- **Depends on:** only what blocks it:
    - foundations, from the [foundations page](../architecture/foundations.md);
    - other stories, by ID;
    - open questions or decision issues. A story cannot be Ready for review while any of these is open.

A PRD's status follows its stories: Draft while any story is Proposed, In review once all are Ready for review, Approved once all the stories for its phase are Approved.

**An approved story changes only through a pull request that says why.** When a review of research finds that something has changed under an approved story, for example in a new version of the proof of concept, it raises an open question or a decision issue. It never edits the story directly.

### The approval gate

A pull request that moves stories or a design document to Approved needs the maintainer's review and approval. Such pull requests are excluded from the standing permission to merge documentation pull requests ([ADR 0041](0041-coding-with-ai.md#review-in-layers)), because approving requirements is the maintainer's decision. Writing or changing Proposed stories is ordinary documentation work.

### Foundations

The [foundations page](../architecture/foundations.md) lists each foundation once:

- the ADRs it comes from;
- its status: Not designed, Designed or Built;
- its design document;
- the stories that depend on it.

A story's Depends on names foundations by their entry on that page. Foundations that people use directly, such as signing in, managing members and roles, or viewing the audit trail, are described by stories in the [Platform](../../product/platform.md) PRD. Purely technical foundations, such as the `Money` type or the job queue, are specified by numbered, testable requirements in their design document, and their tests name those requirements the way story tests name stories ([ADR 0012](0012-testing.md)). [ADR 0011](0011-documentation-first.md) accepts these requirements in place of stories for such foundations.

### Issues

- **Design.** When a PRD has approved stories for a phase, a **Task** issue is opened for their design document: "Design doc: sales orders (ORDR-001 to ORDR-015)". Each foundation gets a design Task the same way.
- **Build.** When a design document is approved, a **Feature** issue is opened for each story it covers, or for a small group of stories that only make sense shipped together. Each foundation gets its own Feature issue. Feature issues are sub-issues of their design Task, so the board shows a design with its stories under it.
- **Dependencies.** A Feature issue gets GitHub's native **blocked by** links to the Feature issues of the foundations and stories in its Depends on. The PRD is the source; a pull request that changes a story's Depends on also updates the links.

This refines [ADR 0040](0040-backlog-and-issues.md), which said issues are created when a phase starts: design issues appear when stories are approved, and Feature issues when their design is approved.

### The board

- A **Stage** field with the values Research, Requirements, Design and Build. Every issue has a stage.
- A **Pipeline** view, grouped by stage. Blocked issues carry GitHub's blocked badge, so filtering them out shows what can be built now.
- Status and Phase are unchanged, and the maintainer still sets the order of work ([ADR 0040](0040-backlog-and-issues.md#the-board)).

### Seeing what to build first

- Each foundation's entry shows how many stories depend on it. That is the strongest signal for what to build first.
- Each PRD gets a small Mermaid map of its stories and the foundations they depend on, once it has stories.
- When there are enough stories to make it worthwhile, a script can build one map for the whole site from the Depends on lines.

## Options considered

1. **Stories and their dependencies in the PRDs, mirrored on the board as blocked-by links.** One source of truth for what to build; the board shows the order and what is blocked. Keeping the links in step is manual until a check exists. **Chosen.**
2. **Stories as GitHub issues from the start.** The board would show every story, but issues would hold requirements, which [ADR 0040](0040-backlog-and-issues.md) rules out: two sources of truth drift apart.
3. **A separate requirements or roadmap tool**, such as Jira or Linear, holding stories and dependencies. Better at dependency graphs, but not public ([ADR 0013](0013-work-in-the-open.md)), another place to look, and another copy of the requirements.
4. **Dependencies in the PRDs only, not on the board.** Simpler, but the board could not show which work is blocked, which is what the maintainer needs to set priorities.

## Consequences

- The PRD template gains the status, Source and Depends on fields for each story.
- A [foundations page](../architecture/foundations.md) is added, starting with every foundation Not designed.
- The board gains the Stage field and the Pipeline view, and existing issues are given a stage.
- The `contribute` skill gains steps for turning research into stories, and approved designs into issues.
- [ADR 0011](0011-documentation-first.md) accepts numbered design requirements in place of stories for technical foundations. [ADR 0040](0040-backlog-and-issues.md) now refers here for when issues are created and for the Stage field. [ADR 0041](0041-coding-with-ai.md) now says approval pull requests always wait for the maintainer.
- Keeping blocked-by links in step with Depends on is manual. If they drift, a CI check that compares the two is the follow-up.
