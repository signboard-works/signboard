# Product

What Signboard does for the businesses that use it. The [product map](map.md) shows the problem Signboard solves, the workflow it covers, who does each step, and the areas below. Each area's page is a Product Requirements Document (PRD): user stories with Given/When/Then acceptance criteria.

Story IDs carry the area's four-letter code, such as `QUOT-012`, and every acceptance criterion has an automated test that names its story ID ([ADR 0012](../engineering/decisions/0012-testing.md)).

| Area | Code | Kind | Covers | Status |
|---|---|---|---|---|
| [Enquiries](enquiries.md) | ENQR | Workflow | Capturing and triaging requests for work | Draft |
| [Quotes](quotes.md) | QUOT | Workflow | Building, pricing, sending and versioning quotes; the customer's approval | Draft |
| [Sales orders](sales-orders.md) | ORDR | Workflow | What the customer approved, and variations against it | Draft |
| [Jobs and production](jobs.md) | JOBS | Workflow | Jobs from sales order lines, and the production board | Draft |
| [Invoices](invoices.md) | INVC | Workflow | Invoices, payments and accounting sync | Draft |
| [Site surveys](site-surveys.md) | SURV | Capability | Measuring and photographing a site before quoting | Draft |
| [Proofs](proofs.md) | PROF | Capability | Proof versions and the customer's approval | Draft |
| [Installations](installations.md) | INST | Capability | Fitting the finished work on site | Draft |
| [Customers](customers.md) | CUST | Supporting | Organisations, people, contacts, addresses and terms | Draft |
| [Catalogue and pricing](catalogue.md) | CATL | Supporting | Products, materials, rates and pricing templates | Draft |
| [Business setup](setup.md) | SETP | Supporting | Board stages, templates, tax, numbering, capabilities, sending domain | Draft |
| [Platform](platform.md) | PLAT | Supporting | Sign-in, members and roles, audit trail, search, export | Draft |
| [Migration](migration.md) | MIGR | Supporting | Bringing history across from the current system | Draft |

[Open questions](open-questions.md) lists what we still need to learn from the design partner shop.
