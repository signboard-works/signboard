# Open questions

Questions for the design partner shop that shape the requirements. Answers are recorded here, then folded into the relevant PRD. A question keeps its number for ever, so links to it don't break. **Source** says what raised it: the first list we drew up, or a page of [research](../research/index.md).

| # | Question | Source | Affects | Answer |
|---|---|---|---|---|
| 1 | Which pricing methods are used today: area, length, machine or cutting time, per unit with quantity breaks, labour or design hours, fixed price? | First list | [Pricing engine](../engineering/design/pricing-engine.md), [Quotes](quotes.md) | |
| 2 | Does the current system price well, or are prices often overridden by hand? Where? | First list | Pricing engine | |
| 3 | Is design billed separately or built into the job price? | First list | Quotes | |
| 4 | How many proof revisions are typical, and how do customers approve proofs today? | First list | Proofs | |
| 5 | Who does installations, and how are they scheduled? | First list | Installations | |
| 6 | Does a job ever split across machines or staff in a way the current board can't show? | First list | Jobs and production | |
| 7 | Does the website cart take real orders? Should they flow into Signboard? | First list | Scope | |
| 8 | Are deposits taken? What payment terms do account customers get? | First list | Sales orders, Invoices | |
| 9 | Which accounting system is used? (Believed to be Xero.) | First list | [Accounting integration](../engineering/design/accounting-integration.md) | |
| 10 | Roughly how many quotes and jobs per month? | First list | Design sizing | |
| 11 | Which current features are used every day, and which are never touched? | First list | Scope | |
| 12 | What can be exported from the current system (customers, products, quotes, jobs, invoices), and in what format? | First list | [Migration](migration.md) | |
| 13 | Which devices are used on the shop floor (desktop, tablet, wall screen)? | First list | Jobs and production, Site surveys, Installations | |
| 14 | Which calculation mode do you quote in today? Does the current system really charge printing once per line, rather than per piece? | [PoC: pricing](../research/design-partner-poc/pricing.md) | Pricing engine, Migration | |
| 15 | Where do the production labour hours per m² come from? Should production labour be priced by area, per piece, or as time entered on the line? | [PoC: pricing](../research/design-partner-poc/pricing.md) | Pricing engine | |
| 16 | Do you want an allowance for waste or offcuts, or to price rigid sheets by how many pieces fit on a sheet? Do any customers get their own prices or discounts? | [PoC: pricing](../research/design-partner-poc/pricing.md) | Pricing engine | |
| 17 | Should a setup fee carry a cost as well as a price? When a CNC cut inside a sign has its own minimum charge, should it add to the sign's minimum line charge? | [PoC: pricing](../research/design-partner-poc/pricing.md) | Pricing engine | |
| 18 | When rates change, should quotes already sent keep the prices they were sent with? And lines changed on a sales order? | [PoC: pricing](../research/design-partner-poc/pricing.md), [PoC: sales orders](../research/design-partner-poc/sales-orders.md) | Pricing engine, Quotes, Sales orders | |
| 19 | When staff override a price, should they give a reason, or need approval? Should a price below cost be blocked? | [PoC: pricing](../research/design-partner-poc/pricing.md) | Pricing engine, Quotes | |
| 20 | When a quote changes after it was sent, do you want a new version the customer can compare with the old one, or is editing it in place fine? | [PoC: quotes](../research/design-partner-poc/quotes.md) | Quotes | |
| 21 | Does a job really sit in one column at a time? A sign often goes print → laminate → panel mount → install. Would a route of steps that moves the card along suit you better? | [PoC: jobs and kanban](../research/design-partner-poc/jobs-and-kanban.md) | Jobs and production | |
| 22 | Should every sales order line become a job, including design-only and installation lines? Should one line ever become several jobs, or several lines one job? | [PoC: jobs and kanban](../research/design-partner-poc/jobs-and-kanban.md) | Jobs and production | |
| 23 | Should a job be stopped from going into production until its proof is approved? Who may override that? | [PoC: proofs](../research/design-partner-poc/proofs.md) | Proofs, Jobs and production | |
| 24 | When a sales order line changes after its proof was approved, should every change need a new proof, or only changes that affect the artwork (size, wording, colours)? | [PoC: proofs](../research/design-partner-poc/proofs.md) | Proofs | |
| 25 | When is a job finished: installed, invoiced or collected? Is Invoice a production column or an accounts step? | [PoC: jobs and kanban](../research/design-partner-poc/jobs-and-kanban.md) | Jobs and production, Invoices | |
| 26 | Must Signboard write into your synced job folders, or could files kept in Signboard (with download) replace them? What goes in "Design & proofing" and "Production" today, and who works in them? | [PoC: job folders](../research/design-partner-poc/job-folders.md) | Scope | |
| 27 | How do most enquiries arrive? Do customers ever start by replying to an old email or forwarding one? Would forwarding enquiries to a Signboard address work instead of Signboard reading your mailbox? | [PoC: enquiries](../research/design-partner-poc/enquiries.md) | Scope | |
| 28 | Do customers need several contacts (accounts, site contact, approver), billing and site addresses, or their own payment terms? | [PoC: quotes](../research/design-partner-poc/quotes.md) | Quotes, Invoices | |
| 29 | Do changes to a sales order need the customer's approval before the work goes ahead? | [PoC: sales orders](../research/design-partner-poc/sales-orders.md) | Sales orders | |
| 30 | Who does site surveys, on what device, and is there mobile signal on site? Should measurements flow into a quote line's size? | [PoC: site surveys](../research/design-partner-poc/site-surveys.md) | Scope | |
| 31 | How do you want to hear that a customer has accepted, declined or asked for changes: email, a phone notification, or only in Signboard? | [PoC: quotes](../research/design-partner-poc/quotes.md) | Quotes, Business setup | |
| 32 | Is one approver per proof enough, or should one link cover all the jobs of an order? Do customers need to mark up the artwork, or is a written comment enough? | [PoC: proofs](../research/design-partner-poc/proofs.md) | Proofs | |
| 33 | Walk us through your most common tasks, step by step, naming every tool you touch: enquiry to quote, getting a quote approved, artwork proofs, handing a job to the workshop, installation, invoicing and getting paid. | [Product map](map.md#today-and-with-signboard) | All areas | |
