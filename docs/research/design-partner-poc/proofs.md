# Proofs

| | |
|---|---|
| **Status** | In review |
| **Proof of concept version** | V2.17 |
| **Last reviewed** | 2026-12-18 |

Artwork proofs sent to the customer for approval before production. Proofs belong to a [job](jobs-and-kanban.md).

## Proof versions

- Each version is one uploaded file: PDF, JPG, PNG or WebP, up to 50 MB. The file's content must match its type.
- Each upload is the next version (V1, V2…) and starts as Draft. It keeps a copy of the job's specification (name, description, quantity), which is what the customer sees.
- Only the latest version can be acted on. Older versions show as **Superseded** and can still be viewed.
- No upload is allowed on a cancelled job or order.
- For a PDF, staff can add a preview image for the board's thumbnail. The PDF stays the actual proof.

### Statuses

- **Stored:** Draft, Awaiting review, Approved, Changes requested.
- **Worked out from the job:**
    - **Superseded:** a newer version exists.
    - **Reproof required:** the order line's specification changed after the proof was uploaded. Only a new upload clears it; acknowledging the job's change doesn't. So an approved proof becomes "Reproof required" when the order changes.

## Asking for approval

Staff create an online review link for a named approver (defaulting to the order's customer contact):

- The link **lasts 14 days**. A new link replaces the old one, and staff can revoke it while it is awaiting review.
- Staff copy the link, or open an email draft that contains it. The system sends no email.
- Staff can also **record a decision received some other way**, such as by email. A reference is required: the reply or the approval wording.

## What the customer sees

- The artwork, with zoom and download, and the warning that "colours displayed on screen may differ from the finished product".
- The version, the nominated approver, and the job's frozen description and quantity.
- **A checklist they must tick before approving:**
    - spelling and grammar;
    - colours and design;
    - quantity and sizes (if indicated).
- "Approval confirms that you have reviewed this artwork version and authorise it to proceed as shown."
- **Request changes,** with a description of what to change (required).
- After responding, a receipt with the decision and time. If the connection drops, the page checks whether the response was recorded before offering to try again.

The customer can't mark up the artwork.

## The timeline

Every proof has a timeline:

- uploaded;
- review requested;
- approved;
- changes requested;
- internal comments.

The customer sees only the events that aren't internal. Who did each thing is plain text ("Staff", or the approver's name), not a person in the system.

## What approval doesn't do

Approval doesn't move the job, release it to production, or tell anyone. A job can be moved to a print column with an unapproved or out-of-date proof. The only link between them is the proof status shown on the card.

## Rules worth keeping

- One proof file per version; only the latest can be approved.
- A change to the specification after a proof means a new proof.
- The customer approves against a checklist, and must say why when asking for changes.
- An approval received outside the system is recorded with evidence.

## Raised by this page

- Open questions [4](../../engineering/requirements/open-questions.md) (proof rounds and approval today), [23](../../engineering/requirements/open-questions.md) (blocking production), [24](../../engineering/requirements/open-questions.md) (which changes need a new proof) and [32](../../engineering/requirements/open-questions.md) (approvers and markup).
- Decision [#65](https://github.com/signboard-works/signboard/issues/65): a proofs PRD.
