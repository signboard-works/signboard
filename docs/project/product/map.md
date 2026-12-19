# Product map

| | |
|---|---|
| **Status** | Draft |
| **Owner** | Stuart Meeks |
| **Last updated** | 2026-12-19 |

Signboard takes over as much of the routine work of running a made-to-order business as it can. It never asks for the same thing twice, drafts what can be drafted, and remembers what people would otherwise have to. People stay in charge of anything that matters. ([vision](../vision.md))

The first and biggest part of that is to **capture information once, and have it flow everywhere it is needed**: from the first enquiry to the paid invoice, with nothing retyped and no switching between tools. This page shows the problem that comes from, the workflow Signboard covers, who does each step, and the product areas that follow from it. Each area's requirements are on its own page.

## The problem: everything is carried by hand

The design partner shop's biggest problem, by a long way, is that its process is clunky. Every job means carrying information between tools by hand and typing it in again. A site survey today:

1. Take photos on site with the camera.
2. Open another app and add the measurements to the photos.
3. Send the images to yourself on a messaging app.
4. Back at the office, open the messaging app on the computer.
5. Download the images.
6. Type the dimensions in by hand.
7. Upload the images to the current system.
8. Start the quote.

That is eight steps across four tools, with every measurement written down twice. The effort adds up to hours nobody pays for, and every retyped dimension is a chance to make something the wrong size.

The same pattern runs through the rest of the work: enquiries copied out of emails, customer details typed again, an emailed "yes" turned into an order by hand, files saved into folders by hand. Almost every feature in the shop owner's own [proof of concept](../research/design-partner-poc/index.md) removes one of these hand-offs. Its survey screen puts it in four words: "Capture once. Measure, annotate and reuse."

The shop's other problems, from what the owner has told us:

- **Cost:** the current system is expensive and keeps getting more so.
- **Email in spam:** quotes and invoices land in customers' spam folders.
- **The daily loop has to be quick:** quote, sales order, invoice, job, board.
- **History:** everything in the current system has to come across.
- **A safe switch:** running Signboard alongside the current system for at least a month first.

## The test for every feature

**Does it take routine work off the people doing the job?** In the mission's terms: does it stop Signboard asking for something twice, draft something for them, or remember something they would otherwise have to? A feature that doesn't comes after the ones that do. New ideas are welcome, but they never displace the core: they are labelled and wait their turn (see [Where Signboard goes further](#where-signboard-goes-further)).

## Who does the work

The people are the [personas in the vision](../vision.md#personas). They work in different places, and on different devices:

| Who | Where they work | Device | What they need captured once |
|---|---|---|---|
| Owner and office staff | Office, phone, on the road | Desktop, phone | Enquiries, customers, quotes, orders, invoices |
| Designer | Office | Desktop | The brief, photos and measurements; proofs and their approval |
| Production staff | Workshop | Tablet, wall screen | Everything needed to make the job, on the job |
| Field staff | Customer's site | Phone | Survey photos and measurements; installation details; completion photos |
| Customer | Anywhere | Phone, desktop | Quotes and proofs to approve; order status; invoices |

Field staff work on phones, often with poor signal. [ADR 0042](../engineering/decisions/0042-accessibility.md) supports phones only for the customer portal today, so staff on phones, and capturing on site without signal, are open questions ([13](open-questions.md), [30](open-questions.md)).

## The workflow

```mermaid
flowchart LR
  E[Enquiry] --> Q[Quote]
  E -.-> S[Site survey]
  S -.-> Q
  Q --> A{Customer<br>approves}
  A -->|changes| Q
  A -->|accepted| O[Sales order]
  O --> J[Jobs]
  J -.-> P[Proof]
  P -.->|changes| P
  P -.->|approved| M[Production]
  J --> M
  M -.-> I[Installation]
  M --> V[Invoice]
  I -.-> V
  V --> X[(Accounting)]
```

Dashed steps are capabilities a business switches on ([ADR 0049](../engineering/decisions/0049-scope-made-to-order-businesses.md)).

| Step | Who | Captured once | Flows into |
|---|---|---|---|
| **Enquiry** | Office | The request, its source, the sender, attachments; the customer matched or created | The quote and the survey: no retyping |
| **Site survey** (capability, pre-sales) | Field staff | Photos, hand-entered measurements, site notes | The quote: line sizes, photos and notes |
| **Quote** | Office | Lines priced from the catalogue | The approval and the sales order |
| **Approval** | Customer | Accept with name and PO, ask for changes, or decline | Creates the sales order on acceptance |
| **Sales order** | Office | What was approved, then variations against it | One job per line, carrying its spec |
| **Proof** (capability) | Designer, customer | Artwork versions and approvals | Production, once approved |
| **Production** | Production staff | Progress on the board | The invoice when done |
| **Installation** (capability, post-sales) | Field staff | Who, when, where; completion photos | The invoice |
| **Invoice** | Office | Billed from the sales order | The accounting system |

## Product areas

The areas follow the workflow, plus the areas that support all of it. Story IDs carry the area's code: four capital letters and a number, such as `QUOT-012`. Object IDs have three-letter prefixes ([ADR 0017](../engineering/decisions/0017-object-ids.md)), so the two can't be confused. **A code never changes and is never reused:** if areas are merged or split later, existing stories keep their IDs.

An area is something people do or manage. A channel, such as email, or a piece of machinery, such as the sending engine, is not an area: it is a foundation the areas use. Sending a quote is a Quotes story; verifying the business's sending domain is a Business setup story.

| Area | Covers | Code | Kind |
| --- | --- | --- | --- |
| [Enquiries](enquiries.md) | Capturing and triaging requests for work, from email, the website and the phone | ENQR | Workflow |
| [Quotes](quotes.md) | Building, pricing, sending and versioning quotes; the customer's approval | QUOT | Workflow |
| [Sales orders](sales-orders.md) | What the customer approved; variations against it | ORDR | Workflow |
| [Jobs and production](jobs.md) | Jobs from sales order lines; the production board | JOBS | Workflow |
| [Invoices](invoices.md) | Invoices, payments and accounting sync | INVC | Workflow |
| [Site surveys](site-surveys.md) | Visiting to measure and photograph before quoting | SURV | Capability |
| [Proofs](proofs.md) | Proof versions and the customer's approval | PROF | Capability |
| [Installations](installations.md) | Fitting the finished work on site: crew, scheduling, access equipment, completion photos | INST | Capability |
| [Customers](customers.md) | Organisations, people, contacts, addresses, terms | CUST | Supporting |
| [Catalogue and pricing](catalogue.md) | Products, materials, rates and pricing templates | CATL | Supporting |
| [Business setup](setup.md) | Board stages, document templates, tax, numbering, capabilities, sending domain, starter pack | SETP | Supporting |
| [Platform](platform.md) | Sign-in, members and roles, the audit trail, search, export | PLAT | Supporting |
| [Migration](migration.md) | Bringing history across from the current system | MIGR | Supporting |

Not areas, on purpose:

- **Customer email** is a channel. Sending each document belongs to that document's area, the sending domain to Business setup, and the sending engine is a foundation ([ADR 0023](../engineering/decisions/0023-email-sending.md)). A customer's emailed reply should land on the record it answers, using the same inbound capture as Enquiries.
- **The customer portal** is where customers act, not an area of its own. Its stories live in the area of what the customer does there: approving a quote is a Quotes story, approving a proof a Proofs story.
- **A dashboard and reporting** come once there is data to report on. Until then, each area's lists answer "what's due?".
- **Job folders** in a business's own file storage stay in [research](../research/design-partner-poc/job-folders.md) until open question [26](open-questions.md) is answered.

## Today and with Signboard

How each common task changes. Only the site survey has been walked through with the design partner shop so far. The others are to be mapped with them ([open question 33](open-questions.md)).

| Task | Today | With Signboard |
|---|---|---|
| Site survey | 8 steps, 4 tools, measurements typed twice | 3 steps on one phone: photos and measurements reach the quote before anyone is back at the office |
| Enquiry to quote | To be mapped | |
| Getting a quote approved | To be mapped | |
| Artwork proofs | To be mapped | |
| Handing a job to the workshop | To be mapped | |
| Installation | To be mapped | |
| Invoicing and getting paid | To be mapped | |

## Where Signboard goes further

Ideas the design partner shop may not have thought of, each tied to a problem above and labelled honestly:

- **Core:** part of what is built first.
- **Next:** follows once the core works.
- **Exploring:** an idea to test with the design partner shop, not a promise.

| Idea | The problem it solves | When |
|---|---|---|
| Survey straight to quote: measurements fill in line sizes, photos and notes attach | Retyping survey measurements | Core |
| Enquiries straight from email: drop or forward an email, and the sender, request and attachments are captured | Copying emails by hand | Core |
| Customer approves online, and the sales order is created | Turning an emailed "yes" into an order | Core |
| Email from the business's own domain, with delivery tracked ([ADR 0023](../engineering/decisions/0023-email-sending.md)) | Quotes and invoices in spam | Core |
| History migrated, and running side by side with the current system | Switching safely | Core |
| A field staff view on the phone: the survey on site, completion photos straight onto the job and invoice | Hand-offs on site | Next |
| A customer portal: quotes, proofs, order status and invoices in one place | Customers phoning to chase | Next |
| Pricing that warns: what a rate change does to open quotes; prices below cost flagged | Pricing mistakes | Next |
| Follow-up reminders on quiet quotes; a reason recorded when one is declined | Quotes going quiet | Next |
| A quoting assistant that drafts a quote from an enquiry's email, attachments and photos, using the business's catalogue, for staff to check | Time spent building quotes | Exploring |
| Site conditions suggest installation needs: working height suggests access hire, the surface suggests fixings and time | Forgetting installation costs | Exploring |
| Checks on customer artwork: resolution, size and bleed, before production | Bad files found late | Exploring |
| Quoted time compared with actual time, so labour rates improve | Guessed labour rates | Exploring |
| A Bluetooth laser measure that sends readings straight into the survey | Typing measurements at all | Exploring |

Any AI idea sends business and customer information to a model, so it needs an ADR first: [ADR 0044](../engineering/decisions/0044-privacy-and-data-residency.md) keeps all data in Australia, and a new sub-processor changes that ADR.
