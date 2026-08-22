# Cadence — Database schema

> Data specification. Derived from `docs/PRODUCT.md`, which stays the product
> source of truth. This file is the source of truth for the Prisma schema.
> Written and maintained by me. Claude Code reads it, never rewrites it.

Postgres (Supabase). Prisma 6.19.3. All tables `snake_case` via `@@map`,
all columns `snake_case` via `@map`. Prisma models are `PascalCase`.

---

## Global conventions

| Concern | Rule |
|---|---|
| Primary keys | `uuid` — `@default(dbgenerated("gen_random_uuid()")) @db.Uuid` |
| Timestamps | `created_at` / `updated_at`, `DateTime @db.Timestamptz(6)`, `@updatedAt` |
| Soft delete | none — real deletes, `onDelete: Cascade` where the child cannot outlive the parent |
| Money | `Decimal @db.Decimal(14, 2)` — never `Float` |
| FX rate | `Decimal @db.Decimal(18, 8)` |
| Currency | `String @db.Char(3)` — ISO 4217 |
| Country | `String @db.Char(2)` — ISO 3166-1 alpha-2 |
| Instants | `DateTime @db.Timestamptz(6)`, **always UTC** |
| Local time | never stored as a bare wall clock. UTC instant + `iana_zone` column. The original local string, if it matters, lives in `raw_ingestions.extracted_json` |
| Free-form payloads | `Json @db.JsonB` |
| Enums | native Postgres enums via Prisma `enum` |

**Timezone invariant.** Every instant column has a sibling `*_iana_zone` column
holding the IANA zone **of the place**, resolved from the IATA code or the GPS
coordinates. Never inferred from the user's browser, never produced by the LLM.

---

## Table of contents

Identity & humans — `profiles`, `traveler_profiles`, `traveler_health`,
`traveler_dietary`, `traveler_medications`, `family_links`, `travel_documents`

Trip & plan — `trips`, `trip_participants`, `bookings`, `booking_travelers`

Reference & geo — `places`, `route_legs`, `country_rules`, `public_holidays`

Money — `expenses`, `expense_shares`

Ingestion — `raw_ingestions`

18 tables. 16 come from `PRODUCT.md`; `traveler_medications` and
`public_holidays` are additions, justified in their own sections.

---

# 1. Identity & humans

## `profiles`

An **account**. One row per person who can log in. Mirrors `auth.users`;
`id` is the Supabase auth uid, not generated here.

| Column | Type | Notes |
|---|---|---|
| `id` | uuid PK | equals `auth.users.id` — no default |
| `email` | text | unique |
| `display_name` | text | |
| `avatar_url` | text? | |
| `locale` | text | default `'fr-FR'` |
| `home_iana_zone` | text | default `'Europe/Paris'` |
| `base_currency` | char(3) | default `'EUR'` — the currency every balance is converted to |
| `ingestion_alias` | text? | unique — the dedicated forwarding address local-part |
| `created_at` / `updated_at` | timestamptz | |

## `traveler_profiles`

A **human being who travels**. Deliberately separate from `profiles`: a
4-year-old has constraints but no account, and the rules engine reasons about
travelers, never about accounts.

| Column | Type | Notes |
|---|---|---|
| `id` | uuid PK | |
| `owner_id` | uuid FK → `profiles.id` | the account that created and manages this traveler. `onDelete: Cascade` |
| `account_id` | uuid? FK → `profiles.id` | unique. Set when this traveler has their own login. `onDelete: SetNull` |
| `first_name` / `last_name` | text | |
| `birth_date` | date? | drives every "minor" and "child" rule — family C and D |
| `nationality` | char(2)? | joins `country_rules.nationality_country` |
| `residence_country` | char(2)? | |
| `earliest_wake_time` | time? | family D — MAX aggregation |
| `latest_end_time` | time? | family D — MIN aggregation |
| `max_activities_per_day` | int? | family D — MIN aggregation |
| `break_minutes_per_day` | int? | family D |
| `nap_required` | boolean | default `false`, family D |
| `nap_window_start` / `nap_window_end` | time? | |
| `prefers_local_over_touristic` | boolean | default `false` |
| `notes` | text? | |
| `created_at` / `updated_at` | timestamptz | |

Index: `(owner_id)`, unique `(account_id)`.

Non-sensitive pace preferences live here. Anything medical or mobility-related
is in `traveler_health` — see below.

## `traveler_health`

**GDPR special category.** `PRODUCT.md` requires health and mobility data in a
separate table with its own policies. One row per traveler.

| Column | Type | Notes |
|---|---|---|
| `id` | uuid PK | |
| `traveler_id` | uuid FK → `traveler_profiles.id` | **unique**, `onDelete: Cascade` |
| `wheelchair_user` | boolean | default `false` — family D, ANY aggregation |
| `max_walk_km_per_day` | Decimal(5,2)? | family D, MIN aggregation |
| `stairs_ok` | boolean | default `true` |
| `needs_elevator` | boolean | default `false` |
| `mobility_notes` | text? | |
| `conditions` | jsonb | default `[]` — free-form list of conditions |
| `created_at` / `updated_at` | timestamptz | |

## `traveler_dietary`

One row **per constraint**, not per traveler — a person can be vegetarian and
allergic to peanuts. Families E and F.

| Column | Type | Notes |
|---|---|---|
| `id` | uuid PK | |
| `traveler_id` | uuid FK → `traveler_profiles.id` | `onDelete: Cascade` |
| `kind` | enum `DietaryKind` | `DIET \| ALLERGY \| INTOLERANCE \| RELIGIOUS` |
| `label` | text | `VEGETARIAN`, `PEANUT`, `GLUTEN`, `HALAL`… |
| `severity` | enum `DietarySeverity` | `PREFERENCE \| STRICT \| LIFE_THREATENING` — drives violation severity |
| `notes` | text? | |
| `created_at` / `updated_at` | timestamptz | |

Unique `(traveler_id, kind, label)`.

## `traveler_medications`

**Addition, not in `PRODUCT.md`.** Family E contains the rule *"réserve de
traitement insuffisante"*, which needs a daily dose and a quantity on hand per
medication. It is not computable from a single row per traveler, so it needs
its own table.

| Column | Type | Notes |
|---|---|---|
| `id` | uuid PK | |
| `traveler_id` | uuid FK → `traveler_profiles.id` | `onDelete: Cascade` |
| `label` | text | |
| `doses_per_day` | Decimal(5,2) | |
| `units_on_hand` | int? | |
| `requires_refrigeration` | boolean | default `false` |
| `requires_prescription_abroad` | boolean | default `false` |
| `notes` | text? | |
| `created_at` / `updated_at` | timestamptz | |

Same GDPR regime as `traveler_health`.

## `family_links`

Directed relations between travelers. Family C needs it for the minor exit
authorisation rule: which adult on the trip is the guardian of which minor.

| Column | Type | Notes |
|---|---|---|
| `id` | uuid PK | |
| `from_traveler_id` | uuid FK → `traveler_profiles.id` | `onDelete: Cascade` |
| `to_traveler_id` | uuid FK → `traveler_profiles.id` | `onDelete: Cascade` |
| `relation` | enum `FamilyRelation` | `PARENT_OF \| GUARDIAN_OF \| SPOUSE_OF \| SIBLING_OF` |
| `created_at` | timestamptz | |

Unique `(from_traveler_id, to_traveler_id, relation)`.
Check: `from_traveler_id <> to_traveler_id`.

## `travel_documents`

The vault. Family C reads `expires_on` directly.

| Column | Type | Notes |
|---|---|---|
| `id` | uuid PK | |
| `traveler_id` | uuid FK → `traveler_profiles.id` | `onDelete: Cascade` |
| `type` | enum `DocumentType` | `PASSPORT \| NATIONAL_ID \| VISA \| RESIDENCE_PERMIT \| DRIVING_LICENSE \| IDP \| INSURANCE \| EHIC \| VACCINATION \| MINOR_EXIT_AUTHORIZATION \| OTHER` |
| `label` | text? | user-facing name |
| `issuing_country` | char(2)? | |
| `number_ciphertext` | bytea? | **ciphertext only.** Never plaintext, never returned by any endpoint |
| `number_iv` / `number_salt` | bytea? | AES-GCM params, client-side derived |
| `issued_on` | date? | |
| `expires_on` | date? | **cleartext** — the rules engine needs it |
| `storage_path` | text? | private Supabase bucket key. Never a public URL |
| `storage_iv` / `storage_salt` | bytea? | |
| `covers_countries` | char(2)[] | for visas — which countries this document covers |
| `created_at` / `updated_at` | timestamptz | |

Index `(traveler_id, type)`, `(expires_on)`.

**API contract, structural not advisory:** the Zod response schema for this
table must not contain `number_ciphertext`, `number_iv`, `number_salt`. A
field that is never in the response type cannot leak.

---

# 2. Trip & plan

## `trips`

| Column | Type | Notes |
|---|---|---|
| `id` | uuid PK | |
| `owner_id` | uuid FK → `profiles.id` | `onDelete: Cascade` |
| `title` | text | |
| `destination_city` | text | |
| `destination_country` | char(2) | |
| `place_id` | uuid? FK → `places.id` | primary destination, `onDelete: SetNull` |
| `iana_zone` | text | the trip's anchor zone, resolved from the destination. **Never defaulted to UTC** — refuse creation instead |
| `start_date` | date | |
| `end_date` | date | |
| `status` | enum `TripStatus` | `DRAFT \| PLANNED \| ONGOING \| PAST \| CANCELLED` |
| `budget_amount` | Decimal(14,2)? | family G |
| `budget_currency` | char(3)? | |
| `base_currency` | char(3) | default `'EUR'` — the currency this trip's balance settles in |
| `cover_image_url` | text? | |
| `created_at` / `updated_at` | timestamptz | |

Check `end_date >= start_date`. Index `(owner_id, start_date)`.

## `trip_participants`

Join between a trip and a traveler, carrying the sharing model.

| Column | Type | Notes |
|---|---|---|
| `id` | uuid PK | |
| `trip_id` | uuid FK → `trips.id` | `onDelete: Cascade` |
| `traveler_id` | uuid FK → `traveler_profiles.id` | `onDelete: Cascade` |
| `role` | enum `ParticipantRole` | `OWNER \| EDITOR \| VIEWER` |
| `invite_status` | enum `InviteStatus` | `PENDING \| ACCEPTED \| DECLINED` — family H reads this |
| `can_view_documents` | boolean | default `false`. **Sharing a trip is not sharing documents** — two distinct permissions, per `PRODUCT.md` |
| `invited_at` | timestamptz | |
| `responded_at` | timestamptz? | |

Unique `(trip_id, traveler_id)`.

## `bookings`

The centre of the model. One table with a `type` discriminator plus a typed
JSONB payload — the alternative (one table per booking type) makes the
chronological timeline query and the rules engine painful.

| Column | Type | Notes |
|---|---|---|
| `id` | uuid PK | |
| `trip_id` | uuid FK → `trips.id` | `onDelete: Cascade` |
| `type` | enum `BookingType` | `FLIGHT \| TRAIN \| BUS \| FERRY \| CAR_RENTAL \| TRANSFER \| ACCOMMODATION \| RESTAURANT \| ACTIVITY \| OTHER` |
| `title` | text | |
| `provider_name` | text? | Air France, Booking.com… |
| `confirmation_number` | text? | dedup key — `PRODUCT.md` pipeline rule 4 is UPDATE, not INSERT |
| `status` | enum `BookingStatus` | `CONFIRMED \| PENDING \| CANCELLED` |
| `start_at` | timestamptz | UTC |
| `start_iana_zone` | text | zone of the departure/check-in place |
| `start_place_id` | uuid? FK → `places.id` | `onDelete: SetNull` |
| `end_at` | timestamptz? | null for a point-in-time booking |
| `end_iana_zone` | text? | |
| `end_place_id` | uuid? FK → `places.id` | `onDelete: SetNull` |
| `details` | jsonb | default `{}` — type-specific: flight number, PNR, cabin, room type, guest count, cuisine… |
| `verification_status` | enum `VerificationStatus` | `VERIFIED \| NEEDS_REVIEW` — the 0.6–0.9 confidence badge |
| `extraction_confidence` | Decimal(4,3)? | null when entered manually |
| `raw_ingestion_id` | uuid? FK → `raw_ingestions.id` | provenance, `onDelete: SetNull` |
| `created_at` / `updated_at` | timestamptz | |

Unique `(trip_id, confirmation_number)` **where `confirmation_number is not
null`** — a partial unique index, written by hand in the migration.
Index `(trip_id, start_at)`.

Check `end_at is null or end_at >= start_at`.

## `booking_travelers`

Who is actually on the ticket. Family H: *"participant absent d'un titre de
transport"*, *"réservation partielle"*.

| Column | Type | Notes |
|---|---|---|
| `id` | uuid PK | |
| `booking_id` | uuid FK → `bookings.id` | `onDelete: Cascade` |
| `traveler_id` | uuid FK → `traveler_profiles.id` | `onDelete: Cascade` |
| `seat` | text? | |
| `ticket_number` | text? | |

Unique `(booking_id, traveler_id)`.

---

# 3. Reference & geo

These four tables are **not user-owned**. They are a shared cache and reference
set, written by the geocoder, the routing provider and seeds — never by an
end-user CRUD endpoint.

## `places`

| Column | Type | Notes |
|---|---|---|
| `id` | uuid PK | |
| `name` | text | |
| `address` | text? | |
| `city` | text? | |
| `country` | char(2)? | |
| `lat` / `lng` | Decimal(9,6) | |
| `iana_zone` | text | resolved, never guessed |
| `iata_code` | text? | airports and stations |
| `category` | enum `PlaceCategory` | `AIRPORT \| STATION \| PORT \| HOTEL \| RESTAURANT \| MUSEUM \| ATTRACTION \| OTHER` |
| `provider` | enum `PlaceProvider` | `OSM \| MANUAL` |
| `provider_place_id` | text? | |
| `opening_hours` | jsonb? | OSM `opening_hours` shape — family F |
| `seasonal_closure` | jsonb? | family F |
| `requires_booking` | boolean? | family F |
| `wheelchair_accessible` | boolean? | family D |
| `has_stairs` | boolean? | family D |
| `indoor_walk_margin_m` | int | default `0`. The wandering margin a router never counts — a museum is 1–2 km on foot |
| `created_at` / `updated_at` | timestamptz | |

Unique `(provider, provider_place_id)` where not null. Index `(iata_code)`.

## `route_legs`

OpenRouteService cache. Keyed on the pair, **not on the trip** — two trips
walking the same street should hit the same row.

| Column | Type | Notes |
|---|---|---|
| `id` | uuid PK | |
| `from_place_id` | uuid FK → `places.id` | `onDelete: Cascade` |
| `to_place_id` | uuid FK → `places.id` | `onDelete: Cascade` |
| `mode` | enum `TravelMode` | `FOOT \| CAR \| TRANSIT \| BIKE` |
| `distance_m` | int | |
| `duration_s` | int | |
| `geometry` | jsonb? | encoded polyline |
| `provider` | text | default `'openrouteservice'` |
| `computed_at` | timestamptz | |
| `expires_at` | timestamptz? | |

Unique `(from_place_id, to_place_id, mode)`.

## `country_rules`

Reference data for family C. One row per (nationality, destination) pair.

| Column | Type | Notes |
|---|---|---|
| `id` | uuid PK | |
| `nationality_country` | char(2) | |
| `destination_country` | char(2) | |
| `passport_min_validity_months` | int | default `6` |
| `visa_required` | boolean | |
| `visa_notes` | text? | |
| `minor_exit_authorization_required` | boolean | default `false` |
| `idp_required` | boolean | default `false` — international driving permit |
| `ehic_accepted` | boolean | default `false` — CEAM |
| `required_vaccinations` | text[] | default `{}` |
| `source_url` | text? | |
| `valid_from` / `valid_to` | date? | |
| `updated_at` | timestamptz | |

Unique `(nationality_country, destination_country)`.

## `public_holidays`

**Addition, not in `PRODUCT.md`.** Family F contains *"jour férié"*. A holiday
is a `(country, date)` fact and cannot be folded into `country_rules`, which is
keyed on a country pair.

| Column | Type | Notes |
|---|---|---|
| `id` | uuid PK | |
| `country` | char(2) | |
| `region` | text? | for regional holidays |
| `date` | date | |
| `name` | text | |
| `source` | text? | |

Unique `(country, region, date)`. Seedable later — this table can stay empty
until family F is implemented.

---

# 4. Money

## `expenses`

**Money lives here and only here.** A priced booking generates one expense row
linked back by `booking_id`; `bookings` carries no amount. One table means one
balance algorithm.

| Column | Type | Notes |
|---|---|---|
| `id` | uuid PK | |
| `trip_id` | uuid FK → `trips.id` | `onDelete: Cascade` |
| `booking_id` | uuid? FK → `bookings.id` | **unique**, `onDelete: SetNull`. Set when this expense came from a booking |
| `payer_traveler_id` | uuid FK → `traveler_profiles.id` | `onDelete: Restrict` |
| `category` | enum `ExpenseCategory` | `TRANSPORT \| ACCOMMODATION \| FOOD \| ACTIVITY \| SHOPPING \| OTHER` |
| `label` | text | |
| `amount` | Decimal(14,2) | in `currency` |
| `currency` | char(3) | |
| `fx_rate` | Decimal(18,8)? | **frozen at `spent_at`.** Null means the rate is missing — family G raises a violation |
| `amount_base` | Decimal(14,2)? | `amount × fx_rate`, stored. **Never recomputed at today's rate** |
| `base_currency` | char(3) | copied from `trips.base_currency` at write time |
| `spent_at` | timestamptz | |
| `iana_zone` | text | |
| `split_mode` | enum `SplitMode` | `EQUAL \| SHARES \| EXACT \| PERCENT` |
| `settled` | boolean | default `false` |
| `receipt_storage_path` | text? | |
| `created_at` / `updated_at` | timestamptz | |

Index `(trip_id, spent_at)`.

## `expense_shares`

| Column | Type | Notes |
|---|---|---|
| `id` | uuid PK | |
| `expense_id` | uuid FK → `expenses.id` | `onDelete: Cascade` |
| `traveler_id` | uuid FK → `traveler_profiles.id` | `onDelete: Cascade` |
| `share_weight` | Decimal(8,4)? | meaning depends on `split_mode` |
| `amount_owed` | Decimal(14,2) | in the expense's `currency` |
| `amount_owed_base` | Decimal(14,2)? | using the same frozen `fx_rate` |
| `settled_at` | timestamptz? | |

Unique `(expense_id, traveler_id)`.

Invariant, enforced in the service layer, not the DB: the sum of
`amount_owed` over an expense's shares equals `expenses.amount`.

---

# 5. Ingestion

## `raw_ingestions`

Pipeline rule 1 of `PRODUCT.md`: **always keep the raw input**, so extraction
can be replayed when the schema moves. This table is append-mostly.

| Column | Type | Notes |
|---|---|---|
| `id` | uuid PK | |
| `owner_id` | uuid FK → `profiles.id` | `onDelete: Cascade` |
| `trip_id` | uuid? FK → `trips.id` | null until assigned, `onDelete: SetNull` |
| `source` | enum `IngestionSource` | `EMAIL \| PDF \| IMAGE \| TEXT` |
| `sender_address` | text? | |
| `received_at` | timestamptz | |
| `content_type` | text? | |
| `raw_storage_path` | text? | the original blob in the private bucket |
| `raw_text` | text? | |
| `checksum` | text | sha-256 of the raw input — deduplicates re-forwarded emails |
| `status` | enum `IngestionStatus` | `PENDING \| PROCESSING \| EXTRACTED \| NEEDS_REVIEW \| FAILED \| DISCARDED` |
| `model_id` | text? | which model produced the extraction |
| `prompt_version` | text? | so a replay is comparable |
| `extracted_json` | jsonb? | the structured output, **before** Zod validation. Holds the raw local times and IATA codes |
| `confidence` | Decimal(4,3)? | drives the 0.9 / 0.6 triage |
| `attempts` | int | default `0` |
| `error` | text? | |
| `processed_at` | timestamptz? | |
| `created_at` | timestamptz | |

Unique `(owner_id, checksum)`. Index `(status, received_at)`.

---

# 6. What is deliberately NOT a table

**`violations`.** `evaluateTrip` is pure and deterministic — persisting its
output means inventing an invalidation strategy for every write to nine tables.
Violations are computed on read, via `GET /trips/:id/violations`.

When dismissing or snoozing a violation becomes a requirement, the table to add
is `violation_dismissals (trip_id, rule_id, target_hash, dismissed_by,
dismissed_at)` — the acknowledgement is durable, the violation is not.

**`trip_days`.** Derived from `trips.start_date`, `trips.end_date` and
`trips.iana_zone`.

---

# 7. RLS

Every table gets `ENABLE ROW LEVEL SECURITY` **and** `FORCE ROW LEVEL
SECURITY`. Prisma migrations do not emit these — they are hand-written SQL in
the migration file.

Reference tables (`places`, `route_legs`, `country_rules`, `public_holidays`)
are read-only to `rls_client` and writable only by the service role.

The access predicates below are the target, to be implemented in the auth
session, not before:

| Table group | Visible when |
|---|---|
| `profiles` | `id = auth.uid()` |
| `traveler_*`, `family_links` | the traveler's `owner_id = auth.uid()`, or `account_id = auth.uid()` |
| `travel_documents` | as above, **plus** trip participants whose `can_view_documents = true` |
| `trips`, `bookings`, `expenses` and their children | `owner_id = auth.uid()`, or an accepted `trip_participants` row resolving to `auth.uid()` |
| `raw_ingestions` | `owner_id = auth.uid()` |
