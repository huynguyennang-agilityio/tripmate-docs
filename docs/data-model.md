# TripMate -- Data Model

**Document type:** Data Model (Database ERD)\
**Product:** TripMate\
**Status:** Approved\
**Version:** 1.10\
**Stage:** 3. UI/UX & Software Architecture Design\
**Page version:** [TripMate Data Model artifact](https://claude.ai/artifact/KBoRVLJ5qWK3f87PPDLV3H)

Terms follow [GLOSSARY.md](../GLOSSARY.md). Requirements and their IDs
are in [prd.md](../prd.md). How the system around this data is
organised is in [architecture.md](architecture.md); who may read or
change which records is in [security.md](security.md).

This document answers *what TripMate stores and which rules the
database keeps*. It holds the whole model in one place. Each epic's
spec says which tables and columns that epic adds or changes, and the
same change updates this document, so it always shows the current
model.

## 1. Entities by Area

Every entity, the module that owns it, and the requirements it serves.
Only the owning module writes to its tables
([architecture.md](architecture.md), section 4).

| Area | Entity | Holds | Module | PRD |
|------|--------|-------|--------|-----|
| People | `users` | A person's account and profile | `identity` | FR-01 |
| People | `credentials` | Password hash, or the Google or Apple identity, of a user | `identity` | AUTH-01, AUTH-05 |
| People | `sessions` | One signed-in device of a user, with its hashed refresh token | `identity` | AUTH-02 |
| People | `email_tokens` | A password reset or email verification link sent, with its hashed token | `identity` | AUTH-06, AUTH-07 |
| Trips | `trips` | Trip details, state, Trip currency, Budget per person, Day window | `trips` | FR-02 |
| Trips | `trip_members` | A user's membership of a trip: Owner or Member, current or Former member, join order | `trips` | FR-02 |
| Trips | `invitations` | The trip's Invitation: code, expiry, revoked time | `trips` | TRIP-03, TRIP-04, TRIP-09 |
| Discussion | `messages` | Discussion messages and TripMate's own messages | `discussion` | COL-01, COL-02 |
| Deciding | `proposals` | Proposals of every kind, their state and change set | `decisions` | COL-03 to COL-11 |
| Deciding | `votes` | One Vote per current Member per Proposal | `decisions` | COL-05 |
| Deciding | `idea_drafts` | Idea drafts from "Capture ideas" | `decisions` | AI-09 |
| Itinerary | `itinerary_days` | One day of the trip | `itinerary` | ITN-01 |
| Itinerary | `itinerary_items` | A place or activity on a day, with time, notes, Estimated cost, Visited or Skipped | `itinerary` | ITN-02 to ITN-10 |
| Itinerary | `saved_places` | Saved places shared by the trip | `itinerary` | ITN-07 |
| Places | `places` | Google place ID and the city of the place | `places` | ITN-05, ITN-06 |
| Bookings | `bookings` | Booking records | `bookings` | FR-06 |
| Bookings | `files` | Metadata of a stored file: owner, trip, type, size, storage key | `files` | BOOK-05, AUTH-04 |
| Tasks | `tasks` | Tasks and assignees | `tasks` | FR-07 |
| Money | `expenses` | Expenses: payer, amount, split kind, link to a booking | `money` | EXP-01 to EXP-06 |
| Money | `expense_shares` | Each Participant's share of an Expense | `money` | EXP-03 to EXP-05 |
| Money | `settlements` | Settlements recorded between two Members | `money` | EXP-10 |
| Readiness | `gap_states` | Acknowledgements, snoozes, and Nudge history of each Gap | `readiness` | FR-10 |
| Readiness | `nudges` | Each posted Nudge and the Gaps it covered | `readiness` | RDY-04 |
| Notifications | `notifications` | Personal in-app notifications (P1) | `notifications` | COL-07 |
| Assistant | `assistant_requests` | Each assistant request, its status, token use and cost | `assistant` | FR-04 |
| System | `audit_entries` | The Audit log | `audit` | PRD section 3.2 |
| System | `outbox_events` | Domain events waiting to be published | `platform` | [architecture.md](architecture.md), section 5.2 |
| System | `outbox_trip_seqs` | The last `trip_seq` given to each trip's events | `platform` | [architecture.md](architecture.md), section 5.2 |
| System | `idempotency_keys` | Keys of recent create requests and their responses | `platform` | FR-08 |

## 2. Entity Relationship Diagrams

The model is drawn in four parts so each stays readable. Columns shown
are the ones that carry a rule; section 4 lists the constraints.

### 2.1 People, trips, and discussion

```mermaid
erDiagram
    USERS ||--o{ CREDENTIALS : "proves identity with"
    USERS ||--o{ SESSIONS : "signs in with"
    USERS ||--o{ EMAIL_TOKENS : "is sent"
    USERS ||--o{ TRIP_MEMBERS : "is"
    TRIPS ||--|{ TRIP_MEMBERS : "has"
    TRIPS ||--o{ INVITATIONS : "has, one active"
    TRIPS ||--o{ MESSAGES : "has"
    TRIP_MEMBERS ||--o{ MESSAGES : "writes"

    USERS {
        uuid id PK
        citext email UK
        text display_name
        uuid avatar_file_id FK
        timestamptz email_verified_at
    }
    SESSIONS {
        uuid id PK
        uuid user_id FK
        uuid device_id
        text client_kind
        text refresh_token_hash
        text replaced_token_hash
        timestamptz replaced_at
        text device_name
        timestamptz created_at
        timestamptz last_used_at
        timestamptz expires_at
        timestamptz revoked_at
    }
    EMAIL_TOKENS {
        uuid id PK
        uuid user_id FK
        text purpose
        text token_hash UK
        text locale
        timestamptz expires_at
        timestamptz used_at
        timestamptz sent_at
        timestamptz failed_at
    }
    TRIPS {
        uuid id PK
        text name
        uuid destination_place_id FK
        date start_date
        date end_date
        text time_zone
        char3 currency
        bigint budget_per_person
        time day_window_start
        time day_window_end
        text state
        text state_before
        int version
    }
    TRIP_MEMBERS {
        uuid id PK
        uuid trip_id FK
        uuid user_id FK
        text role "owner or member"
        text status "current or former"
        bigint join_seq
        timestamptz left_at
    }
    INVITATIONS {
        uuid id PK
        uuid trip_id FK
        char8 code UK
        timestamptz expires_at
        timestamptz revoked_at
    }
    MESSAGES {
        uuid id PK
        uuid trip_id FK
        uuid author_member_id FK "empty for TripMate's own"
        text body "Member text"
        text message_key "TripMate's own"
        jsonb params
        timestamptz created_at
    }
```

### 2.2 Deciding together and the Itinerary

```mermaid
erDiagram
    TRIPS ||--o{ PROPOSALS : "has"
    PROPOSALS ||--o{ VOTES : "receives"
    TRIP_MEMBERS ||--o{ VOTES : "casts"
    TRIP_MEMBERS ||--o{ PROPOSALS : "is Author of"
    PROPOSALS |o--o{ PROPOSALS : "is Duplicate of"
    TRIPS ||--o{ IDEA_DRAFTS : "has"
    TRIPS ||--o{ ITINERARY_DAYS : "has"
    ITINERARY_DAYS ||--o{ ITINERARY_ITEMS : "holds"
    PROPOSALS }o--o| ITINERARY_ITEMS : "is about"
    PLACES ||--o{ ITINERARY_ITEMS : "is visited by"
    TRIPS ||--o{ SAVED_PLACES : "has"
    PLACES ||--o{ SAVED_PLACES : "is saved as"

    PROPOSALS {
        uuid id PK
        uuid trip_id FK
        text kind "place, itinerary_change, poll"
        text status
        uuid author_member_id FK
        uuid target_item_id FK
        jsonb change_set
        uuid duplicate_of FK
        text source "member, assistant, idea_draft"
        timestamptz closed_at
    }
    VOTES {
        uuid proposal_id FK
        uuid member_id FK
        text choice "yes, no, or poll option"
        timestamptz cast_at
    }
    IDEA_DRAFTS {
        uuid id PK
        uuid trip_id FK
        jsonb content
        uuid published_proposal_id FK
        timestamptz dismissed_at
    }
    ITINERARY_DAYS {
        uuid id PK
        uuid trip_id FK
        date day
        int version
    }
    ITINERARY_ITEMS {
        uuid id PK
        uuid day_id FK
        uuid place_id FK
        text title
        int position
        time planned_time
        int duration_minutes
        bigint estimated_cost
        bool estimated_by_ai
        text progress "visited or skipped"
        int version
    }
    PLACES {
        uuid id PK
        text provider "google"
        text provider_place_id UK
        text city
    }
    SAVED_PLACES {
        uuid id PK
        uuid trip_id FK
        uuid place_id FK
        uuid saved_by_member_id FK
    }
```

### 2.3 Bookings, tasks, and money

```mermaid
erDiagram
    TRIPS ||--o{ BOOKINGS : "has"
    TRIP_MEMBERS |o--o{ BOOKINGS : "is responsible for"
    BOOKINGS ||--o{ FILES : "has documents"
    TRIPS ||--o{ TASKS : "has"
    TRIP_MEMBERS |o--o{ TASKS : "is assigned"
    TRIPS ||--o{ EXPENSES : "has"
    TRIP_MEMBERS ||--o{ EXPENSES : "pays"
    EXPENSES ||--|{ EXPENSE_SHARES : "is split into"
    TRIP_MEMBERS ||--o{ EXPENSE_SHARES : "owes"
    BOOKINGS |o--o| EXPENSES : "is added as"
    TRIPS ||--o{ SETTLEMENTS : "has"
    TRIP_MEMBERS ||--o{ SETTLEMENTS : "pays or receives"

    BOOKINGS {
        uuid id PK
        uuid trip_id FK
        text category
        text status "to_book, booked, cancelled"
        uuid responsible_member_id FK
        uuid payer_member_id FK
        bigint amount
        timestamptz starts_at
        timestamptz ends_at
        date check_in
        date check_out
        bool overnight
        timestamptz deleted_at
        int version
    }
    TASKS {
        uuid id PK
        uuid trip_id FK
        text title
        uuid assignee_member_id FK
        date due_date
        text status "to_do, in_progress, completed, cancelled"
        timestamptz deleted_at
        int version
    }
    EXPENSES {
        uuid id PK
        uuid trip_id FK
        uuid payer_member_id FK
        bigint amount
        text split_kind "equal, custom, percentage"
        uuid booking_id FK
        timestamptz deleted_at
        int version
    }
    EXPENSE_SHARES {
        uuid expense_id FK
        uuid member_id FK
        bigint amount
    }
    SETTLEMENTS {
        uuid id PK
        uuid trip_id FK
        uuid from_member_id FK
        uuid to_member_id FK
        bigint amount
        timestamptz deleted_at
        int version
    }
```

### 2.4 Readiness and system records

```mermaid
erDiagram
    TRIPS ||--o{ GAP_STATES : "tracks"
    TRIPS ||--o{ NUDGES : "receives"
    NUDGES ||--|| MESSAGES : "is posted as"
    TRIPS ||--o{ AUDIT_ENTRIES : "records"
    USERS ||--o{ AUDIT_ENTRIES : "acts in"
    TRIPS ||--o{ ASSISTANT_REQUESTS : "has"
    TRIPS ||--o{ OUTBOX_EVENTS : "emits"
    TRIPS ||--o| OUTBOX_TRIP_SEQS : "numbers its events with"

    GAP_STATES {
        uuid trip_id FK
        text gap_key "type and subject"
        timestamptz acknowledged_at
        uuid acknowledged_by FK
        timestamptz snoozed_until
        timestamptz last_nudged_at
    }
    NUDGES {
        uuid id PK
        uuid trip_id FK
        text reason "daily, confirm, day_before"
        text_array gap_keys
        uuid message_id FK
        timestamptz posted_at
    }
    AUDIT_ENTRIES {
        bigint id PK
        uuid trip_id FK
        uuid actor_user_id FK
        text action
        text entity
        uuid entity_id
        jsonb before
        jsonb after
        timestamptz at
    }
    ASSISTANT_REQUESTS {
        uuid id PK
        uuid trip_id FK
        uuid member_id FK
        text kind
        text status
        int input_tokens
        int output_tokens
        uuid result_proposal_id FK
    }
    OUTBOX_EVENTS {
        bigint id PK
        uuid trip_id FK
        bigint trip_seq
        text type
        jsonb payload
        timestamptz created_at
        timestamptz published_at
    }
    OUTBOX_TRIP_SEQS {
        uuid trip_id PK, FK
        bigint last_seq
    }
```

## 3. Conventions

| Topic | Rule | Why |
|-------|------|-----|
| Identifiers | UUIDv7 for every entity, except the append-only `audit_entries` and `outbox_events`, which use a `bigint` sequence | Safe to expose and sortable by time; sequences keep the logs in strict order |
| Names | Tables in plural snake case; foreign keys end in `_id`; members are referenced by `trip_members.id`, never by `users.id`, inside a trip | A Former member who rejoins is the same row (ADR-0003) |
| Trip scope | Every trip-scoped table has a non-null `trip_id`; every query goes through a repository that requires it | PRD business rule 2 |
| Money | `bigint` in the smallest unit of the Trip currency; the currency lives on `trips` only | ADR-0001 |
| Join order | `trip_members.join_seq` comes from a sequence and is kept when a Former member rejoins | Remainders and hub ties go by join order (ADR-0001, ADR-0004) |
| Time | `timestamptz` in UTC for moments. Trip dates and Itinerary days are `date` values read in `trips.time_zone`, which is set from the creating Member's device when the trip is created. The Day window and planned times are `time` values, local at the place and never converted | Trip time zone rules (FR-02): a trip starts and ends in the time zone of the place the group departs from |
| Concurrency | A `version` column on every record Members edit, raised by one on each write; a write must name the version it read | PRD business rule 14 |
| Deletion | Expenses, Settlements, bookings, and tasks are soft-deleted with `deleted_at`; trips are never deleted, only Cancelled or Archived | PRD business rules 12 and 13 |
| Enumerations | Stored as `text` with a `CHECK` constraint, not a PostgreSQL enum type | Adding a value needs no table rewrite |
| TripMate's own messages | `message_key` plus `params`, never text | PRD section 6 |
| Text from Members | Stored as written, plain text, never HTML | Shown as written, never translated (PRD section 6); see [security.md](security.md) |

## 4. Constraints the Database Keeps

The domain rules run in the backend's pure functions
([architecture.md](architecture.md), section 4). The database adds a
second line of defence for the rules that must never break.

| Table | Constraint | Rule from |
|-------|------------|-----------|
| `sessions` | Partial unique index: one row per `(user_id, device_id)` with `revoked_at` empty | One session per user and device (EPIC-01 spec, section 2.3) |
| `email_tokens` | Partial unique index: one row per `(user_id, purpose)` with `used_at` empty; `purpose` is `password_reset` or `email_verification` | A new link makes the earlier one stop working (AUTH-06, AUTH-07) |
| `trip_members` | Unique `(trip_id, user_id)` | A person is one Member of a trip, also after rejoining (ADR-0003) |
| `trip_members` | Exactly one row per trip with `role = 'owner'` and `status = 'current'`, by a partial unique index | Business rule 1 |
| `trip_members` | At most 20 rows with `status = 'current'` per trip, checked in the join transaction under a row lock on the trip | FR-02 Invitation rules |
| `invitations` | Partial unique index: one row per trip with `revoked_at` empty | One Invitation at a time (FR-02) |
| `invitations` | `code` unique, 8 characters from the alphabet without 0, O, 1, I, L, stored in upper case | FR-02 Invitation rules |
| `votes` | Primary key `(proposal_id, member_id)` | One Vote per Member per Proposal (FR-03) |
| `proposals` | `duplicate_of` must point to a different Proposal of the same trip | COL-10 |
| `itinerary_days` | Unique `(trip_id, day)`; `day` within the trip's dates is checked by the service when dates change | FR-05 |
| `expenses` | `amount > 0` | FR-08 |
| `expense_shares` | Primary key `(expense_id, member_id)`; `amount >= 0`; the shares add up to the Expense amount, checked by a deferred constraint trigger at commit | "Expense splits must sum exactly to the Expense total" (FR-08) |
| `expenses` | `booking_id` unique where not deleted | An Expense added from a booking is counted once (FR-06, FR-08) |
| `settlements` | `from_member_id <> to_member_id`; `amount > 0` | No Member pays themselves (FR-08) |
| `trips` | `currency` cannot change once an Expense or Settlement exists, checked by a trigger | Trip detail rules (FR-02), ADR-0001 |
| `audit_entries` | The application role has `INSERT` and `SELECT` only; no `UPDATE` or `DELETE` | The Audit log cannot be rewritten |
| `outbox_events` | Unique `(trip_id, trip_seq)` | A trip's events are numbered without gaps or repeats ([api-design.md](api-design.md), section 5) |

## 5. Values That Are Computed, Not Stored

These values are computed from the records each time they are read. A
trip has at most 20 Members and a few hundred records, so computing is
cheap, and there is no stored total that can drift away from the
records. The rule behind each value, and the module it lives in, are
in [architecture.md](architecture.md), section 4.

| Value | Computed from |
|-------|---------------|
| Group Budget | `budget_per_person` times current Members |
| Balances | `expenses`, `expense_shares`, `settlements` not deleted |
| Settlement plan | Balances |
| Spending against the Budget | Expenses and the group Budget, also per Member |
| Feasibility warnings | Items, planned times, travel times, Estimated costs, bookings not yet added as an Expense, the Day window, the group Budget |
| Gaps and the Readiness checklist | Trip details, Itinerary, bookings, tasks, Feasibility warnings, `gap_states` |
| Proposal outcome | Votes and current Members |
| Visited, Skipped, and remaining counts | `itinerary_items.progress` |

The stored Proposal `status` is the outcome at the moment a Proposal
closes. Once closed it never changes (FR-03).

## 6. System Records

### 6.1 Audit log

- One `audit_entries` row for every change to trip details and state,
  membership, the Itinerary, Proposals and Votes, bookings, tasks,
  Expenses, Settlements, and Gap acknowledgements (PRD section 3.2).
- Written in the same transaction as the change, by the module that
  makes it, through the `audit` service.
- `before` and `after` hold the changed fields only, so the history of
  any record can be shown as "who changed what, from what, to what".
- Entries are kept for the life of the trip and are never edited.
- Members see the history of their trip; a Former member sees only the
  entries about Expenses they took part in and Settlements
  ([security.md](security.md)).

### 6.2 Outbox

- `outbox_events` gets one row per domain event, in the same
  transaction as the change ([architecture.md](architecture.md),
  section 5.2).
- `trip_seq` numbers a trip's events without gaps, so a client can tell
  whether it missed any ([api-design.md](api-design.md), section 5).
- `outbox_trip_seqs` holds one row per trip with the last `trip_seq`
  given. Adding an event raises it by one in the same transaction, so
  a rolled-back transaction gives its number back, and a second
  transaction of the same trip waits for the first. It is a stored
  value on purpose: numbering from the highest `trip_seq` left in
  `outbox_events` would start again at 1 once the published rows of a
  quiet trip are deleted.
- `created_at` is when the event was added (the database clock, not
  the start of the transaction); it is the `at` of the realtime event
  and the age that cleanup reads.
- The worker publishes rows in `id` order and sets `published_at`.
  Published rows are deleted after 7 days.

### 6.3 Idempotency keys

- `idempotency_keys` holds the key with its owner, a hash of the
  request body, the response status, and the response body. The owner
  is `user_id` when the caller is signed in and `device_id` before
  sign-in, for registering.
- The same key with the same body returns the stored response; the
  same key with a different body returns `409
  request.idempotency_mismatch`.
- Rows are deleted after 24 hours.
- Its columns, following card F7 of EPIC-11:

| Column | Meaning |
|--------|---------|
| `id` | The row's own number, its primary key |
| `key` | The `Idempotency-Key` the client sent, a UUID |
| `user_id` | The owner when signed in; empty before sign-in |
| `device_id` | The owner before sign-in; empty when `user_id` is set |
| `method`, `path` | The request the key was first used for |
| `request_hash` | SHA-256 of the method, the path, and the body (EPIC-11 spec, section 2.4) |
| `status` | The stored response's status; empty while the request runs |
| `response_headers` | The stored `Location`, `ETag`, `Content-Type`, and `Retry-After` |
| `response_body` | The stored response's body |
| `created_at` | When the first request started |
| `completed_at` | When its response was stored; empty while the request runs |

- A key is unique per `(user_id, key)` when `user_id` is set, and per
  `(device_id, key)` before sign-in.
- Exactly one of `user_id` and `device_id` is set.

## 7. What Is Stored Where

| Data | Stored in | Kept for |
|------|-----------|----------|
| All trip, Member, money, and Audit log records | PostgreSQL | For the life of the account; nothing financial is deleted |
| Outbox events | PostgreSQL | Until published, then 7 days |
| Idempotency keys | PostgreSQL | 24 hours |
| Google place IDs and the city of each place | PostgreSQL, `places` | Indefinitely, as the Google terms allow |
| Other Google place content and travel times | Redis cache | No longer than the Google terms allow; fetched again when needed |
| Recent events per trip for reconnecting clients | Redis | 24 hours |
| Job queue, rate-limit counters | Redis | Seconds to days; rebuilt from PostgreSQL if lost |
| Booking documents and avatars | Cloudflare R2, private bucket; metadata in `files` | Until the record that owns them is deleted |
| Offline Itinerary on Desktop | SQLite on the user's machine | Replaced at each sync; cleared at sign-out |

## 8. Migrations

- Alembic migrations live in `tripmate-backend` and run as a release
  step before the new version takes traffic.
- Every change is expand-then-contract: add the new column or table,
  deploy code that writes both, backfill, switch reads, and remove the
  old one in a later release. The previous version keeps working at
  every step, so a rollback is a redeploy.
- A migration that changes a table in this document updates this
  document in the same epic.

## 9. Version History

| Version | Date | Changes |
|---------|------|---------|
| 1.0 | 2026-11-19 | First version: every entity with its module and requirements, four entity relationship diagrams, naming and storage conventions, constraints the database keeps, values computed instead of stored, Audit log, outbox and idempotency records, what is stored where, migrations. Header links to the page version of this document. |
| 1.1 | 2026-11-19 | Section 5 no longer names the function behind each computed value; architecture.md owns that list. References follow the new section numbers of architecture.md and api-design.md. |
| 1.2 | 2026-11-19 | Status: Approved. The product owner approved the document; no content changes. |
| 1.3 | 2026-11-19 | `credentials` also holds an Apple identity, following AUTH-05 in prd.md. |
| 1.4 | 2026-11-19 | Time convention follows the Trip time zone rules in prd.md: `trips.time_zone` comes from the creating Member's device and is used for dates; the Day window and planned times are local at the place. |
| 1.5 | 2026-11-20 | `sessions` gains `replaced_token_hash`, to recognize a reused refresh token, and `last_used_at`, for the devices list, following the EPIC-01 spec. |
| 1.6 | 2026-11-20 | Section 6.3: an idempotency key belongs to the device ID before sign-in, following the EPIC-11 spec. |
| 1.7 | 2026-11-26 | Outbox, following card F8 of EPIC-11: `outbox_events` gains `created_at` and a unique `(trip_id, trip_seq)`; the new table `outbox_trip_seqs` keeps each trip's last `trip_seq` so numbering has no gap and survives the cleanup of published rows (sections 1, 2.4, 4, and 6.2). |
| 1.8 | 2026-11-27 | Section 6.3, following card F7 of EPIC-11: the columns of `idempotency_keys`, with the method and path, the stored headers, and `completed_at` for a request still running, its two unique keys, and the rule that exactly one owner is set. |
| 1.9 | 2026-11-30 | Following the EPIC-01 spec: `sessions` gains `device_id`, `client_kind`, `created_at`, and `replaced_at`, with one open session per user and device; `users` gains `email_verified_at`; the new table `email_tokens` holds password reset and email verification links (sections 1, 2.1, and 4). |
| 1.10 | 2026-11-30 | `email_tokens` gains `failed_at`, set when the email service refuses the email for good, so the worker and the scheduler leave the row ([EPIC-01 spec](specs/epic-01/spec.md), section 4.3). |
