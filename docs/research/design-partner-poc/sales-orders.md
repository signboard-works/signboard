# Sales orders

| | |
|---|---|
| **Status** | In review |
| **Proof of concept version** | V2.17 |
| **Last reviewed** | 2026-12-18 |

How an accepted quote becomes a sales order, and how the order tracks changes against what the customer approved.

## Converting a quote

A sales order is created in one of two ways:

- **Online:** when the customer accepts the quote online (see [Quotes](quotes.md#online-acceptance)).
- **By hand:** staff choose "Lock the approved quotation", confirm that the customer has approved the quote, and can enter the customer's PO. Nothing records how the customer approved it (phone, email or in person).

Conversion:

- gives the order **the quote's number**: quote 1234 becomes SO-1234;
- freezes each line's price breakdown and description;
- keeps a copy of the customer and of the approved totals;
- locks the quote, which can no longer be edited, only duplicated;
- revokes any open online link.

One quote makes at most one sales order. A customer can't accept only some lines.

## The sales order

| Field | Meaning |
|---|---|
| Number | `SO-` and the quote's number |
| Job title | Editable |
| Customer | Fixed at conversion; can't be changed |
| Customer PO / reference | Entered at conversion or later |
| Required completion | A date |
| Priority | Low, Normal, High or Urgent |
| Assigned to | Free text |
| Internal production instructions | Shown on every job of the order |
| Customer notes | Printed |
| Status | Confirmed (on creation), On hold, In progress, Completed or Cancelled |

The sales order document says "Sales order", the original quote number, the PO and the required completion date, and ends "Payment due on completion. This is not a tax invoice."

## Variations

The order's lines stay editable, even once it is completed or cancelled. Each line shows where it came from:

- **From approved quote:** unchanged since conversion.
- **Variation:** changed since conversion.
    - Changing the name or notes keeps the approved price.
    - Changing anything that affects price **reprices the line at today's catalogue rates**.
- **Additional product:** added after conversion.

The order shows the **original approved total** and the **net variations** (the current total less the approved total), before tax. Variations don't need the customer's approval, and no document asks for it.

## Jobs from the order

Each line of the order can become one production job, created line by line or all at once (see [Jobs and kanban](jobs-and-kanban.md)). A cancelled order can't have new jobs.

## Rules worth keeping

- The sales order keeps what the customer approved, and shows every change against it.
- The customer's PO is captured when the order is created.
- Due date, priority, assignee and production instructions belong to the order, and its jobs inherit them.

## Raised by this page

- Open questions [8](../../engineering/requirements/open-questions.md) (deposits and payment terms), [18](../../engineering/requirements/open-questions.md) (rate changes) and [29](../../engineering/requirements/open-questions.md) (approving variations).
- Decision [#63](https://github.com/signboard-works/signboard/issues/63): document numbers.
