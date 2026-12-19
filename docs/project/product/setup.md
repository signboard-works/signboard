# PRD: Business setup

| | |
|---|---|
| **Status** | Draft |
| **Owner** | Stuart Meeks |
| **Last updated** | 2026-12-19 |
| **Phase** | 1 |

## Summary

Everything a business configures once and changes rarely: board stages, document and email templates, tax, numbering, the capabilities it uses, its sending domain, and the starter pack it begins from.

## Known requirements (to be expanded)

- Emails send from the business's own authenticated domain (SPF, DKIM, DMARC aligned), via a sending subdomain, once verified. Until then they send "via Signboard" with Reply-To set to the business ([ADR 0023](../engineering/decisions/0023-email-sending.md)).
- Document and email templates are plain, branded and configurable ([ADR 0048](../engineering/decisions/0048-documents-and-templates.md), [email delivery](../engineering/design/email-delivery.md)).
- Trade-specific behaviour is configuration, applied from a starter pack ([ADR 0049](../engineering/decisions/0049-scope-made-to-order-businesses.md)).

## Problem

_To do._

## Goals

_To do._

## Non-goals

_To do._

## User stories

Story IDs use the code `SETP-` ([product map](map.md#product-areas)).

_To do._

## Business rules

_To do._

## States and lifecycle

_To do._

## Open questions

See [open questions](open-questions.md).
