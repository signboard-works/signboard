# Platform

| | |
|---|---|
| **Status** | In review |
| **Proof of concept version** | V2.17 |
| **Last reviewed** | 2026-12-18 |

How the proof of concept stores and saves data, signs people in and handles files, and which of its shortcuts Signboard should not copy.

## Data and saving

- **One JSON document for the whole business,** in one database row with one revision number.
    - Every change saves the whole document about a third of a second later.
    - The server only accepts the save if the revision hasn't moved.
- **Conflicts pause the screen.** If another computer saved first, the screen is paused with "Another computer saved a newer revision. Your changes were not written over it", and the user is offered a download of their unsaved copy.
- **Polling for changes.** Every 20 seconds each screen checks the revision. If it has moved, the screen pauses and asks the user to reload, naming any customer responses that arrived.
- **Autosave everywhere.** Records save as people type ("changes save automatically"), with no Save buttons. Leaving the page with unsaved changes asks for confirmation.

## Sign-in and staff

- **Email and password.** Each account must match one active staff record, with a display name and a role.
- **Roles are displayed but not enforced** in the app. The server's row security protects the data.

## Files

- **One private bucket,** with each file stored under the hash of its content. Files are never overwritten, and duplicates are stored once.
- **Integrity checks.** Every download is checked against its size and hash.
- **Limits:** 50 MB per file, 40 MB per imported email.
- **Never cleaned up.** Removing a file's reference leaves the file in storage.

## Customer links

Quote acceptance and proof approval use the same pattern:

- **Tokens:** a random token in the link, after the `#`, so it never reaches the server's logs. The server stores only its hash.
- **Expiry and replacement:** each link has an expiry date, and issuing a new link replaces the old one.
- **The customer's page calls only two server functions,** which accept the token: one to read the quote or proof, one to respond.

## What not to copy

| Shortcut | Why not | Signboard instead |
|---|---|---|
| One document and one revision for the whole business | Any two people editing anything block each other | A revision per object ([ADR 0031](../../engineering/decisions/0031-concurrency.md)) |
| Polling and a "reload" pause | Interrupts work, and is slow to show changes | Live updates ([ADR 0032](../../engineering/decisions/0032-events-webhooks-live-updates.md)) |
| Mailbox, website and folder sync running in a staff member's browser | Stops when nobody has the page open | Background jobs ([ADR 0034](../../engineering/decisions/0034-background-work.md)) |
| Numbers worked out by the browser (highest number plus one) | Two people can get the same number | Not yet decided: document numbers are decision [#63](https://github.com/signboard-works/signboard/issues/63) |
| Money as floating-point numbers, tax on the subtotal | Rounding errors; cents that don't add up | `Money` and tax per line ([ADR 0036](../../engineering/decisions/0036-money-tax-and-time.md)) |
| Each product type written as its own code | A new product means new code | Configurable pricing templates ([ADR 0006](../../engineering/decisions/0006-configuration-over-customisation.md)) |
| Statuses as free text; "assigned to" and "who did it" as free text | No state machine, no accountability | Users and memberships; the audit trail ([ADR 0019](../../engineering/decisions/0019-audit-trail.md)) |
| Setup fees in the price but not the cost | Overstates margin | To be decided in the pricing engine design |
| Price overrides that stay fixed when size or quantity change | Silently wrong prices | To be decided in the pricing engine design |
| Email and Outlook files read by hand-written code in the browser | Untrusted input in the browser | Maintained libraries in a background job, with malware scanning ([ADR 0027](../../engineering/decisions/0027-file-storage.md)) |
| Customer link tokens made in the browser | The server should own its secrets | Tokens made on the server |
| The business's name, mailbox, file paths and branding in the code | Single business only | Configuration per business ([ADR 0006](../../engineering/decisions/0006-configuration-over-customisation.md)) |
| "Send" as a draft in the user's email program | Nothing is recorded or tracked | Email with delivery events ([ADR 0023](../../engineering/decisions/0023-email-sending.md)) |

## Raised by this page

Nothing new. Everything here is covered by an ADR, will be decided in the pricing engine design, or is decision [#63](https://github.com/signboard-works/signboard/issues/63) (document numbers).
