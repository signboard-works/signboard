# Foundations

| | |
|---|---|
| **Status** | Draft |
| **Author** | Stuart Meeks |
| **Last updated** | 2026-12-19 |

The parts of the platform that product stories depend on, each listed once. The ADRs say what was decided; this page turns those decisions into pieces that can be designed, built and depended on. A story names the foundations it needs in its Depends on line, and each entry here shows the stories waiting on it, which is the strongest signal for what to build first ([ADR 0052](../decisions/0052-from-research-to-backlog.md)).

Foundations that people use directly, such as signing in or managing members and roles, also have stories in the [Platform](../../product/platform.md) PRD.

| Foundation | Decided in | Status | Design document | Stories waiting |
|---|---|---|---|---|
| [Tenancy, accounts and memberships](#tenancy-accounts-and-memberships) | [ADR 0004](../decisions/0004-multi-tenant.md), [ADR 0010](../decisions/0010-api-first.md) | Not designed | None yet | 0 |
| [Sign-in](#sign-in) | [ADR 0021](../decisions/0021-authentication.md) | Not designed | None yet | 0 |
| [Permissions, roles and field groups](#permissions-roles-and-field-groups) | [ADR 0022](../decisions/0022-authorisation-and-roles.md) | Not designed | None yet | 0 |
| [Persistence conventions](#persistence-conventions) | [ADR 0017](../decisions/0017-object-ids.md), [ADR 0018](../decisions/0018-soft-delete.md), [ADR 0031](../decisions/0031-concurrency.md), [ADR 0050](../decisions/0050-database-migrations.md) | Not designed | [Data model](data-model.md) (Draft) | 0 |
| [API conventions](#api-conventions) | [ADR 0016](../decisions/0016-rql-queries.md), [ADR 0020](../decisions/0020-url-structure.md), [ADR 0029](../decisions/0029-api-errors-idempotency-versioning.md) | Not designed | None yet | 0 |
| [Money, tax, time and units](#money-tax-time-and-units) | [ADR 0036](../decisions/0036-money-tax-and-time.md) | Not designed | None yet | 0 |
| [Audit trail](#audit-trail) | [ADR 0019](../decisions/0019-audit-trail.md) (Proposed) | Not designed | None yet | 0 |
| [Events, outbox and live updates](#events-outbox-and-live-updates) | [ADR 0032](../decisions/0032-events-webhooks-live-updates.md) | Not designed | None yet | 0 |
| [Background jobs and resilience](#background-jobs-and-resilience) | [ADR 0034](../decisions/0034-background-work.md), [ADR 0035](../decisions/0035-retries-and-resilience.md) | Not designed | None yet | 0 |
| [Files](#files) | [ADR 0027](../decisions/0027-file-storage.md) | Not designed | None yet | 0 |
| [Email](#email) | [ADR 0023](../decisions/0023-email-sending.md) | Not designed | [Email delivery](../design/email-delivery.md) (Draft) | 0 |
| [Documents and PDFs](#documents-and-pdfs) | [ADR 0048](../decisions/0048-documents-and-templates.md) | Not designed | None yet | 0 |
| [Search](#search) | [ADR 0045](../decisions/0045-search.md) | Not designed | None yet | 0 |
| [Front-end shell](#front-end-shell) | [ADR 0009](../decisions/0009-frontend-react.md), [ADR 0037](../decisions/0037-localisation.md), [ADR 0042](../decisions/0042-accessibility.md) | Not designed | [Front end](front-end.md) (Draft) | 0 |
| [Feature flags and entitlements](#feature-flags-and-entitlements) | [ADR 0033](../decisions/0033-feature-flags.md), [ADR 0046](../decisions/0046-entitlements.md) | Not designed | None yet | 0 |
| [Delivery and operations](#delivery-and-operations) | [ADR 0025](../decisions/0025-observability.md), [ADR 0028](../decisions/0028-branching-ci-and-releases.md), [ADR 0030](../decisions/0030-hosting-aws.md), [ADR 0043](../decisions/0043-backups-and-recovery.md) | Not designed | [Deployment](deployment.md) (Draft) | 0 |

## Tenancy, accounts and memberships

Every business's data isolated by row-level security; users, accounts (business, customer, operations) and memberships.

- **Decided in:** [ADR 0004](../decisions/0004-multi-tenant.md), [ADR 0010](../decisions/0010-api-first.md).
- **Status:** Not designed.
- **Design document:** none yet.
- **Stories waiting:** none yet.

## Sign-in

The central identity service: passkeys, emailed links and codes, optional passwords with a second factor, API tokens.

- **Decided in:** [ADR 0021](../decisions/0021-authentication.md).
- **Status:** Not designed.
- **Design document:** none yet.
- **Stories waiting:** none yet.

## Permissions, roles and field groups

Code-defined permissions, built-in roles, and field groups that decide which fields each actor sees.

- **Decided in:** [ADR 0022](../decisions/0022-authorisation-and-roles.md).
- **Status:** Not designed.
- **Design document:** none yet.
- **Stories waiting:** none yet.

## Persistence conventions

Object IDs, soft deletion, revisions with optimistic concurrency, and database migrations.

- **Decided in:** [ADR 0017](../decisions/0017-object-ids.md), [ADR 0018](../decisions/0018-soft-delete.md), [ADR 0031](../decisions/0031-concurrency.md), [ADR 0050](../decisions/0050-database-migrations.md).
- **Status:** Not designed.
- **Design document:** [Data model](data-model.md) (Draft).
- **Stories waiting:** none yet.

## API conventions

URL structure, errors, idempotency, versioning and RQL queries.

- **Decided in:** [ADR 0016](../decisions/0016-rql-queries.md), [ADR 0020](../decisions/0020-url-structure.md), [ADR 0029](../decisions/0029-api-errors-idempotency-versioning.md).
- **Status:** Not designed.
- **Design document:** none yet.
- **Stories waiting:** none yet.

## Money, tax, time and units

The `Money` type and rounding, tax per line, NodaTime and the clock, and units of measure.

- **Decided in:** [ADR 0036](../decisions/0036-money-tax-and-time.md).
- **Status:** Not designed.
- **Design document:** none yet.
- **Stories waiting:** none yet.

## Audit trail

Who changed what and when. ADR 0019 proposes a snapshot of each object after every change.

- **Decided in:** [ADR 0019](../decisions/0019-audit-trail.md), still Proposed: its decisions are open until the maintainer accepts it ([#43](https://github.com/signboard-works/signboard/issues/43)).
- **Status:** Not designed.
- **Design document:** none yet.
- **Stories waiting:** none yet.

## Events, outbox and live updates

The transactional event outbox, change and business events, live updates to the UI, and webhooks.

- **Decided in:** [ADR 0032](../decisions/0032-events-webhooks-live-updates.md).
- **Status:** Not designed.
- **Design document:** none yet.
- **Stories waiting:** none yet.

## Background jobs and resilience

The job queue in PostgreSQL, schedules, retries, timeouts and circuit breakers for outside services.

- **Decided in:** [ADR 0034](../decisions/0034-background-work.md), [ADR 0035](../decisions/0035-retries-and-resilience.md).
- **Status:** Not designed.
- **Design document:** none yet.
- **Stories waiting:** none yet.

## Files

File objects, private storage, signed upload and download, scanning and audiences.

- **Decided in:** [ADR 0027](../decisions/0027-file-storage.md).
- **Status:** Not designed.
- **Design document:** none yet.
- **Stories waiting:** none yet.

## Email

Sending streams, sending domains, the outbox and delivery events, suppression lists.

- **Decided in:** [ADR 0023](../decisions/0023-email-sending.md).
- **Status:** Not designed.
- **Design document:** [Email delivery](../design/email-delivery.md) (Draft).
- **Stories waiting:** none yet.

## Documents and PDFs

Templates, rendering, tagged PDFs and the renderer.

- **Decided in:** [ADR 0048](../decisions/0048-documents-and-templates.md).
- **Status:** Not designed.
- **Design document:** none yet.
- **Stories waiting:** none yet.

## Search

Full-text search across objects, restricted to the field groups each actor may see.

- **Decided in:** [ADR 0045](../decisions/0045-search.md).
- **Status:** Not designed.
- **Design document:** none yet.
- **Stories waiting:** none yet.

## Front-end shell

Wrapper components, the `DataGrid`, string catalogues and locales, and accessibility.

- **Decided in:** [ADR 0009](../decisions/0009-frontend-react.md), [ADR 0037](../decisions/0037-localisation.md), [ADR 0042](../decisions/0042-accessibility.md).
- **Status:** Not designed.
- **Design document:** [Front end](front-end.md) (Draft).
- **Stories waiting:** none yet.

## Feature flags and entitlements

Release flags and kill switches; editions, features and limits.

- **Decided in:** [ADR 0033](../decisions/0033-feature-flags.md), [ADR 0046](../decisions/0046-entitlements.md).
- **Status:** Not designed.
- **Design document:** none yet.
- **Stories waiting:** none yet.

## Delivery and operations

CI, hosting, deployment, observability, backups and recovery.

- **Decided in:** [ADR 0025](../decisions/0025-observability.md), [ADR 0028](../decisions/0028-branching-ci-and-releases.md), [ADR 0030](../decisions/0030-hosting-aws.md), [ADR 0043](../decisions/0043-backups-and-recovery.md).
- **Status:** Not designed.
- **Design document:** [Deployment](deployment.md) (Draft).
- **Stories waiting:** none yet.
