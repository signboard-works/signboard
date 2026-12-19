# Quotes

| | |
|---|---|
| **Status** | In review |
| **Proof of concept version** | V2.17 |
| **Last reviewed** | 2026-12-18 |

Quotes, the quote document, customers, and how a customer accepts a quote online. How lines are priced is on [Pricing](pricing.md).

## The quote

| Field | Meaning |
|---|---|
| Number | A whole number, shown as `#1234`, carrying on from the business's current system |
| Title | The project, such as "Shopfront signage". Required. |
| Customer | Required before quoting |
| Date | The date it was created |
| Calculation mode | Reference or improved (see [Pricing](pricing.md)) |
| Customer notes | Printed on the quote |
| Lines | In an order staff set by dragging, or with the keyboard |
| Enquiry | The [enquiry](enquiries.md) it came from |

**Statuses:**

- **Draft:** a new or duplicated quote.
- **Reissue required:** set automatically when a quote with an open online link changes.
- **Converted · Locked:** once it becomes a sales order.

There is no Sent, Declined, Lost or Expired status.

**No versions.** A quote is edited in place, even after it was sent. The way to start again is "Duplicate as new quote", which copies everything except the enquiry link, the acceptance and the lock, and reprices the lines at today's rates. The new-quote dialog promises "30-day validity", but a quote has no expiry date.

## Editing lines

- Each line opens in its own editor, with the price shown as it changes and saved automatically.
- Lines can be added from the product list, copied, removed (after a confirmation) and reordered by dragging or with the arrow, Home and End keys. Movement respects the reduced-motion setting.
- A line can't be sent or converted until it is complete. What "complete" means depends on the kind of line (see [Pricing](pricing.md#line-types)):
    - a design line needs at least 30 minutes of design time;
    - a line that needs installation needs installation hours;
    - a line cut on the CNC or laser needs cutting time;
    - a laser line needs the laser-safe confirmation.

## The quote document

A web page printed to PDF from the browser. It shows:

- the business's name;
- "Quotation", the number and date;
- "Prepared for" the customer, and the title;
- each line's name, generated description, notes, quantity, unit price and total before tax;
- the subtotal, GST and total;
- the customer notes;
- the terms.

**Missing:** the customer's address and contact, a valid-until date, deposit and payment details.

The terms are fixed wording:

- valid for 30 days;
- approval authorises work to start;
- design work done is chargeable whether or not the job goes ahead;
- payment is due on completion.

**Sending is manual.** "Email draft" copies a subject and message to paste into the user's email program, and the user attaches the PDF. Nothing records that the quote was sent.

## Online acceptance

### Issuing a link

Staff issue a private link from the quote, giving:

- a nominated recipient (defaulting to the customer's contact);
- their email;
- the terms and conditions to show, up to 6,000 characters.

The quote must be complete and its total above zero. When the link is issued:

- **The server freezes a copy** of every line's price and description. The customer sees that copy, not the live quote.
- The link **lasts 30 days**. A new link replaces any earlier one, and staff can revoke a link.
- Staff copy the link, or open an email draft that contains it and asks the recipient not to forward it.
- If the quote changes, or any catalogue rate changes, the quote becomes "Reissue required" and staff are asked to issue a new link.

### What the customer sees

- **The quote:** quote number, title, who it was prepared for, the nominated recipient, the quote date and "valid until".
- **The lines:** name, description, quantity, unit price and total, then the notes and terms.
- **Totals:** subtotal, GST and total.
- **Print:** a print or save-as-PDF button.

### How the customer responds

The customer must give their full name, and can add a purchase order number and a comment. Then they choose one of three responses:

- **Accept.** The customer first ticks "I have reviewed the quotation and its terms and conditions, and I am authorised to accept it on behalf of the customer", then confirms the total including GST.
- **Request changes.** A comment is required.
- **Decline.** After a confirmation.

**After responding:**

- **Receipt:** the customer sees their decision, name and time. On acceptance it also shows the sales order number and PO.
- **On acceptance, the server locks the quote and creates the sales order.** The printed quote then shows the accepted terms and a record of who accepted, when, the PO and the sales order number.
- **If the connection drops while responding,** the page checks whether the response was recorded before offering to try again.

**How staff find out:** a banner the next time their screen checks for changes (within 20 seconds), and a "Recent customer quote responses" list on the dashboard. There is no email.

## Customers

A customer has a company name, one contact name and an email. A customer created from an enquiry also gets a phone number and address, which the customer form never shows. There are no other contacts, addresses, payment terms or notes, and no page listing a customer's quotes and orders.

- The customer list can be searched by name, contact and email, and each row has "New quote".
- When a quote is converted, a copy of the customer is kept with it, so later changes to the customer don't change what was agreed.

## Dashboard

- **A greeting** and "New quote".
- **Tiles:** draft quotes, the value of all quotes (converted ones included), sales orders, and active production jobs.
- **Recent quotes**, and the latest customer responses.

## Rules worth keeping

- **Freeze what the customer sees** when the link is issued; the customer responds to that copy.
- **Store the terms the customer accepted** with the acceptance, word for word.
- **Acceptance needs a named person** who confirms they are authorised. Request changes needs a reason.
- **The private link keeps its token out of server logs,** and is stored only as a hash.
- **Cost and margin are for staff only.**

## Raised by this page

- Open questions [20](../../engineering/requirements/open-questions.md) (versions), [28](../../engineering/requirements/open-questions.md) (customer details) and [31](../../engineering/requirements/open-questions.md) (hearing about responses).
- Decision [#63](https://github.com/signboard-works/signboard/issues/63): document numbers.
