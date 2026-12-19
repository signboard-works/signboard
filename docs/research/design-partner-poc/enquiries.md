# Enquiries

| | |
|---|---|
| **Status** | In review |
| **Proof of concept version** | V2.17 |
| **Last reviewed** | 2026-12-18 |

An enquiry is a request for work before it is a quote. The proof of concept opens on its enquiries page, headed "Your first step: capture, review and quote new work". Quick capture matters more than complete data: a title is the only required field.

## The enquiry

| Field | Meaning |
|---|---|
| Number | `E-1001`, `E-1002` and so on |
| Title | "Project / enquiry title". The only required field. |
| Company, contact, email, phone | Free text. Copied from the customer when one is linked. |
| Customer | Optional link to an existing customer |
| Project requirements | What the customer described, as multi-line text. For an email, its body. |
| Site address | Where the work is |
| Required by | The customer's deadline |
| Follow up on | A date to follow up. "Due" means active with a follow-up date of today or earlier. |
| Assigned to | Free text, not a staff member |
| Internal notes | Append-only, timestamped call or follow-up notes, labelled "not on customer quote". No author is recorded. |
| Quote | The quote created from it |
| Imported email | The original email file and its attachments, when the enquiry came from an email |

**Sources:** email, phone, website, other. Phone is the default for an enquiry typed in by hand.

**Statuses:** New, Awaiting information, To quote, Quoted, Quote changes requested, Accepted, Closed / Declined. Staff can choose New, Awaiting information, To quote and Closed / Declined. Once a quote is linked, the quote drives the status and the status can't be changed by hand. Closing asks for confirmation and keeps the enquiry in a searchable archive; enquiries are never deleted.

## The enquiries page

- Tiles for New, To quote, Awaiting information and Follow-ups due.
- Filter tabs for each status, Active (not quoted, accepted or closed), Follow-up due and All.
- A search across number, title, company, contact, email, phone, source, description and status. Newest first.
- A list beside the selected enquiry's details.
- A count of new enquiries beside "Enquiries" in the navigation.
- "Reply" opens a reply in the user's email program; nothing is recorded against the enquiry.

## From enquiry to quote

1. The proof of concept suggests a customer: one whose email matches the enquiry's, or whose name matches its company, if exactly one does.
2. A person must confirm the suggestion, choose another customer, or create a new customer from the enquiry's details.
3. A draft quote is created with the enquiry's title and customer, and the enquiry becomes Quoted.
4. The enquiry's requirements, site details and notes **stay internal**: they never print on the quote. They show on the quote and the sales order as a "Linked enquiry" card.

One enquiry leads to at most one quote. Duplicating the quote doesn't carry the link.

## Capturing email

Email can become an enquiry in three ways. Each keeps the original email and every attachment, and duplicates are recognised by the email's Message-ID.

1. **Drop, browse or paste.** A drop zone takes one Outlook `.msg` or `.eml` file at a time, up to 40 MB, or pasted email text. The sender, subject, date, body and attachments fill in a new enquiry for review. A file that can't be read still keeps the original, with the title taken from the file name.
2. **Browse the mailbox.** A read-only view of the business's shared Microsoft 365 inbox, 20 messages at a time, with "Create enquiry" on each. Already-imported messages are marked.
3. **Capture automatically.** Every minute, new messages in the inbox become enquiries if their subject matches a rule:
    - a subject prefix the business chooses; or
    - a word such as quote, quotation, enquiry, RFQ or "request for pricing", and none such as invoice, receipt, newsletter or confirmation.

    Replies, forwards, drafts, out-of-office replies and bounces are always skipped. The Reply-To address is preferred to the From address, which matters for website forms that send email. A customer is linked only when exactly one customer has the sender's email.

Mailbox access signs in to Microsoft as the shared mailbox (read-only mail permission) and lasts about an hour. Automatic capture only runs while a staff member keeps the page open ("keep one computer connected").

## Website enquiries

The business's website form feeds a queue on the server. The proof of concept checks it every minute while someone has the enquiries page open, and creates a Website enquiry for each new submission, with the submission's time. It links a customer by email, as for email capture. Two submissions from the same person become two enquiries.

## Rules worth keeping

- Capture first, complete later: only a title is required.
- Suggest a customer only on a single exact match, and make a person confirm it before quoting.
- What the customer asked for stays internal; the quote says what the business is offering.
- Keep the original email and attachments alongside what was read from them.
- Never interrupt someone mid-edit: background capture waits until nobody is editing.

## Raised by this page

- Open questions [27](../../engineering/requirements/open-questions.md) (how enquiries arrive) and [7](../../engineering/requirements/open-questions.md) (the website).
- Decisions [#64](https://github.com/signboard-works/signboard/issues/64) (an enquiries module) and [#66](https://github.com/signboard-works/signboard/issues/66) (when to plan mailbox and website capture).
