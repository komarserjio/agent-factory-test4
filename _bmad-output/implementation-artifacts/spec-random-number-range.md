---
title: 'Expand random number range to 1 through 1000'
type: 'feature'
created: '2026-08-11'
status: 'done'
route: 'one-shot'
---

# Expand Random Number Range to 1 Through 1000

## Intent

**Problem:** The `randomNumber` value in the `GET /` JSON response is limited to 1 through 100, but the required range is 1 through 1000.

**Approach:** Increase the random-number upper bound while retaining inclusive integer generation and the existing response contract.

## Suggested Review Order

**Random number boundary**

- Confirm the multiplier produces integers from 1 through 1000 inclusively.
  [`server.ts:18`](../../src/server.ts#L18)
