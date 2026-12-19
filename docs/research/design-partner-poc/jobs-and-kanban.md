# Jobs and kanban

| | |
|---|---|
| **Status** | In review |
| **Proof of concept version** | V2.17 |
| **Last reviewed** | 2026-12-18 |

Production jobs, created from sales order lines, and the board they move across.

## Jobs

- **One job per sales order line,** created from the line ("Create job") or for every line at once ("Create all jobs"). Every line gets a job, including design-only and installation lines.
- **Numbered from the order:** J-1234-01, J-1234-02 for sales order SO-1234.
- **Inherited from the order:** a job's due date, assignee (free text) and priority (Low, Normal, High, Urgent) come from its order unless set on the job. Clearing a job's value goes back to the order's.
- **The specification** (name, description, quantity, notes) comes from the order line. Internal job notes are saved as they are typed.
- **New jobs start in the first column.**

### When the order changes

- The proof of concept keeps a fingerprint of each line's specification: everything except price fields. If the line's specification changes after the job was created, the job shows "Sales order updated · review", and someone must **acknowledge the update**. A change to price alone doesn't count.
- If the line is removed, the job is cancelled automatically, keeps its specification and can no longer be moved.
- If the order is cancelled, its jobs show "Order cancelled" and can only move to Cancelled. If it is on hold, they show "Order on hold", without stopping anything.

Nothing records who acknowledged a change, or when a job moved.

## The board

### Default columns

1. Design & proofing
2. Production files
3. Print: polymeric
4. Print: other
5. Print & cut
6. Vinyl cut only
7. Panel mount
8. Workshop fabrication
9. CNC
10. Laser cut
11. Outsource
12. Installations
13. Invoice
14. Cancelled

The columns are mostly **machine and process queues**, with design and proofing before them and invoicing after. A job is in **one** column at a time and is moved by hand. Earlier column names in the code show how the board evolved: an "Awaiting approval" column was folded into Design & proofing once proof status appeared on the cards.

There is no Completed column by default, so Invoice is effectively the end.

### Columns are configurable

The columns are configurable for the whole business ("changes apply to every sales order"):

- **Add, rename and recolour.** Renaming keeps the jobs in place.
- **Reorder** by dragging, or with up and down buttons.
- **Delete.** A column holding jobs can only be deleted once someone chooses where its jobs go: "no jobs or sales order line items will be deleted".
- **Cancelled** is a system column that can't be deleted or renamed.
- **Completed** counts as finished only if a column has exactly that name.

### Cards and filters

Each card shows:

- the latest proof as a thumbnail, with its version and status;
- the job and order numbers, and the title;
- the customer and order title;
- the description;
- the quantity, and the priority when it isn't Normal;
- who it is assigned to, and the due date, red when overdue;
- alerts: line removed, order updated, order cancelled, order on hold;
- **a column drop-down**, the keyboard and touch alternative to dragging.

Above the board are a search across all those fields, a sales order filter, and "Active only". Cards have no order within a column.

## Rules worth keeping

- A change to what is being made needs someone to acknowledge it; a change to the price doesn't.
- A removed line cancels its job but keeps its history.
- Every drag has a non-drag alternative.
- Deleting a column never deletes jobs.

## Raised by this page

- Open questions [5](../../engineering/requirements/open-questions.md) (installations), [6](../../engineering/requirements/open-questions.md) (jobs split across machines), [13](../../engineering/requirements/open-questions.md) (devices), [21](../../engineering/requirements/open-questions.md) (one column or a route), [22](../../engineering/requirements/open-questions.md) (a job per line) and [25](../../engineering/requirements/open-questions.md) (what "completed" means).
- Decision [#63](https://github.com/signboard-works/signboard/issues/63): document numbers.
