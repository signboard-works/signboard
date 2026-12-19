# Design partner proof of concept

| | |
|---|---|
| **Status** | In review |
| **Proof of concept version** | V2.17 |
| **Last reviewed** | 2026-12-18 |

The design partner shop's owner has built a proof of concept of their own business system with an AI coding tool, and keeps building it. It shows, in working software, what someone who runs a sign shop wants from a system like Signboard. These pages describe what it does and what that tells us.

## How to read these pages

- **Evidence, not a spec.** A behaviour described here is something the proof of concept does, not something Signboard will do. Signboard's behaviour is decided in the PRDs, design documents and ADRs ([ADR 0011](../../engineering/decisions/0011-documentation-first.md)).
- **Pinned to a version.** Each page says which version it describes. The proof of concept keeps changing, so we review it again from time to time and record what moved in the [review log](#review-log).
- **Read from the code.** The reviews read the proof of concept's code; they don't use its data. No business, staff or customer details and no prices appear on these pages ([ADR 0013](../../engineering/decisions/0013-work-in-the-open.md)).
- **Questions and decisions live elsewhere.** Each page ends with the [open questions](../../engineering/requirements/open-questions.md) and decision issues it raised (see [Research](../index.md#from-research-to-requirements)).

## What it is

- **A single-page web app** of about 7,700 lines of plain JavaScript, at version 2.17. Comments in the code date each feature: sales orders in V1.25, jobs in V1.26, online proof approval in V2.02, autosave in V2.03 and online quote acceptance in V2.05. It was built feature by feature, for real use.
- **Hosted services:** sign-in, the database, file storage and a few server functions on Supabase; static hosting on Cloudflare; Microsoft Graph to read the business's shared mailbox.
- **Data:** the whole business is one JSON document in one database row, with one revision number, saved whole after every change (see [Platform](platform.md)).
- **A pilot.** It runs on test data, alongside the business's current system. It has no invoicing.
- **Started as a copy of the current system.** Every quote can be priced the current system's way ("reference") or the owner's corrected way ("improved"), so the owner has checked the current system's pricing in detail and found faults in it (see [Pricing](pricing.md)).

It is more careful than most AI-built prototypes:

- private customer links with the token kept out of server logs and stored only as a hash
- a strict content security policy
- files checked against their hash on download, and uploads checked by their content
- a keyboard alternative to every drag
- never overwriting a file a person has changed

Those choices tell us what the owner will expect of Signboard.

## The pages

| Page | What it covers |
|---|---|
| [Enquiries](enquiries.md) | Capturing new work from email, the website and the phone, before it becomes a quote. The proof of concept opens on this page. |
| [Pricing](pricing.md) | The catalogue (materials, labour, machines, products) and how each kind of quote line is priced |
| [Quotes](quotes.md) | Quotes, the quote document, customers, and online acceptance by the customer |
| [Sales orders](sales-orders.md) | Converting an accepted quote, and tracking variations against what was approved |
| [Jobs and kanban](jobs-and-kanban.md) | One job per sales order line, the production board and its columns |
| [Proofs](proofs.md) | Artwork proof versions and online approval |
| [Site surveys](site-surveys.md) | Photos of the site, marked up with hand-entered measurements |
| [Job folders](job-folders.md) | A folder per job in the business's synced file storage |
| [Platform](platform.md) | Data, saving, sign-in, files and security, and what not to copy |

## What it tells us

1. **Enquiries come first.** The proof of concept opens on Enquiries: "your first step: capture, review and quote new work". Signboard has no enquiries PRD yet.
2. **The pipeline matches Signboard's, with a step in front:** enquiry → quote → sales order → jobs → invoice.
3. **The customer's online acceptance creates the sales order.** The customer names themselves, adds an optional PO and confirms they are authorised to accept; the quote locks and the sales order is created at once.
4. **Sales orders track variations:** each line is marked as approved, varied or added, and the order shows the approved total against the net change.
5. **The board's columns are machine and process queues** (three print queues, CNC, laser, panel mount, installations, invoice and so on), and a job is in one column at a time.
6. **Proofs are a complete workflow:** versions, an online approval link, a checklist the customer must tick, and a new proof required when the order line changes.
7. **Pricing is products built from components:** materials by area, labour by area or time, machines by time with setup and minimums, a complexity multiplier, and installation pooled into one call-out per visit.
8. **It needs things Signboard hasn't planned:** site surveys, job folders in the business's file storage, and capturing enquiries from a mailbox and a website form.
9. **Sending is still manual.** Every "send" opens a draft in the user's email program, and nothing records that it was sent. Signboard's email delivery ([ADR 0023](../../engineering/decisions/0023-email-sending.md)) remains a real difference.
10. **Customers are simple:** a company name, one contact and an email. No contact list, addresses or payment terms.

## Where it differs from Signboard's plans

These are differences at V2.17, not decisions. Each is settled in a PRD or ADR, through an open question or a decision issue.

| Topic | Proof of concept | Signboard's plans |
|---|---|---|
| Quote revisions | Edited in place; duplicated to start again | A sent quote is never edited; it is revised as a new version ([Quotes PRD](../../engineering/requirements/prd-quotes.md)) |
| Numbering | Quote, sales order and job share one sequential number (quote 1234, sales order SO-1234, job J-1234-03) | Random object IDs ([ADR 0017](../../engineering/decisions/0017-object-ids.md)) |
| Production flow | One column per job, moved by hand; columns are machine queues | Work routed through work centres ([Jobs PRD](../../engineering/requirements/prd-jobs-kanban.md)) |
| Proof approval and production | Independent: a job can go to print with an unapproved proof | Not yet decided |
| Draft prices | Reprice live whenever a catalogue rate changes | Not yet decided |
| Sales order line edits | Reprice the line at today's rates | Scope and price frozen ([Sales orders PRD](../../engineering/requirements/prd-sales-orders.md)) |
| Tax | 10% on the document subtotal | Per line, rounded per line ([ADR 0036](../../engineering/decisions/0036-money-tax-and-time.md)) |
| Names | Trade terms in the model ("substrate", "vinyl") | Trade-neutral names ([ADR 0049](../../engineering/decisions/0049-scope-made-to-order-businesses.md)) |

## Review log

| Date | Version | What changed | Pull request |
|---|---|---|---|
| 2026-12-18 | V2.17 | First review of the whole proof of concept | [#67](https://github.com/signboard-works/signboard/pull/67) |
