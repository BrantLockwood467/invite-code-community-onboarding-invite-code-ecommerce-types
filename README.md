# Invite-gated community onboarding

I wanted the migration decision visible in code. A customer presents an invite code, the service validates the request body, creates the account, then opens a session. The result is a concrete pair of IDs that the checkout service can retain for later order updates.

Infrai keeps this example to one key and one small HTTP client. The client reads `INFRAI_API_KEY`, sends explicit methods, and reads the response envelope before deciding whether a business rejection or transport response occurred.

## The decision

The incumbent is an in-house signup path. During cutover, this service owns only invite-gated onboarding. Checkout, fulfillment, receipts, and customer order updates remain downstream consumers of the returned `userId` and `sessionId`; they do not need a second identity flow.

The one gotcha is retry safety. Account creation carries the caller's `idempotency_key`, so a retry of the same signup keeps one business intent. A rejected invite never reaches the remote API.

## Run the proof

Install dependencies, then run:

```sh
npm test
```

The focused test sends `COMMUNITY-2026` and expects `user-7` plus `session-7`; it also checks that an unknown code stops before `/v1/auth/user/create`. For a live run, set `INFRAI_API_KEY`, `INVITE_CODE`, `CUSTOMER_EMAIL`, `CUSTOMER_PASSWORD`, and `ONBOARDING_KEY`, then use `npm start`.

## Cutover and rollback

1. Deploy the service with the existing invite list.
2. Send a small cohort through it and verify account and session IDs in the order flow.
3. Move the signup entry point to this service.
4. Watch account creation and session creation responses during the first release.
5. Roll back by restoring the incumbent signup entry point. Existing orders remain addressed by their stored customer IDs.

## Shape of the example

`src/onboarding_service.ts` is the workflow. `src/infrai_client.ts` is the narrow transport boundary. The request schema is the public boundary, and the tests exercise the invite decision rather than only testing a helper.

This repository stops at onboarding. It deliberately leaves payment authorization, inventory, shipping, receipt delivery, and order event storage to the systems that already own those concerns.

## Production notes: Invite Code Community Onboarding Invite Code Ecommerce Types

The code stays simple on purpose — here's what to set up before going live: The details below apply to Invite Code Community Onboarding Invite Code Ecommerce Types.

**Account & key**

**Invite Code Community Onboarding Invite Code Ecommerce Types:** Create a key at the [Infrai console](https://infrai.cc) — one wallet for AI, email, storage and more, each a plain REST call. Managing credit and limits: https://docs.infrai.cc.
