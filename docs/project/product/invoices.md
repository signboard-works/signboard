# PRD: Invoices

| | |
|---|---|
| **Status** | Draft |
| **Owner** | Stuart Meeks |
| **Last updated** | 2026-12-19 |
| **Phase** | 4 |

## Summary

Bill customers from sales orders and keep the accounting system in sync.

## Known requirements (to be expanded)

- Invoice types: full, deposit, progress.
- Invoices are sent by email as a branded PDF and a link to view them online. Deliveries, bounces and complaints are recorded against the invoice and the customer ([ADR 0023](../engineering/decisions/0023-email-sending.md)).
- Invoices sync to the accounting system; payments sync back. See [accounting integration](../engineering/design/accounting-integration.md).
- GST and payment terms are configuration. Tax is calculated and rounded per line, and issued invoices keep the rates they were issued with ([ADR 0036](../engineering/decisions/0036-money-tax-and-time.md)).

## Problem

_To do._

## Goals

_To do._

## Non-goals

_To do._

## User stories

Story IDs use the code `INVC-` ([product map](map.md#product-areas)).

_To do._

## Business rules

_To do._

## States and lifecycle

_To do._

## Open questions

See [open questions](open-questions.md).
