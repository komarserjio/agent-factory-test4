---
title: 'Add Random Number to JSON Response'
type: 'feature'
created: '2026-08-11'
status: 'done'
route: 'one-shot'
---

# Add Random Number to JSON Response

## Intent

**Problem:** The successful JSON response does not include a random integer for clients to consume.

**Approach:** Add a `randomNumber` property to the successful `GET /` response, generating an integer from 1 through 100 for each response while preserving existing routing and 404 behavior.

## Suggested Review Order

- Generate a bounded integer directly in the successful response payload.
  [`server.ts:18`](../../src/server.ts#L18)
