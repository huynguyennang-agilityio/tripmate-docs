# TripMate -- EPIC-01 Spec: Authentication and User Profiles

**Document type:** Epic Spec\
**Product:** TripMate\
**Status:** Approved\
**Version:** 1.9\
**Stage:** 2--4, epic level\
**Epic:** EPIC-01, Phase 1\
**Page version:** [TripMate EPIC-01 Spec artifact](https://claude.ai/artifact/CDUhq8v5rqC2f3neCN53Rs)

Terms follow [GLOSSARY.md](../../../GLOSSARY.md). The requirements are
FR-01 in [prd.md](../../../prd.md). This spec does not repeat what other
documents own; it links to them:

| Topic | Owned by |
|-------|----------|
| Passwords, tokens, sessions, rate limits | [security.md](../../security.md), section 2 |
| Endpoints and the error format | [api-design.md](../../api-design.md), sections 3.1 and 4 |
| Tables `users`, `credentials`, `sessions` | [data-model.md](../../data-model.md), section 2.1 |
| Where authentication runs, and why | [ADR-0005](../../adr/0005-authentication-built-into-the-backend.md) |
| Screens Welcome, Profile setup, Profile | [information-architecture.md](../../information-architecture.md), section 2 |
| What each test level proves | [test-strategy.md](../../test-strategy.md), section 5.1 |

This spec answers *how accounts behave in the MVP, how they are built,
which cards build them, and which test cases prove each card*.

## 1. Scope

| In this epic | Priority | Out of this epic |
|--------------|----------|------------------|
| AUTH-01 register and sign in with email and password | P0 | Social sign-in, AUTH-05 (P1) |
| AUTH-02 sign out, and see and end signed-in devices | P0 | Avatar, AUTH-04 (P1) |
| AUTH-03 view and edit the profile: display name | P0 | Changing the email |
| AUTH-06 reset a forgotten password by email | P0 | Deleting the account |
| AUTH-07 verify the email, without blocking the user | P0 | |

Deleting the account is not in this epic, but App Store Review
Guideline 5.1.1(v) requires an app that creates accounts to let the
user delete theirs in the app. It must ship before the iOS app is
submitted to the App Store; the TestFlight beta does not need it. The
release gate is in [mvp-roadmap.md](../../../mvp-roadmap.md), section
8, and the product rule it needs first is an open question in
[architecture.md](../../architecture.md), section 12.2.

The P1 items get their sections in a later version of this spec, in the
change that schedules them ([test-strategy.md](../../test-strategy.md),
section 5.12).

## 2. Behaviour

### 2.1 Register (AUTH-01)

```mermaid
flowchart LR
    W["Welcome"] --> R["Register:<br/>email, password,<br/>display name"]
    R -->|valid| S["Signed in"] --> P["Profile setup"] --> T["My trips"]
    R -->|invalid| R
    W --> L["Sign in:<br/>email, password"]
    L -->|valid| T
    L -->|wrong| L
    L -->|forgot| F["Forgot password:<br/>email"]
    F --> E["Email with a link"] --> N["Set a new password<br/>(Web page)"] --> L
```

| Rule | Detail |
|------|--------|
| Email | Trimmed; compared without case (`citext`); one account per email |
| Password | At least 10 and at most 128 characters, not on the list of common passwords ([security.md](../../security.md), section 2). The length is checked before the password is hashed. |
| Display name | Required at registration: 1 to 40 characters after trimming, any script, no line breaks |
| After registering | The user is signed in at once: the response carries the tokens, as sign-in does. A verification email is sent (2.7). |
| First screen | Profile setup, then My trips. Going on to the Invitation preview when the user came from an Invitation link is built in the EPIC-02 spec, when Invitations exist (5.1) |

### 2.2 Sign in (AUTH-01)

| Rule | Detail |
|------|--------|
| Wrong email or wrong password | The same answer, `401 auth.invalid_credentials`, so the screen never says which one was wrong |
| Too many attempts | `429 rate.limited` with `Retry-After`, keyed by email and by IP address ([security.md](../../security.md), section 2.2) |
| Result | A new session for this device, an access token, and a refresh token |

### 2.3 Sessions and sign out (AUTH-02)

```mermaid
stateDiagram-v2
    [*] --> Active: sign in or register
    Active --> Active: refresh (token replaced)
    Active --> Ended: sign out on this device
    Active --> Ended: ended from another device
    Active --> Ended: replaced refresh token presented again
    Active --> Ended: 30 days with no refresh
    Active --> Ended: 180 days after sign-in
    Active --> Ended: new password set
    Ended --> [*]
```

| Rule | Detail |
|------|--------|
| One session per user and device | Named from the device type and the client, for example "iPhone · TripMate app" or "Chrome on macOS · Web". A second sign-in by the same user from the same device ID ends that user's earlier session on the device; another user's session on the device is not touched. |
| Refresh | The refresh token is replaced at every use; the old one stops working at once |
| Retry within 30 seconds | The replaced refresh token presented again within 30 seconds of its replacement, from the same device ID, is taken as a retry after a lost response: a new pair is issued, and the pair issued before it stops working. |
| Reuse of an old refresh token | Later than 30 seconds, or from another device ID: ends that whole session. The device that presented it must sign in again. |
| Lifetime | A session ends after 30 days with no refresh, and 180 days after sign-in however often it is refreshed |
| Sign out | Ends this device's session and clears its tokens; the user lands on Welcome |
| Devices list | On Profile: every active session with its name and last use; the current one is marked and cannot be ended from the list |
| End a device | Ends that session at once; its next request fails with `401 auth.token_expired`, and its refresh fails with `401 auth.session_ended` |
| Sign out other devices | Ends every session except the current one |
| Access token expiry | 15 minutes. A client refreshes once on `401 auth.token_expired`, then retries the request once. If the refresh fails, the user lands on Welcome. |

### 2.4 Profile (AUTH-03)

| Rule | Detail |
|------|--------|
| What the profile shows | Display name, email (read only) with "Not verified" and Send again until it is verified (2.7), signed-in devices, Sign out. The number of trips by group is added in the EPIC-02 spec, when trips exist (5.1) |
| What can be edited | The display name, with the rules of 2.1 |
| Who | Only the user, through `/v1/me`; there is no endpoint that reads or edits another user's profile |
| Where a display name shows | Everywhere the user appears in a trip, for every Member, after the next load or realtime update |

### 2.5 Errors this epic adds

| Status | Code | When |
|--------|------|------|
| `400` | `request.invalid` with `fields` | Email malformed; password or display name breaks a rule. Field codes: `auth.email_invalid`, `auth.password_too_short`, `auth.password_too_long`, `auth.password_too_common`, `profile.display_name_invalid` |
| `401` | `auth.invalid_credentials` | Wrong email or password |
| `401` | `auth.session_ended` | A refresh for a session that was ended or revoked |
| `403` | `auth.origin_refused` | A Web refresh whose `Origin` is not the Web's address ([security.md](../../security.md), section 4) |
| `404` | `auth.session_not_found` | Ending a session that is not the caller's, or an unknown ID |
| `409` | `auth.email_taken` | Register with an email that has an account |
| `410` | `auth.link_expired` | A password reset or verification link that is unknown, used, or expired; the answer does not say which |
| `422` | `auth.session_is_current` | Ending the current session from the devices list |

`auth.not_signed_in` and `auth.token_expired` already exist
([api-design.md](../../api-design.md), section 4.2). Every code has text
in both languages before its card is Done.

### 2.6 Password reset (AUTH-06)

The rules follow the PRD (AUTH-06) and
[security.md](../../security.md), section 2.

| Rule | Detail |
|------|--------|
| Asking for a link | "Forgot password?" on Sign in asks for the email, on every client. The answer is always `202` with the same body, whether or not an account exists, and takes the same time, because the email is sent by the worker (4.3). |
| Limits | 3 emails per hour for one email address: a further request gets the same answer and sends nothing. 10 requests per hour from one IP address, then `429 rate.limited` ([security.md](../../security.md), section 2.2). |
| The link | Opens the Web page Set a new password, on every platform. It holds a single-use token of 256 random bits, valid 30 minutes, stored as a hash. Asking again makes the earlier link stop working. |
| The new password | Follows the rules of 2.1. Setting it ends every session of the user and signs nobody in; the page sends the user to Sign in. |
| A bad link | Unknown, used, or expired: `410 auth.link_expired`; the page offers to ask for a new link |
| Accounts with Google or Apple | Come with AUTH-05 (P1), which adds the PRD rule for an account with no TripMate password |

### 2.7 Email verification (AUTH-07)

| Rule | Detail |
|------|--------|
| When | Registering sends a verification email. The user is signed in at once and is never blocked. |
| The link | Opens the Web page Email verified, on every platform, signed in or not. Its token is made and stored as in 2.6, valid 7 days. A link already used for an email that is verified answers as a success. |
| Send again | From Profile, while the email is not verified. It makes the earlier link stop working. 3 per hour per user, then `429 rate.limited`. When the email is already verified, nothing is sent. |
| What it changes | Only what Profile shows. A password reset works for an email that is not verified. AUTH-05 will link a Google or Apple account only to a verified email ([security.md](../../security.md), section 2). |

## 3. Acceptance Criteria

Each criterion has at least one test named with its requirement ID
([docs/development-flow.md](../../development-flow.md), section 3).

| ID | Criterion | Levels |
|----|-----------|--------|
| AUTH-01 | A user registers with email, password, and display name, and is signed in | I, A, S, E |
| AUTH-01 | A password is stored only as an Argon2id hash; a short or common password is refused | U, I |
| AUTH-01 | An email that differs only in case is the same account | I, A |
| AUTH-01 | Wrong email and wrong password give the same answer | A |
| AUTH-01 | Sign-in and sign-up are rate limited | A |
| AUTH-01 | A password longer than 128 characters is refused before it is hashed | U, A |
| AUTH-02 | A refresh replaces the refresh token, and the old one no longer works | I, A |
| AUTH-02 | Presenting a replaced refresh token ends the session, except within 30 seconds from the same device, where it gets new tokens | I, A |
| AUTH-02 | A session ends 180 days after sign-in, however often it is refreshed | A |
| AUTH-02 | Sign out ends the session at once | A |
| AUTH-02 | A user lists their devices and ends another one; that device's next refresh fails | A |
| AUTH-02 | Each client keeps the refresh token where [security.md](../../security.md), section 2.1, says, and never in `localStorage` | S, M |
| AUTH-03 | A user reads and edits only their own profile | A |
| AUTH-03 | A changed display name shows in every trip of the user. Built and tested with the EPIC-02 spec, when trips exist (5.1). | I, S |
| AUTH-06 | A reset request gives the same answer whether or not the account exists, and is rate limited | A |
| AUTH-06 | A reset link works once, for 30 minutes; setting a new password ends every session | I, A |
| AUTH-06 | A user resets a forgotten password: asks on Web or Mobile, sets it on the Web page, and signs in | S, E, M |
| AUTH-07 | Registering sends a verification email without blocking the user; its link marks the email verified | I, A, S |
| FR-01 | Every endpoint except the public ones of 4.2 and the health check refuses a missing, expired, or forged token (generated from the contract) | A |

## 4. Technical Design

### 4.1 Module and dependencies

All backend work is in the `identity` module
([architecture.md](../../architecture.md), section 4). It needs the
EPIC-11 platform foundation first: the access guard, error codes,
idempotency keys, structured logging, and CI
([EPIC-11 spec](../epic-11/spec.md)).

### 4.2 Endpoints

The endpoints are listed in [api-design.md](../../api-design.md),
section 3.1. This epic builds all of them except
`GET /v1/me/readiness-summary` (EPIC-13).

| Endpoint | Token | Idempotency-Key | Notes |
|----------|-------|-----------------|-------|
| `POST /v1/auth/register` | None | Required | Returns the same body as sign-in, with `201`. The body names the client kind (5.1). |
| `POST /v1/auth/login` | None | Not taken (5.1) | The body names the client kind (5.1) |
| `POST /v1/auth/refresh` | Refresh token | Not taken (5.1) | Web sends the cookie; Mobile and Desktop send the token in the body |
| `POST /v1/auth/logout` | Access | -- | Web also clears the cookie |
| `GET /v1/auth/sessions`, `DELETE /v1/auth/sessions/{id}`, `POST /v1/auth/sessions/end-others` | Access | -- | `end-others` is new in this epic; api-design.md lists it in the same change. `DELETE` and `end-others` answer `204` |
| `GET /v1/me`, `PATCH /v1/me` | Access | -- | No `If-Match`: only the user changes their profile. `GET` returns `email_verified`. |
| `POST /v1/auth/password-reset` | None | Required | Always `202` with the same body (2.6) |
| `POST /v1/auth/password-reset/confirm` | The link's token, in the body | Not taken (5.1) | `204`; ends every session |
| `POST /v1/auth/email-verification` | The link's token, in the body | Not taken (5.1) | `204` |
| `POST /v1/me/email-verification/resend` | Access | Required | `204`, also when the email is already verified |

The public endpoints are register, sign-in, refresh, the two password
reset endpoints, and email verification.

### 4.3 Data

The tables are in [data-model.md](../../data-model.md), section 2.1.
This epic adds:

- `sessions.last_used_at`, updated at each refresh, for the devices
  list.
- `sessions.replaced_token_hash`, the previous refresh token's hash, so
  a reused token can be recognized and its session ended, and
  `sessions.replaced_at`, for the 30 seconds of 2.3.
- `sessions.device_id` and `sessions.client_kind`, for one session per
  user and device and for the session's name, and `sessions.created_at`,
  for the 180 days.
- `users.email_verified_at`, empty until the email is verified.
- The table `email_tokens`: one row per link sent, with the user, the
  purpose (`password_reset` or `email_verification`), the token's hash,
  the language of the email, `expires_at`, `used_at`, `sent_at`, and
  `failed_at`. At most one unused row per user and purpose.

Emails are sent by the worker. The API writes the `email_tokens` row
in its transaction and enqueues a job after the commit; every minute
the scheduler also enqueues rows whose `sent_at` is empty, so losing
Redis loses no email ([architecture.md](../../architecture.md),
section 10). The job sends through an `EmailSender` interface, chosen
by the setting `EMAIL_SENDER`:

| Where | Sender | Where the email arrives |
|-------|--------|-------------------------|
| Dev and production | Resend, with the key in `RESEND_API_KEY` | The user's inbox |
| The local stack on Mac 1, and CI | SMTP to Mailpit, a service in `compose.yaml` | Mailpit only: its page at `localhost:8025` for a person, its HTTP API for the end-to-end tests; nothing leaves the machine |
| Unit and integration tests | A fake in memory | The test reads it |

The links start with the setting `WEB_BASE_URL`: `http://localhost:3000`
on the local stack, and the Web address on dev and in production. Mac
2 and Windows build against dev (EPIC-11 spec, section
2.11), so a manual check on a phone opens the link from the product
owner's inbox. The sender is
the setting `EMAIL_FROM`. Until the beta TripMate has no domain, so
dev and production send from Resend's test address, which reaches only the
email of the product owner's Resend account; the first users before the
beta get no email, see "Not verified" on Profile, and ask the product
owner for a new password. Before the beta the product owner verifies
the subdomain `mail.` of the TripMate domain in Resend, and `EMAIL_FROM`
becomes `TripMate <no-reply@mail.` followed by the domain
([mvp-roadmap.md](../../../mvp-roadmap.md), section 8).

When Resend refuses an email for good (an answer of `4xx` other than
`429`), the row gets `failed_at`, the job and the scheduler leave it,
and Sentry gets a warning without the email address. A `429`, such as
the free plan's 100 emails a day, or no answer, leaves the row to be
tried again.
The email is in Vietnamese or English, following the language of the
request that asked for it. Resend receives the email address, the
display name, and the link only ([security.md](../../security.md),
section 7).

Account changes are not trip-scoped, so they write no Audit log entry;
sign-in, sign-out, and session ends are written to the structured log
without the email ([security.md](../../security.md), section 4).

### 4.4 Clients

| Client | Work |
|--------|------|
| Web | Welcome, Register, Sign in, Profile setup, Profile with devices; Forgot password, and the pages Set a new password and Email verified, which the email links open on every platform; refresh on `401 auth.token_expired`; refresh cookie as in security.md |
| Mobile | The same screens, with Forgot password but without the two link pages; refresh token kept as [security.md](../../security.md), section 2.1, says: on iOS a file in the app's sandbox, never the Keychain; on Android `flutter_secure_storage`. Deleting the app deletes the token. |
| Desktop | The Web screens; an email link opens in the browser; one Rust command that stores, reads, and deletes the refresh token in the operating system's store |

## 5. Decisions and Open Questions

### 5.1 Decisions made in this spec

| Decision | Alternatives set aside | Why |
|----------|------------------------|-----|
| The display name is asked at registration and is P0 | Only with AUTH-04, which is P1 | A Member must be shown by name in the discussion, in Votes, and in Expenses; avatar stays P1 |
| Register says when an email is taken | The same answer whether or not the account exists | The user needs to know to sign in instead. Sign-up is rate limited to 5 per hour per IP address, which keeps guessing slow. |
| Email verification (AUTH-07) is in the MVP and never blocks the user | No verification; sign-in only after verifying | Decided by the product owner on 2026-11-30. A mistyped email shows early, before a reset is needed. Blocking would add a step just when a person joins from an Invitation. AUTH-05 links only a verified email. |
| Password reset by email (AUTH-06) is in the MVP | The product owner resets passwords by hand during the beta | Decided by the product owner on 2026-11-30, so that no beta user is stuck. The PRD moves AUTH-06 to P0. |
| Resend sends the emails | Postmark; Amazon SES | Decided by the product owner on 2026-11-30. Its free plan covers the beta, it has a Python SDK, and setting up the domain is quick. It sits behind `EmailSender`, so another provider is a new class. |
| Emails are sent by the worker, from the `email_tokens` row | The API calls Resend during the request | The API answers at once and takes the same time whether or not an account exists, and a Resend outage fails no request. Account emails are not trip events, so they do not use the outbox, which numbers each trip's events. |
| On the local stack and in CI, emails go to Mailpit through SMTP | A fake that writes to the log; a development-only endpoint that lists the emails | Decided by the product owner on 2026-11-30. The worker runs in its own container, so a fake in memory cannot be read by a person or an end-to-end test. Mailpit has a page for the manual checks and an API for the tests, and nothing leaves the machine. |
| Until the beta, dev and production send from Resend's test address; the TripMate domain is verified in Resend before the beta | Buy the domain now | Decided by the product owner on 2026-11-30. Resend sends to anyone only from a verified domain, and the domain is bought before the beta (EPIC-11 spec, 5.1). Until then only the product owner gets the emails; the one or two first users are helped by hand. |
| Emails come from `no-reply@` on the subdomain `mail.` | The domain itself | Decided by the product owner on 2026-11-30. If emails are marked as spam, only the subdomain's reputation suffers, not the domain of `app.` and `api.`. |
| A refusal of Resend is final, and the row gets `failed_at` | Try every refusal again | A refusal, such as an address the test sender may not reach, would otherwise be sent again every minute by the scheduler |
| The links in emails open the Web, on every platform | Universal Links and App Links into the app | One page serves every client, and Mobile needs no link handling in the MVP |
| Setting a new password signs nobody in, and ends every session | Sign in on the device that opened the link | A leaked link cannot make a session, and whoever holds an old session loses it |
| The reset confirm and email verification take no `Idempotency-Key` | A key on every `POST` | A used link is refused, and verifying twice changes nothing, so a repeat cannot do anything twice |
| A password has at most 128 characters | No upper limit | Argon2id's work grows with the input, so one very long password could load the server |
| A session ends 180 days after sign-in | Only the 30-day idle limit | Decided by the product owner on 2026-11-30 |
| Deleting the account stays out of this epic, as a release gate before the App Store | Build it in this epic | Decided by the product owner on 2026-11-30. The TestFlight beta does not need it, and it needs a product rule for Expenses first (1). |
| No Audit log entry for account changes | Audit sign-ins | The Audit log is per trip (business rule 13); account events go to the structured log |
| Sign-in and refresh take no `Idempotency-Key` | A key on every `POST` that creates a record | A repeated sign-in from a device replaces that device's session, and a repeated refresh is refused as a reused token, so neither can leave a duplicate. [api-design.md](../../api-design.md), section 2, names the exception. |
| Register and sign-in name the client kind in the body: `web`, `mobile`, or `desktop` | The backend guesses from the `User-Agent` or the `Origin` | The backend must know whether to set the refresh cookie or return the token. For `web` the refresh token is set as the cookie and left out of the body. The kind also names the session. The Web build sends `desktop` when it runs in the Desktop shell. |
| A second sign-in by the same user from a device ID ends that user's earlier session there | End any session on that device ID; one more session for the same device | The devices list shows one row per device. A device ID is made by the client and is not secret, so bound to the device alone it would let anyone end another user's session. Decided by the product owner on 2026-11-30. |
| Refresh answers `401 auth.session_ended` for a token that was never issued | A different code for an unknown token | The answer does not say whether a token was once valid |
| A replaced refresh token presented again within 30 seconds from the same device ID gets a new pair | No window: any reuse ends the session | Decided by the product owner on 2026-11-30. On a weak mobile network the response to a refresh can be lost, and the user would be signed out. The window is short and bound to the device; a copied token used from elsewhere still ends the session. Each client still keeps one refresh in flight (cases W3-3 and M3). |
| Ending a device returns `422 auth.session_is_current` for the current session, and `404 auth.session_not_found` for another user's session and for an unknown ID alike | One code for all three | The screen can tell the user why, and the answer never shows that another user's session exists |
| `PATCH /v1/me` with an email returns `400 request.invalid` | Ignore the field | The schema takes the display name only, and a client that sends more learns it at once |
| "A changed display name shows in every trip" is built and tested in the EPIC-02 spec | A test in this epic with a made-up trip | Trips do not exist before EPIC-02. Its membership card reads the name from `users` and keeps no copy. |
| On Mobile, deleting the app deletes the refresh token: iOS keeps it in a file in the app's sandbox, not in the Keychain | `flutter_secure_storage` on both platforms, which uses the Keychain on iOS | Decided by the product owner on 2026-11-30. A Keychain item outlives the app, so a reinstalled app would start signed in. Data Protection `complete` keeps the file encrypted while the phone is locked. |
| The Web integration cases (`b`) run in CI, on the stack of `compose.yaml` that the job `e2e-smoke` starts; the Mobile `b` cases are run by hand with the `dev` flavor against dev | Every machine runs the local stack | Decided by the product owner on 2026-12-01. Windows and Mac 2 run no backend (EPIC-11 spec, section 2.11). In this spec, "the local stack" in a Web `b` case is that CI stack, and on Mobile it is dev. |
| The number of trips on Profile, and the Invitation preview after Profile setup, are built in the EPIC-02 spec | `GET /v1/me` returns trip counts that stay at zero until EPIC-02 | Decided by the product owner on 2026-12-01. Trips and Invitations do not exist before EPIC-02, and no endpoint of 4.2 counts trips. |
| The Web build in the Desktop shell is its own Web card, W9 | D2 changes both `tripmate-web` and `tripmate-desktop` | Decided by the product owner on 2026-12-01. A card changes one repository. W9 sends the client kind `desktop`, sends the refresh token in the body, and keeps it through the command of D1. |
| B9 adds the `email_tokens` table, so B9 is High | The table in B10 | Decided by the product owner on 2026-12-01. B9's send job and scheduler query read the table, and B12 needs it without depending on B10. |
| A malformed email is the field code `auth.email_invalid` | `request.invalid` with no field code | Decided by the product owner on 2026-12-01. The screen shows it at the email field, like the other rules. |
| A Web refresh from another `Origin` returns `403 auth.origin_refused` | `401 auth.session_ended` | Decided by the product owner on 2026-12-01. A cross-site request must not end the user's session, and the code tells a misconfigured client apart from an ended session. |
| `end-others` returns `204` | `200` with a body | Decided by the product owner on 2026-12-01. Like `DELETE`, it has nothing to return. |
| A change that breaks the last draft fails C1; an added operation or field is named and passes | The check only names every difference | Decided by the product owner on 2026-12-01. The mock cards were built against the draft, so a break needs a new draft before the release. |

### 5.2 Open questions

None.

## 6. Tasks

Each row is one card on the [TripMate board](https://trello.com/b/zsxAnzsz/tripmate),
with the ID of the row in its title, for example
`B2 AUTH-01 Register`. Every card is one behaviour a user or a test
can see working, small enough for one focused session:

| Size | Means |
|------|-------|
| XS | One rule or one setting |
| S | One endpoint or one screen, with its tests |
| M | One behaviour across a few parts, for example an endpoint with its table change and rate limit |

A card that would be larger is split before it moves to ToDo. Every
card also meets the Definition of Done
([docs/development-flow.md](../../development-flow.md), section 3); the
files it changes are named in its pull request.

The Risk column is the level of
[docs/development-flow.md](../../development-flow.md), section 2.1.
The product owner reviews the pull request of a High card: here, the
cards that change the contract, a table, tokens, or sessions. A Low
card merges on its own when its checks pass. B1 changes rule files, so
mutation testing runs on them. Each card's test cases are in section
7.

The backend and the clients are built at the same time: B0 publishes a
draft contract, Web and Mobile build every screen against a mock API
generated from it (cards ending in `a`), and each screen is switched
to the real API once the contract is released (cards ending in `b`).
The card kinds are defined in
[docs/development-flow.md](../../development-flow.md), section 1.

```mermaid
flowchart LR
    F["EPIC-11<br/>foundation"] --> B0 --> C0
    B0 --> B1 --> B2 --> B3 --> B4 --> B6
    B3 --> B5
    B2 --> B7
    B0 --> B9
    B2 --> B10
    B9 --> B10 --> B11
    B4 --> B11
    B2 --> B12
    B9 --> B12
    B5 --> B8
    B6 --> B8
    B7 --> B8
    B11 --> B8
    B12 --> B8
    B8 --> C1
    C0 --> WA["W1a to W8a<br/>Web, mock"]
    C0 --> MA["M1a to M8a<br/>Mobile, mock"]
    C1 --> WB["W1b to W8b<br/>Web, integration"]
    C1 --> MB["M1b to M8b<br/>Mobile, integration"]
    WA --> WB
    MA --> MB
    WB --> D1 --> W9 --> D2
```

### 6.1 Backend: `tripmate-backend`, module `identity`

| ID | Card | Size | Risk | Depends on | Done when |
|----|------|------|------|------------|-----------|
| B0 | `AUTH-01 Accounts contract stub` | S | High | EPIC-11 foundation | Every endpoint of 4.2 exists with its request and response schemas and the error codes of 2.5, and returns `501`; CI publishes the draft contract; the IDs of this epic are in `tests/requirement-ids.txt` |
| B1 | `AUTH-01 Account tables and input rules` | S | High | B0 | Migration for `users`, `credentials`, `sessions` with the fields of 4.3; Argon2id hashing; the email, password (10 to 128 characters), and display name rules of 2.1 as unit tests |
| B2 | `AUTH-01 Register` | M | High | B1 | `POST /v1/auth/register` with `Idempotency-Key` returns `201` and tokens; `409 auth.email_taken`, also for an email in other case; sign-up rate limit |
| B3 | `AUTH-01 Sign in` | S | High | B2 | `POST /v1/auth/login` makes a session; wrong email and wrong password both give `401 auth.invalid_credentials`; rate limits by email and by IP address; a second sign-in by the same user from the same device ID ends that user's earlier session there |
| B4 | `AUTH-02 Refresh with token rotation` | M | High | B3 | `POST /v1/auth/refresh` replaces the refresh token and sets `last_used_at`; a replaced token ends the session, except within 30 seconds from the same device ID; a session ends 180 days after sign-in; an ended session gives `401 auth.session_ended` |
| B5 | `AUTH-02 Sign out` | XS | High | B3 | `POST /v1/auth/logout` ends the session at once and clears the Web cookie |
| B6 | `AUTH-02 Devices list and ending devices` | M | High | B4 | `GET /v1/auth/sessions` marks the current one; `DELETE /v1/auth/sessions/{id}` refuses the current one; `POST /v1/auth/sessions/end-others`; an ended device's next refresh fails |
| B7 | `AUTH-03 Read and edit the profile` | S | Low | B2 | `GET` and `PATCH /v1/me` with the display name rules; no way to read another user |
| B8 | `FR-01 Protected endpoints test` | S | Low | B5, B6, B7, B11, B12 | A test generated from the contract: every endpoint except the public ones of 4.2 and the health check refuses a missing, expired, or forged token |
| B9 | `AUTH-06 Email sender` | S | High | B0 | The `email_tokens` migration; `EmailSender` with Resend, SMTP, and a fake in memory; Mailpit in `compose.yaml`; the settings `EMAIL_SENDER`, `RESEND_API_KEY`, `EMAIL_FROM`, and `WEB_BASE_URL` in `.env.example`; the send job, `failed_at`, and the scheduler query of 4.3; the two emails in both languages. The product owner creates the Resend account and puts the key in the Render environment group. |
| B10 | `AUTH-06 Request a password reset` | M | High | B2, B9 | `POST /v1/auth/password-reset` always answers `202` with the same body; the limits of 2.6 |
| B11 | `AUTH-06 Set a new password` | S | High | B4, B10 | `POST /v1/auth/password-reset/confirm`: the password rules, a link that works once for 30 minutes, every session ended, no session made |
| B12 | `AUTH-07 Email verification` | M | High | B2, B9 | Register sends the email; `POST /v1/auth/email-verification` and `POST /v1/me/email-verification/resend`; `GET /v1/me` returns `email_verified` |

### 6.2 Contract: `tripmate-contracts`

| ID | Card | Size | Risk | Depends on | Done when |
|----|------|------|------|------------|-----------|
| C0 | `AUTH-01 Accounts contract draft` | XS | High | B0 | The draft `openapi.json` is tagged, for example `contracts-v1.1.0-draft.1`; every error code of 2.5 has text in both languages |
| C1 | `AUTH-01 Accounts contract release` | XS | High | B8 | The released `openapi.json` is tagged; the contract check against the last draft passes |

### 6.3 Web: `tripmate-web`

| ID | Card | Size | Risk | Depends on | Done when | Design |
|----|------|------|------|------------|-----------|--------|
| W1a | `AUTH-01 Welcome and Register (Web, mock)` | S | Low | C0 | Register shows each field error of 2.5 in both languages and signs the user in | [Web prototype](https://claude.ai/artifact/4prwGmgBsXBv5Jvnc3aEUo) |
| W1b | `AUTH-01 Welcome and Register (Web, integration)` | XS | Low | C1, W1a | The account is created on the local stack; a taken email shows `auth.email_taken` | [Web prototype](https://claude.ai/artifact/4prwGmgBsXBv5Jvnc3aEUo) |
| W2a | `AUTH-01 Sign in (Web, mock)` | S | Low | W1a | Sign in, with the one wrong-credentials message and the rate limit message | [Web prototype](https://claude.ai/artifact/4prwGmgBsXBv5Jvnc3aEUo) |
| W2b | `AUTH-01 Sign in (Web, integration)` | S | Low | C1, W2a | Sign in works on the local stack; the start of journey J2 passes | [Web prototype](https://claude.ai/artifact/4prwGmgBsXBv5Jvnc3aEUo) |
| W3a | `AUTH-02 Token refresh and sign out (Web, mock)` | S | High | W2a | One refresh on `401 auth.token_expired`, then one retry; a failed refresh or Sign out lands on Welcome; no token in `localStorage` | [Web prototype](https://claude.ai/artifact/4prwGmgBsXBv5Jvnc3aEUo) |
| W3b | `AUTH-02 Token refresh and sign out (Web, integration)` | S | High | C1, W3a | The refresh cookie works with the local stack; a reused token ends the session | [Web prototype](https://claude.ai/artifact/4prwGmgBsXBv5Jvnc3aEUo) |
| W4a | `AUTH-03 Profile setup (Web, mock)` | S | Low | W2a | Shown once after registering, then My trips | [Web prototype](https://claude.ai/artifact/4prwGmgBsXBv5Jvnc3aEUo) |
| W4b | `AUTH-03 Profile setup (Web, integration)` | XS | Low | C1, W4a | The display name is saved on the local stack | [Web prototype](https://claude.ai/artifact/4prwGmgBsXBv5Jvnc3aEUo) |
| W5a | `AUTH-03 Profile and display name (Web, mock)` | S | Low | W4a | Profile shows the fields of 2.4; editing the display name follows the rules of 2.1 | [Web prototype](https://claude.ai/artifact/4prwGmgBsXBv5Jvnc3aEUo) |
| W5b | `AUTH-03 Profile and display name (Web, integration)` | XS | Low | C1, W5a | The edited name is read back from `GET /v1/me` | [Web prototype](https://claude.ai/artifact/4prwGmgBsXBv5Jvnc3aEUo) |
| W6a | `AUTH-02 Devices on Profile (Web, mock)` | S | Low | W3a, W5a | List with the current device marked; end one device; sign out other devices | [Web prototype](https://claude.ai/artifact/4prwGmgBsXBv5Jvnc3aEUo) |
| W6b | `AUTH-02 Devices on Profile (Web, integration)` | XS | Low | C1, W6a | Ending a device on the local stack signs that device out | [Web prototype](https://claude.ai/artifact/4prwGmgBsXBv5Jvnc3aEUo) |
| W7a | `AUTH-06 Forgot password and Set a new password (Web, mock)` | S | Low | W2a | Forgot password shows one message for any email; the page Set a new password follows the rules of 2.6 and sends the user to Sign in | Not in the prototype yet: added to it before the card starts |
| W7b | `AUTH-06 Forgot password and Set a new password (Web, integration)` | XS | Low | C1, W7a | A reset through Mailpit on the local stack | As W7a |
| W8a | `AUTH-07 Email verification (Web, mock)` | S | Low | W5a | The page Email verified; "Not verified" and Send again on Profile | As W7a |
| W8b | `AUTH-07 Email verification (Web, integration)` | XS | Low | C1, W8a | A verification through Mailpit on the local stack | As W7a |
| W9 | `AUTH-02 Desktop shell sign-in (Web)` | S | High | W3b, D1 | In the Desktop shell the Web build sends the client kind `desktop`, sends the refresh token in the body of a refresh, and keeps it only through the command of D1; in a browser nothing changes | [Desktop prototype](https://claude.ai/artifact/UHEF5bSEzMDa4k2z62cRRJ) |

### 6.4 Mobile: `tripmate-mobile`

| ID | Card | Size | Risk | Depends on | Done when | Design |
|----|------|------|------|------------|-----------|--------|
| M1a | `AUTH-01 Welcome and Register (Mobile, mock)` | S | Low | C0 | As W1a, with widget tests | [Mobile prototype](https://claude.ai/artifact/MS8Hfa77SzLyhwFwnfFAen) |
| M1b | `AUTH-01 Welcome and Register (Mobile, integration)` | XS | Low | C1, M1a | As W1b | [Mobile prototype](https://claude.ai/artifact/MS8Hfa77SzLyhwFwnfFAen) |
| M2a | `AUTH-01 Sign in (Mobile, mock)` | S | Low | M1a | As W2a, with widget tests | [Mobile prototype](https://claude.ai/artifact/MS8Hfa77SzLyhwFwnfFAen) |
| M2b | `AUTH-01 Sign in (Mobile, integration)` | S | Low | C1, M2a | As W2b | [Mobile prototype](https://claude.ai/artifact/MS8Hfa77SzLyhwFwnfFAen) |
| M3a | `AUTH-02 Token refresh and sign out (Mobile, mock)` | S | High | M2a | Refresh token kept only where security.md, section 2.1, says: a sandbox file on iOS with Data Protection `complete` and excluded from backup, `flutter_secure_storage` on Android excluded from Auto Backup; refresh and sign out as W3a; tests for storage and refresh | [Mobile prototype](https://claude.ai/artifact/MS8Hfa77SzLyhwFwnfFAen) |
| M3b | `AUTH-02 Token refresh and sign out (Mobile, integration)` | S | High | C1, M3a | The refresh works against dev, with the refresh token in the body. That a reused token ends the session is proven by B4-2 and W3-9, not on Mobile | [Mobile prototype](https://claude.ai/artifact/MS8Hfa77SzLyhwFwnfFAen) |
| M4a | `AUTH-03 Profile setup (Mobile, mock)` | S | Low | M2a | As W4a, with widget tests | [Mobile prototype](https://claude.ai/artifact/MS8Hfa77SzLyhwFwnfFAen) |
| M4b | `AUTH-03 Profile setup (Mobile, integration)` | XS | Low | C1, M4a | As W4b | [Mobile prototype](https://claude.ai/artifact/MS8Hfa77SzLyhwFwnfFAen) |
| M5a | `AUTH-03 Profile and display name (Mobile, mock)` | S | Low | M4a | As W5a, with widget tests | [Mobile prototype](https://claude.ai/artifact/MS8Hfa77SzLyhwFwnfFAen) |
| M5b | `AUTH-03 Profile and display name (Mobile, integration)` | XS | Low | C1, M5a | As W5b | [Mobile prototype](https://claude.ai/artifact/MS8Hfa77SzLyhwFwnfFAen) |
| M6a | `AUTH-02 Devices on Profile (Mobile, mock)` | S | Low | M3a, M5a | As W6a, with widget tests | [Mobile prototype](https://claude.ai/artifact/MS8Hfa77SzLyhwFwnfFAen) |
| M6b | `AUTH-02 Devices on Profile (Mobile, integration)` | XS | Low | C1, M6a | As W6b | [Mobile prototype](https://claude.ai/artifact/MS8Hfa77SzLyhwFwnfFAen) |
| M7a | `AUTH-06 Forgot password (Mobile, mock)` | S | Low | M2a | The request screen as in W7a, with widget tests | Not in the prototype yet: added to it before the card starts |
| M7b | `AUTH-06 Forgot password (Mobile, integration)` | XS | Low | C1, M7a | Case M7-1 | As M7a |
| M8a | `AUTH-07 Email verification on Profile (Mobile, mock)` | S | Low | M5a | "Not verified" and Send again on Profile, with widget tests | As M7a |
| M8b | `AUTH-07 Email verification on Profile (Mobile, integration)` | XS | Low | C1, M8a | Case M8-1 | As M7a |

### 6.5 Desktop: `tripmate-desktop`

Desktop has no screens of its own, so its cards are not split.

| ID | Card | Size | Risk | Depends on | Done when | Design |
|----|------|------|------|------------|-----------|--------|
| D1 | `AUTH-02 Refresh token command (Desktop)` | S | High | W3b; the DESK-01 shell | One Rust command stores, reads, and deletes the refresh token in the operating system's store: Keychain, Windows Credential Manager, or Secret Service on Linux ([security.md](../../security.md), section 2.1); the command is declared in the app manifest in `build.rs` and granted in `capabilities/`; `cargo test` passes | [Desktop prototype](https://claude.ai/artifact/UHEF5bSEzMDa4k2z62cRRJ) |
| D2 | `AUTH-02 Stay signed in after restart (Desktop)` | S | High | W9 | The Desktop app runs the Web build of W9. Checked by hand on macOS, Windows, and Ubuntu LTS: restart keeps the user signed in, and Sign out removes the token. On Linux with no Secret Service, the app still works and asks the user to sign in at each start. | [Desktop prototype](https://claude.ai/artifact/UHEF5bSEzMDa4k2z62cRRJ) |

### 6.6 Checkpoints

| After | The product owner checks |
|-------|--------------------------|
| C0 | The draft contract: every request, response, and error code the screens need, before the mock cards start |
| B3 and W2a | Register and sign in through the API on the local stack, and the same screens against the mock |
| B11 and W7a | A password reset through the API on the local stack with Mailpit, and the same screens against the mock |
| B8 | Every backend row of section 3 has a passing test, before the contract is released |
| The last card | Every row of section 3 has a passing test on every client it names; sign in, edit the profile, and end a device on Web, Mobile, and Desktop |

## 7. Test Cases

Each card has its test cases here: the main cases, the error cases,
and the edge cases, each with its expected result. The product owner
approves them with this spec. The test agent turns each case into one
test before the code is written
([docs/development-flow.md](../../development-flow.md), section 2);
it adds no expected result of its own. The columns are those of the
[EPIC-11 spec](../epic-11/spec.md), section 7.

### 7.1 Backend

**B0 Accounts contract stub**

| Case | Kind | Given | Expected | Level |
|------|------|-------|----------|-------|
| B0-1 | Main | Each endpoint of 4.2, called as its access declaration allows | `501`, and the contract marks the operation `x-stub: true` | A, C |
| B0-2 | Main | The generated contract | Every response schema has an example; every code of 2.5 is listed, the field codes too | C |
| B0-3 | Edge | A `signed_in` stub called with no token | `401 auth.not_signed_in`, not `501` | A |
| B0-4 | Main | `tests/requirement-ids.txt` | It holds AUTH-01, AUTH-02, AUTH-03, AUTH-06, AUTH-07, and FR-01 | U |

**B1 Account tables and input rules**

| Case | Kind | Given | Expected | Level |
|------|------|-------|----------|-------|
| B1-1 | Main | A password is hashed | The stored value is an Argon2id hash; the right password verifies and a wrong one does not | U |
| B1-2 | Edge | The same password hashed twice | Two different hashes | U |
| B1-3 | Edge | A password of 10 characters, and one of 9 | Accepted; refused with `auth.password_too_short` | U |
| B1-4 | Error | A password of 12 characters on the common list | Refused with `auth.password_too_common` | U |
| B1-5 | Edge | An email with spaces around it, and one in capital letters | Both are stored trimmed, and compare equal to the lower-case form | U |
| B1-6 | Error | An email with no `@`, and an empty one | `400 request.invalid` with the field code `auth.email_invalid` | U |
| B1-7 | Edge | Display names of 1 and of 40 characters, and a Vietnamese name with marks | Accepted, stored as typed after trimming | U |
| B1-8 | Error | Display names of 41 characters, of spaces only, and with a line break | Refused with `profile.display_name_invalid` | U |
| B1-9 | Main | An empty database | The migration creates `users`, `credentials`, and `sessions` with the fields of 4.3, and migrates down again | I |
| B1-10 | Error | A second user row with the same email in other case | The database refuses it | I |
| B1-11 | Edge | A password of 128 characters, and one of 129 | Accepted; refused with `auth.password_too_long`, without hashing it | U |

**B2 Register**

| Case | Kind | Given | Expected | Level |
|------|------|-------|----------|-------|
| B2-1 | Main | A new email, a valid password, and a display name | `201` with the body of sign-in; one user, one session | A, I |
| B2-2 | Error | An email that has an account | `409 auth.email_taken`; no new user | A |
| B2-3 | Edge | That email in other case, or with spaces around it | `409 auth.email_taken` | A |
| B2-4 | Error | A short password and an invalid display name together | `400 request.invalid` with both field codes | A |
| B2-5 | Edge | The same `Idempotency-Key` and body sent twice | The same response; one user | A |
| B2-6 | Error | No `Idempotency-Key` | `400 request.idempotency_key_required` | A |
| B2-7 | Edge | Six sign-ups from one IP address within an hour | The first five pass; the sixth returns `429 rate.limited` with `Retry-After` | A |
| B2-8 | Main | Any register response and its log line | Neither holds the password or its hash | A |
| B2-9 | Edge | The client kind is Web; then Mobile | The refresh token is set as the cookie of security.md, section 2.1, and is not in the body; then it is in the body and no cookie is set | A |

**B3 Sign in**

| Case | Kind | Given | Expected | Level |
|------|------|-------|----------|-------|
| B3-1 | Main | The right email and password | `200` with an access token and a refresh token; a session named from the device type and the client | A, I |
| B3-2 | Error | The right email and a wrong password | `401 auth.invalid_credentials` | A |
| B3-3 | Error | An email with no account | The same status, code, and body as B3-2 | A |
| B3-4 | Edge | The email in other case, or with spaces around it | Signs in | A |
| B3-5 | Edge | Eleven attempts for one email within 15 minutes, the last with the right password | The eleventh returns `429 rate.limited` with `Retry-After` | A |
| B3-6 | Edge | Eleven attempts from one IP address, each for a different email | The eleventh returns `429 rate.limited` | A |
| B3-7 | Edge | The 15 minutes have passed | Sign-in works again | A |
| B3-8 | Edge | A second sign-in by the same user from the same device ID | That user's earlier session on the device is ended; the devices list shows one row for the device | A, I |
| B3-9 | Edge | Another user signs in with the same device ID | The first user's session on that device still works | A |

**B4 Refresh with token rotation**

| Case | Kind | Given | Expected | Level |
|------|------|-------|----------|-------|
| B4-1 | Main | A valid refresh token | A new access token and a new refresh token; `last_used_at` is set | A, I |
| B4-2 | Error | The replaced refresh token, presented again 31 seconds after its replacement | `401 auth.session_ended`; the newer refresh token of that session fails as well | A, I |
| B4-3 | Error | The refresh token of a session that was signed out | `401 auth.session_ended` | A |
| B4-4 | Edge | A session last refreshed 29 days ago, and one 30 days ago | The first refreshes; the second returns `401 auth.session_ended` | A |
| B4-5 | Error | A refresh token that was never issued | `401 auth.session_ended` | A |
| B4-6 | Edge | The same refresh token sent twice at the same moment from one device | Both get a new pair; only the pair given last works; the session stays | I |
| B4-7 | Main | Web sends the cookie; Mobile sends the token in the body | Both refresh; Web gets the new cookie | A |
| B4-8 | Edge | A Web refresh from another `Origin` | `403 auth.origin_refused` | A |
| B4-9 | Main | The `sessions` table after a refresh | It holds hashes only, never a refresh token | I |
| B4-10 | Edge | The replaced refresh token presented again 29 seconds after its replacement, from the same device ID | A new pair; the pair issued before it stops working; the session stays | A, I |
| B4-11 | Error | The replaced refresh token presented again within 30 seconds, from another device ID | `401 auth.session_ended`; the session is ended | A |
| B4-12 | Edge | Two sessions refreshed yesterday, one signed in 179 days ago and one 180 days ago | The first refreshes; the second returns `401 auth.session_ended` | A |

**B5 Sign out**

| Case | Kind | Given | Expected | Level |
|------|------|-------|----------|-------|
| B5-1 | Main | A signed-in device signs out | Its refresh returns `401 auth.session_ended`, and its access token returns `401 auth.token_expired` at the next request | A |
| B5-2 | Main | A Web sign-out | The response clears the refresh cookie | A |
| B5-3 | Edge | The user's other devices | They stay signed in | A |
| B5-4 | Edge | Sign out sent a second time with the same access token | `401 auth.token_expired` | A |

**B6 Devices list and ending devices**

| Case | Kind | Given | Expected | Level |
|------|------|-------|----------|-------|
| B6-1 | Main | A user with three active sessions and one ended | The list has the three active ones, each with its name and last use, and marks the current one | A |
| B6-2 | Edge | Another user's sessions | They are never in the list | A |
| B6-3 | Main | `DELETE` on another session of the user | `204`; that device's refresh returns `401 auth.session_ended`, and its next request `401 auth.token_expired` | A |
| B6-4 | Error | `DELETE` on the current session | `422 auth.session_is_current`; the session stays | A |
| B6-5 | Error | `DELETE` on a session of another user, or on an unknown ID | `404 auth.session_not_found` for both | A |
| B6-6 | Main | `end-others` with three active sessions | The two others are ended; the current one still works | A |
| B6-7 | Edge | `end-others` with only the current session | `204`; nothing changes | A |

**B7 Read and edit the profile**

| Case | Kind | Given | Expected | Level |
|------|------|-------|----------|-------|
| B7-1 | Main | `GET /v1/me` for a new user | The display name and the email | A |
| B7-2 | Main | `PATCH /v1/me` with a valid display name | `200`; `GET /v1/me` returns the new name, trimmed | A |
| B7-3 | Error | A display name of 41 characters, of spaces only, or with a line break | `400 request.invalid` with `profile.display_name_invalid`; the name is unchanged | A |
| B7-4 | Error | `PATCH /v1/me` with an `email` field | `400 request.invalid`; the email is unchanged | A |
| B7-5 | Edge | The contract | No operation takes a user ID to read or edit a profile | C |

**B8 Protected endpoints test**

| Case | Kind | Given | Expected | Level |
|------|------|-------|----------|-------|
| B8-1 | Main | Every operation of the contract except the public ones of 4.2 and the health check, with no token | `401 auth.not_signed_in` | A |
| B8-2 | Main | The same operations with an expired token, and with a forged one | `401 auth.token_expired`; `401 auth.not_signed_in` | A |
| B8-3 | Edge | The same operations with the token of an ended session | `401 auth.token_expired` | A |
| B8-4 | Edge | The public operations and the health check, with no token | None answers `401 auth.not_signed_in` | A |
| B8-5 | Edge | A contract with one more operation | The test covers it with no change to the test | A |

**B9 Email sender**

| Case | Kind | Given | Expected | Level |
|------|------|-------|----------|-------|
| B9-1 | Main | An `email_tokens` row with `sent_at` empty | The job sends one email through the sender and sets `sent_at` | I |
| B9-2 | Edge | The job runs twice for the same row | One email | I |
| B9-3 | Error | Resend answers an error, or does not answer in time | The row stays unsent and the job is tried again; the error is logged without the email address | I |
| B9-4 | Main | An unsent row older than a minute, with the queue emptied | The scheduler enqueues it again, and it is sent | I |
| B9-5 | Main | `EMAIL_SENDER` set to SMTP on the local stack | The email is in Mailpit, with the link starting with `WEB_BASE_URL`; nothing leaves the machine | I |
| B9-8 | Error | Resend refuses the email with a `4xx` other than `429` | The row gets `failed_at`; neither the job nor the scheduler sends it again; Sentry gets a warning without the email address | I |
| B9-9 | Edge | Resend answers `429` | The row stays unsent and is tried again later | I |
| B9-6 | Main | Each purpose, in Vietnamese and in English | The subject and text in the row's language; the link points to the Web page of the purpose | U |
| B9-7 | Error | Production with no Resend key | The worker does not start, and says which setting is missing | U |

**B10 Request a password reset**

| Case | Kind | Given | Expected | Level |
|------|------|-------|----------|-------|
| B10-1 | Main | An email that has an account | `202`; one `email_tokens` row valid 30 minutes, in the request's language; one email | A, I |
| B10-2 | Error | An email with no account | The same status and body as B10-1; no row and no email | A |
| B10-3 | Edge | That email in other case, or with spaces around it | As B10-1 | A |
| B10-4 | Edge | A fourth request for one email within an hour | The same `202` and body; no new row and no email | A |
| B10-5 | Edge | An eleventh request from one IP address within an hour | `429 rate.limited` with `Retry-After` | A |
| B10-6 | Main | Two requests, then the first link is used | The first gives `410 auth.link_expired`; the second works | A |
| B10-7 | Main | The table and the log line | The table holds the token's hash only; the log holds neither the token nor the email | I |
| B10-8 | Error | No `Idempotency-Key` | `400 request.idempotency_key_required` | A |

**B11 Set a new password**

| Case | Kind | Given | Expected | Level |
|------|------|-------|----------|-------|
| B11-1 | Main | A valid link and a valid password | `204`; the new password signs in and the old one does not | A |
| B11-2 | Main | The user has three active sessions | Every one is ended: each refresh returns `401 auth.session_ended` | A |
| B11-3 | Error | A link used once already | `410 auth.link_expired`; the password is unchanged | A |
| B11-4 | Edge | A link 29 minutes old, and one 31 minutes old | The first works; the second gives `410 auth.link_expired` | A |
| B11-5 | Error | A token that was never issued | `410 auth.link_expired`, with the same body as B11-3 | A |
| B11-6 | Error | A short, a common, and a too long password | `400 request.invalid` with the field code; the link still works | A |
| B11-7 | Edge | The response | Carries no token and sets no cookie | A |

**B12 Email verification**

| Case | Kind | Given | Expected | Level |
|------|------|-------|----------|-------|
| B12-1 | Main | A user registers | One verification row valid 7 days and one email; the user is signed in; `GET /v1/me` returns `email_verified: false` | A, I |
| B12-2 | Main | The link is used, with no access token | `204`; `GET /v1/me` returns `email_verified: true` | A |
| B12-3 | Edge | The same link used a second time | `204` again | A |
| B12-4 | Error | A link 8 days old, and a token that was never issued | `410 auth.link_expired` for both | A |
| B12-5 | Main | Send again while the email is not verified | `204`; a new email; the earlier link gives `410 auth.link_expired` | A |
| B12-6 | Edge | Send again when the email is verified | `204`; no email | A |
| B12-7 | Edge | A fourth Send again within an hour | `429 rate.limited` with `Retry-After` | A |

### 7.2 Contract

**C0 Accounts contract draft**

| Case | Kind | Given | Expected | Level |
|------|------|-------|----------|-------|
| C0-1 | Main | The merged stub | A draft tag whose `openapi.json` has every endpoint of 4.2 | C |
| C0-2 | Main | Every code of 2.5, the field codes too | Text in Vietnamese and in English; the translation check passes | C |
| C0-3 | Edge | The draft against the last release tag | The breaking-change check passes: it only adds | C |

**C1 Accounts contract release**

| Case | Kind | Given | Expected | Level |
|------|------|-------|----------|-------|
| C1-1 | Main | The contract after B8 | No operation is marked `x-stub`; a release tag | C |
| C1-2 | Main | The backend against the released contract | Schemathesis passes on every accounts operation | C |
| C1-3 | Edge | An operation or a field added since the last draft | The check names it and passes; the integration cards take the change | C |
| C1-4 | Error | A change that breaks the last draft | The check fails and names it; a new draft comes before the release | C |

### 7.3 Web

One table per screen. The `a` cases belong to the mock card and run
against the mock API; the `b` cases belong to the integration card and
run on the local stack, which for Web is the stack of `compose.yaml` that
the CI job `e2e-smoke` starts (5.1). W9 is not split. Every `a` case that shows text is checked in
Vietnamese and in English.

**W1 Welcome and Register**

| Case | Card | Kind | Given | Expected | Level |
|------|------|------|-------|----------|-------|
| W1-1 | a | Main | A valid email, password, and display name | The user is signed in and sees Profile setup | S |
| W1-2 | a | Error | `400 request.invalid` with each field code of 2.5 | Each message shows at its field; what was typed stays | S |
| W1-3 | a | Error | `409 auth.email_taken` | The message for a taken email, with a way to Sign in | S |
| W1-4 | a | Error | `429 rate.limited` | The rate limit message, with the wait from `Retry-After` | S |
| W1-5 | a | Edge | The button is pressed twice | One request; a retry carries the same `Idempotency-Key` | S |
| W1-6 | a | Edge | The request fails with `500`, or there is no network | A general error; what was typed stays | S |
| W1-7 | b | Main | A new email on the local stack | The account exists: the user can sign out and sign in | E |
| W1-8 | b | Error | A taken email on the local stack | The message of W1-3 | E |

**W2 Sign in**

| Case | Card | Kind | Given | Expected | Level |
|------|------|------|-------|----------|-------|
| W2-1 | a | Main | The right email and password | My trips | S |
| W2-2 | a | Error | `401 auth.invalid_credentials` | One message that does not say which of the two was wrong | S |
| W2-3 | a | Error | `429 rate.limited` | The rate limit message, with the wait from `Retry-After` | S |
| W2-4 | a | Edge | An empty email or password | No request is sent | S |
| W2-5 | b | Main | An account on the local stack | Sign-in works; the start of journey J2 passes | E |

**W3 Token refresh and sign out**

| Case | Card | Kind | Given | Expected | Level |
|------|------|------|-------|----------|-------|
| W3-1 | a | Main | A request answered `401 auth.token_expired` | One refresh, then the request once more; the user sees no error | U |
| W3-2 | a | Error | The refresh is answered `401 auth.session_ended` | Welcome; the access token is gone from memory | U, S |
| W3-3 | a | Edge | Three requests answered `401 auth.token_expired` at the same moment | Exactly one refresh; all three are sent again | U |
| W3-4 | a | Edge | The request fails with `401` again after the refresh | No second refresh; Welcome | U |
| W3-5 | a | Main | Sign out | The sign-out request is sent, the access token is gone from memory, and the user is on Welcome | S |
| W3-6 | a | Error | Any time after signing in | `localStorage` and `sessionStorage` hold no token | U |
| W3-7 | b | Main | A page reload on the local stack | The user stays signed in, through the refresh cookie | E |
| W3-8 | b | Error | The session is ended on the local stack, then a request is made | Welcome | E |
| W3-9 | b | Error | A replaced refresh token sent again more than 30 seconds later, on the local stack | The session ends; the next request lands on Welcome | E |

**W4 Profile setup**

| Case | Card | Kind | Given | Expected | Level |
|------|------|------|-------|----------|-------|
| W4-1 | a | Main | The user has just registered | Profile setup, then My trips | S |
| W4-2 | a | Edge | The user signs in on a later day | Profile setup is not shown | S |
| W4-4 | a | Error | `400` with `profile.display_name_invalid` | The message at the field; what was typed stays | S |
| W4-5 | b | Main | A display name saved on the local stack | It is still there after a reload | E |

**W5 Profile and display name**

| Case | Card | Kind | Given | Expected | Level |
|------|------|------|-------|----------|-------|
| W5-1 | a | Main | The Profile screen | The display name, the email with no way to edit it, the devices, and Sign out | S |
| W5-2 | a | Main | A valid new display name | Saved and shown | S |
| W5-3 | a | Error | `400` with `profile.display_name_invalid` | The message at the field; the old name is still the saved one | S |
| W5-4 | a | Edge | The save fails with `500`, or there is no network | A general error; what was typed stays | S |
| W5-5 | b | Main | An edited name on the local stack | `GET /v1/me` returns it after a reload | E |

**W6 Devices on Profile**

| Case | Card | Kind | Given | Expected | Level |
|------|------|------|-------|----------|-------|
| W6-1 | a | Main | Three devices | Each with its name and last use; the current one is marked and cannot be ended | S |
| W6-2 | a | Main | One device is ended | It leaves the list | S |
| W6-3 | a | Main | Sign out other devices | Only the current device stays in the list | S |
| W6-4 | a | Error | Ending a device is answered `404 auth.session_not_found` | The list is loaded again without it; no error stays on screen | S |
| W6-5 | b | Main | Two browsers signed in on the local stack; one ends the other | The other lands on Welcome at its next request | E |

**W7 Forgot password and Set a new password**

| Case | Card | Kind | Given | Expected | Level |
|------|------|------|-------|----------|-------|
| W7-1 | a | Main | Forgot password with any email | One message: if an account exists, a link was sent | S |
| W7-2 | a | Error | `429 rate.limited` | The rate limit message, with the wait from `Retry-After` | S |
| W7-3 | a | Main | The page Set a new password with a valid link and a valid password | "Password changed", and a way to Sign in | S |
| W7-4 | a | Error | `410 auth.link_expired` | The message, with a way to ask for a new link | S |
| W7-5 | a | Error | `400` with each password field code | The message at the field; what was typed stays | S |
| W7-6 | a | Edge | The page has loaded | The address bar no longer shows the token, and no storage holds it | U |
| W7-7 | b | Main | An account on the local stack | Ask for a link, open it from Mailpit, set a new password, and sign in with it | E |

**W8 Email verification**

| Case | Card | Kind | Given | Expected | Level |
|------|------|------|-------|----------|-------|
| W8-1 | a | Main | The page Email verified with a valid link | "Email verified", signed in or not | S |
| W8-2 | a | Error | `410 auth.link_expired` | The message; when signed in, Send again | S |
| W8-3 | a | Main | Profile with `email_verified: false` | "Not verified" and Send again | S |
| W8-4 | a | Main | Send again | A message that the email was sent | S |
| W8-5 | a | Error | `429 rate.limited` on Send again | The rate limit message, with the wait from `Retry-After` | S |
| W8-6 | b | Main | Register on the local stack and open the link from Mailpit | Profile shows the email as verified after a reload | E |

**W9 Desktop shell sign-in**

| Case | Card | Kind | Given | Expected | Level |
|------|------|------|-------|----------|-------|
| W9-1 | -- | Main | Sign in from the Web build in the Desktop shell | The request names the client kind `desktop`; the refresh token from the body is stored through the command of D1 | U |
| W9-2 | -- | Main | A refresh in the Desktop shell | The token read through the command is sent in the body, and the new one replaces it through the command | U |
| W9-3 | -- | Main | Sign out in the Desktop shell | The token is deleted through the command | U |
| W9-4 | -- | Error | The command says the operating system's store is not available | The user stays signed in until the app closes, and signs in again at the next start (D2-3) | U |
| W9-5 | -- | Edge | The Web build in a browser | The client kind is `web`, and the command is never called | U |
| W9-6 | -- | Edge | Any time after signing in, in the Desktop shell | `localStorage` and `sessionStorage` hold no token | U |

### 7.4 Mobile

M1 to M6 take the cases of W1 to W6; M7 takes W7-1 and W7-2, and M8
takes W8-3 to W8-5, since the link pages are on the Web. The `a` cases
keep the level of their W case: widget tests at level S, or unit tests
at level U. The `b` cases are run by hand with the `dev` flavor against
dev, level M (5.1): "the local stack" in a W case means dev on Mobile,
and the refresh token goes in the body instead of the cookie, because end-to-end runs are
automated on Web only ([test-strategy.md](../../test-strategy.md),
section 6). Three cases change, M3 adds six, and M7 and M8 add one
each:

| Case | Card | Kind | Given | Expected | Level |
|------|------|------|-------|----------|-------|
| W3-6 | -- | -- | Does not apply on Mobile | Replaced by M3-1 | -- |
| W3-7 | b | Main | The app is closed and opened again, against dev | The user stays signed in | M |
| W6-5 | b | Main | A phone and a browser signed in; the browser ends the phone | The phone lands on Welcome at its next request | M |
| M3-1 | a | Main | After signing in | On iOS the refresh token is in the token file and nowhere else: not in the Keychain, not in shared preferences. On Android it is in `flutter_secure_storage` and nowhere else. | U |
| M3-2 | a | Main | The app starts with a refresh token in secure storage | It refreshes and opens My trips | S |
| M3-3 | a | Main | Sign out | The refresh token is deleted from where M3-1 found it | U |
| M3-4 | a | Edge | The app starts with a refresh token that is answered `401 auth.session_ended` | The token is deleted; Welcome | S |
| M3-5 | a | Main | The iOS token file | Its Data Protection is `complete` and it is excluded from backup; the Android token file is excluded from Auto Backup | U |
| M3-6 | b | Edge | Signed in on the `dev` flavor, then the app is deleted and installed again, on iOS and on Android | Welcome: the user must sign in | M |
| M7-1 | b | Main | Forgot password in the app, against dev with the product owner's account; the link from the product owner's inbox opened in the phone's browser | The new password is set on the Web page, and the user signs in with it in the app | M |
| M8-1 | b | Main | Register in the app against dev with the product owner's email; open the link from that inbox in the phone's browser | Profile shows the email as verified when it is opened again | M |

### 7.5 Desktop

**D1 Refresh token command**

| Case | Kind | Given | Expected | Level |
|------|------|-------|----------|-------|
| D1-1 | Main | Store, then read | The same token | U |
| D1-2 | Main | Delete, then read | Nothing | U |
| D1-3 | Edge | Store twice | The second token replaces the first | U |
| D1-4 | Edge | Delete with nothing stored | Succeeds | U |
| D1-5 | Error | The operating system's store is not available | The command says so; the app does not stop | U |
| D1-6 | Edge | The command's inputs | It takes no entry name: it can reach only TripMate's refresh token | U |

**D2 Stay signed in after restart**

Checked by hand on macOS, Windows, and Ubuntu LTS.

| Case | Kind | Given | Expected | Level |
|------|------|-------|----------|-------|
| D2-1 | Main | Sign in, quit, and open the app again | The user is still signed in | M |
| D2-2 | Main | Sign out, quit, and open the app again | Welcome; the token is gone from the operating system's store | M |
| D2-3 | Edge | Ubuntu with no Secret Service | The app works, and asks the user to sign in at each start | M |
| D2-4 | Edge | The session is ended from another device, then the app is opened | Welcome | M |
| D2-5 | Error | The webview's `localStorage` after signing in | No token | M |

## 8. Version History

| Version | Date | Changes |
|---------|------|---------|
| 1.0 | 2026-11-20 | First version: scope (AUTH-01 to AUTH-03; AUTH-04 to AUTH-06 later), behaviour for register, sign-in, sessions and profile, the error codes it adds, acceptance criteria by requirement ID, technical design, decisions and open questions, and 23 cards of size XS to M with checkpoints. |
| 1.1 | 2026-11-20 | Section 6: the backend and the clients are built at the same time. B0 publishes a draft contract (C0); every Web and Mobile card is split into a mock card against the draft and an integration card against the released contract (C1). 37 cards; checkpoints in their own table. |
| 1.2 | 2026-11-20 | Cards D1 and D2 cover Linux: the refresh token goes to Secret Service, D2 is checked by hand on Ubuntu LTS as well, and without a Secret Service the user signs in at each start. D2 is now size S. |
| 1.3 | 2026-11-20 | Integration cards work against the local stack in Docker instead of a preview backend; section 4.1 links the EPIC-11 spec for the foundation. |
| 1.4 | 2026-11-23 | Follows the new development flow. Every card has a risk level (section 6): the cards that change the contract, a table, tokens, or sessions are High, the others Low. Section 7 is new: the test cases of every card, with error and edge cases and their expected results. Writing them found seven points the spec did not decide, now open questions in 5.2: the client kind, a second sign-in from one device, a refresh token never issued, two refreshes at once, the codes for ending a device, the email in a profile edit, and where the display name in trips is tested. B0 adds this epic's IDs to the requirement-to-test report. |
| 1.5 | 2026-11-23 | Approved by the product owner, with every proposed answer. The nine open questions are now decisions in 5.1: no `Idempotency-Key` on sign-in and refresh, the client kind in the body, one session per device ID, the answers of refresh for an unknown token and for the same token sent twice, the codes for ending a device (added to 2.5), the email in a profile edit, the display name in trips moved to the EPIC-02 spec (case B7-6 removed), and no password reset in the app during the MVP. |
| 1.6 | 2026-11-30 | Reviewed again with the product owner; Status back to Proposed until the new text is approved. Password reset (AUTH-06) and email verification that never blocks (AUTH-07) are in this epic, sent by the worker through Resend; their links open the Web on every platform (2.6, 2.7, cards B9 to B12, W7, W8, M7, M8: 49 cards). A password has at most 128 characters. A replaced refresh token presented again within 30 seconds from the same device gets new tokens; a session ends 180 days after sign-in; a second sign-in ends the earlier session only for the same user and device. Mobile keeps the refresh token so that deleting the app deletes it: on iOS a file in the app's sandbox instead of the Keychain (security.md, section 2.1). Deleting the account is a release gate before the App Store. Decisions in 5.1, cards in 6, and cases in 7 follow. |
| 1.7 | 2026-11-30 | How emails are sent, as the product owner decided: on the local stack and in CI they go through SMTP to Mailpit, where a person and the end-to-end tests open the links; the settings `EMAIL_SENDER`, `RESEND_API_KEY`, `EMAIL_FROM`, and `WEB_BASE_URL`; until the beta dev and production send from Resend's test address, which reaches only the product owner, and the subdomain `mail.` of the TripMate domain is verified before the beta; a refusal of Resend is final and sets `email_tokens.failed_at` (4.3, decisions in 5.1, card B9, cases B9-5, B9-8, B9-9, W7-7, W8-6; M7-1 and M8-1 run against dev with the product owner's email, since Mac 2 runs no backend). |
| 1.8 | 2026-12-01 | Approved by the product owner, with the answers to what writing the task files found (5.1). The Web `b` cases run in CI on the stack of `compose.yaml`, and the Mobile `b` cases against dev. The number of trips on Profile and the Invitation preview after Profile setup move to the EPIC-02 spec (case W4-3 removed; B7-1 and W5-1 lose the trips). New Web card W9 for the Web build in the Desktop shell, between D1 and D2 (cases W9-1 to W9-6): 50 cards. B9 adds `email_tokens` and is High. New codes `auth.email_invalid` (B1-6) and `403 auth.origin_refused` (B4-8); `end-others` answers `204` (B6-7). New cases W3-9 (a reused token ends the session) and C1-4 (a break against the last draft fails C1). D1 declares its command in the app manifest and grants it. M3b's Done when no longer repeats W3b's reused token, which B4-2 and W3-9 prove. The Mobile `a` cases keep the level of their W case. |
| 1.9 | 2026-12-01 | Section 5.1: the eight decisions of 1.8 join the decisions table; a blank line had cut them off from it. No content changed. |
