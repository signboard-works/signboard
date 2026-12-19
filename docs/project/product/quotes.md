# PRD: Quotes

| | |
|---|---|
| **Status** | Draft |
| **Owner** | Stuart Meeks |
| **Last updated** | 2026-12-19 |
| **Phase** | 2 |

## Summary

Create, price, version and send quotes to customers.

## Known requirements (to be expanded)

- Quote lines can mix pricing methods (measured quantities such as area or length, machine time, per unit with quantity breaks, labour hours such as design, fixed). See [pricing engine](../engineering/design/pricing-engine.md).
- Quotes are versioned. A sent quote is never edited; it is revised as a new version.
- Quotes are sent by email as a branded PDF and a link to view and approve them online. Deliveries, bounces and complaints are recorded against the quote and the customer, so staff can see when an email did not land ([ADR 0023](../engineering/decisions/0023-email-sending.md)).
- Statuses: draft, sent, accepted, declined, expired.

**Research:** what the design partner shop's proof of concept does: [Quotes](../research/design-partner-poc/quotes.md).

## Problem

_To do._

## Goals

_To do._

## Non-goals

_To do._

## User stories

Story IDs use the code `QUOT-` ([product map](map.md#product-areas)).

_To do._

## Business rules

_To do._

## States and lifecycle

_To do._

## Open questions

See [open questions](open-questions.md).
