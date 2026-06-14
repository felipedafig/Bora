# Vambora — Execution-Ready Implementation Plan

> Ride-hailing app for São Tomé and Príncipe (cars + motorbikes), by Vambora.
> **This document is written to be executed by an AI coding agent with minimal human intervention.** Read Sections 0–6 in full before writing any code. They are not background — they are binding constraints.

---

## 0. How to Execute This Plan (READ FIRST)

### 0.1 Locked decisions (do NOT re-litigate)

| Decision | Locked value | Consequence in code |
|----------|--------------|---------------------|
| **Framework** | **Flutter (Dart)** — one codebase, Android first, iOS at launch | Single repo `/app`; two build **flavors** (`rider`, `driver`) sharing `core`. |
| **Backend / DB** | **Supabase** (Postgres + PostGIS, Auth, Realtime, Edge Functions) | All data via `supabase_flutter`; schema only via migrations in `/backend/supabase/migrations`. |
| **Auth** | **Phone-number OTP** | `features/auth` uses Supabase phone auth + an SMS provider behind an interface. |
| **State / nav / models** | **Riverpod · go_router · freezed** | One state manager, one router, one model pattern. No alternatives. |
| **Maps** | **google_maps_flutter** for display, behind a `MapProvider` interface | All routing/ETA/geocoding goes through `features/map/map_provider.dart`. |
| **Realtime** | **Broadcast** (live GPS) · **Presence** (driver online) · **Postgres Changes** (ride status) | See §2.3. Never stream raw GPS through DB writes. |
| **Matching** | **PostGIS nearest-driver, server-side, sequential dispatch** | `nearby_drivers()` RPC + a dispatch Edge Function. Never match on-device. |
| **Payments** | **Cash-first** (no in-app payment in v1) | `features/payment` is an interface with a `CashPayment` impl only. |
| **Default locale** | **Portuguese (`pt`)** | `intl`/ARB; `pt` strings written in full; `en` scaffolded with same keys. |
| **Output of this doc** | New file `implementation_plan.md` (replaces `plan.md`) | n/a |

### 0.2 Resolved open questions (build to these defaults)

| # | Question | Resolution (build to this) |
|---|----------|----------------------------|
| 1 | Domain / deep-link host | Assume `vambora.st`. Use an `APP_URL` env var everywhere — never hardcode. |
| 2 | Supabase plan | Build for **Pro**. Code must not depend on paid-only features at dev time. |
| 3 | App structure | **Two flavors** (`rider`, `driver`) from one codebase, shared `core`. A single role-toggle build is acceptable only for the very first throwaway prototype. |
| 4 | Pricing model | **Fixed fare** computed from `fare_config` (base + per-km + per-min, min fare), in Dobra. Rider-offer/bargaining is a Phase 13+ experiment. |
| 5 | SMS provider | **Twilio** (or Plivo/MessageBird) with confirmed +239 routing, behind `SmsProvider` interface. Evaluate **WhatsApp OTP** as a fallback in Phase 2. |
| 6 | Maps routing provider | **Google** for display + routing in v1, behind `MapProvider` so Mapbox can replace routing later. |
| 7 | iOS | Built from the same codebase; shipped at launch (Phase 15). Don't add platform-specific hacks that block iOS. |

### 0.3 Execution guardrails (apply to EVERY task)

1. **Pin versions.** Use the exact versions in §2.1. After `flutter create`, set `pubspec.yaml` to the pinned versions and run a clean `flutter pub get`. Commit the lockfile.
2. **Never invent schema.** All tables, columns, types, RLS, and functions come from §6. If a task needs something not defined there, STOP, add it to §6 as a new migration, then use it. Never guess column names.
3. **`[HUMAN]` tasks are not yours.** Tasks tagged `[HUMAN]` need credentials, a dashboard, a paid account, or a physical device. For these: (a) do the code/config part you can, (b) write exact manual steps into `/docs/SETUP.md`, (c) insert a clearly-marked stub, (d) continue. Never fabricate API keys or pretend an external resource exists.
4. **Verify after every phase.** A phase is not "done" until its **Phase Gate** passes (`flutter analyze` + `flutter test` + a successful build + the listed manual checks). Never start the next phase on a red build.
5. **Definition of Done per task.** Every task lists an `AC:` (acceptance criteria). A task is complete only when its AC is objectively true.
6. **No secrets in code or git.** Secrets via `--dart-define-from-file=env.json` (gitignored) for the app and Supabase secrets for Edge Functions. `env.example.json` holds keys with empty values only. The **service-role key and SMS keys never ship in the app bundle** — they live only in Edge Functions.
7. **Dart strict + lints.** `flutter_lints` (or stricter) enabled; no analyzer warnings at a Phase Gate. Generated Supabase/Dart types are the source of truth for shapes.
8. **Server-only secrets stay server-only.** Anything using `SUPABASE_SERVICE_ROLE_KEY` or the SMS provider key runs in an Edge Function, never in the client.
9. **Privacy.** Never log rider/driver PII (names, phone) or precise coordinates to console, Sentry, or analytics. Log IDs and event types only.
10. **Idempotent migrations.** Every SQL migration is numbered sequentially and uses `create … if not exists` / `create or replace` where safe. Re-running must not error.
11. **One feature flag for unfinished work.** UI that references a not-yet-built feature is hidden behind a flag in `core/flags.dart`, never shipped as a dead button.
12. **Commit per phase.** At each Phase Gate, one git commit titled `Phase N: <name>`.

### 0.4 Session preamble (paste at the start of each work session)

> "Read `VAMBORA_BRIEFING.md` and `implementation_plan.md` (Sections 0–6 especially). Confirm the last completed task via the git log and the checkboxes in Section 7. Continue from the first unchecked task in Phase **N**. Obey all guardrails in §0.3. Run the Phase Gate before advancing."

---

## 1. Market Research & Competitive Analysis

### 1.1 Landscape

| # | Player | Presence in STP | Notes |
|---|--------|-----------------|-------|
| 1 | **Moto-taxis (informal)** | Dominant | The de-facto on-demand transport; flagged in the street. No app, no upfront price, no tracking. |
| 2 | **Street taxis** | Common | Flagged or phoned via hotels; negotiated fares. |
| 3 | **Uber** | Listed, not operational | Appears in directories but no real driver supply on the islands. |
| 4 | **Hannk / OpaTaxi** | Thin aggregators | Global booking apps with no meaningful local network. |

### 1.2 Market insights

- ~230k population; ~170k mobile connections (~90% penetration); 4G LTE in urban São Tomé (CST, Unitel STP).
- **Cash-dominant**; no dominant mobile-money provider yet; cards are Visa-only and rare.
- **Moto-taxis are the primary mode** of urban transport — moto must be a first-class vehicle type.
- **Sparse address/POI data** → pin-based pickup, not typed-address geocoding.
- **No entrenched ride-hailing competitor** → first-mover opportunity for a localized app.

### 1.3 Strategy

> Win **São Tomé city** first by seeding driver supply through the local partner, then expand across the island and to Príncipe. Compete on **trust + convenience + fair upfront pricing**, not price wars. Stay cheap to run while liquidity is proven.

---

## 2. Architecture

### 2.1 Tech stack — PINNED versions

> Scaffold with `flutter create`, then set these exact versions in `pubspec.yaml` and run `flutter pub get`. Lockfile committed. Versions are known-good as of mid-2026 — if one is yanked/unavailable, pick the nearest compatible patch, note it in `/docs/SETUP.md`, and proceed.

| Layer | Package | Version | Notes |
|-------|---------|---------|-------|
| SDK | Flutter (stable) / Dart | `3.29.x` / `3.7.x` | stable channel |
| State | `flutter_riverpod` | `2.6.1` | + `riverpod_annotation` `2.6.1` |
| | `riverpod_generator` (dev) | `2.6.3` | codegen |
| Routing | `go_router` | `14.6.2` | declarative nav, deep links |
| Models | `freezed_annotation` / `json_annotation` | `2.4.4` / `4.9.0` | + `freezed` `2.5.7`, `json_serializable` `6.9.0` (dev) |
| Backend | `supabase_flutter` | `2.8.0` | auth, db, realtime, storage |
| Maps | `google_maps_flutter` | `2.10.0` | map display |
| Location | `geolocator` | `13.0.2` | device GPS |
| | `permission_handler` | `11.3.1` | runtime permissions |
| Push | `firebase_core` / `firebase_messaging` | `3.8.0` / `15.1.5` | FCM |
| Errors | `sentry_flutter` | `8.12.0` | PII-scrubbed |
| i18n | `intl` | `0.19.0` | ARB localization |
| Env | `envied` | `1.1.1` | typed env from `env.json`, obfuscated |
| Utils | `share_plus` / `url_launcher` | `10.1.2` / `6.3.1` | trip-share + emergency dial |
| Lints (dev) | `flutter_lints` | `5.0.0` | analyzer |
| Codegen (dev) | `build_runner` | `2.4.13` | freezed/riverpod/envied |

Backend (Edge Functions) runs Supabase's Deno runtime; pin via `import_map.json`.

### 2.2 Database schema overview

PostgreSQL + **PostGIS**. Core tables: `users`, `driver_profiles` (with `geography(Point)` last location), `rides` (the marketplace spine), `ride_offers` (sequential-dispatch state), `ride_events` (audit), `ratings`, `fare_config`, `saved_places`, `devices`, and a low-write `driver_locations` table for high-frequency pings (RLS-free + grants revoked, non-PII). Full DDL is §6 and is the **source of truth**. Conventions: PKs `uuid default gen_random_uuid()`; every table has `created_at`/`updated_at` (with trigger); RLS enabled on every table except `driver_locations` (§2.3 / §6).

### 2.3 Realtime architecture (the part that makes tracking cheap)

| Need | Mode | Why |
|------|------|-----|
| Live driver GPS to the rider | **Broadcast** | Sub-50ms, server-mediated, NOT billed as DB writes. Anything >10 events/sec lives here. |
| Driver online / available | **Presence** | Ephemeral current-state; auto-cleans on disconnect. |
| Ride status transitions | **Postgres Changes** | Has history, drives both apps' UI; ~50–200ms latency is fine for status. |

Rules: driver app **broadcasts** GPS every 3–5s on a per-ride / per-area channel and **upserts** `driver_locations` at a lower cadence (10–15s) for matching. Matching runs **server-side** (`nearby_drivers()` RPC, §6) and dispatch is sequential (one offer at a time, short timeout). `driver_locations` has **no RLS and no filters** to keep logical-replication load sane; it carries only coordinates + driver_id, never PII — but because RLS-disabled ≠ inaccessible, its table grants are **revoked from `anon`/`authenticated`** (§6.6) so it is reachable only by the service role in Edge Functions.

**Channel authorization:** GPS Broadcast channels MUST be **private** (Realtime RLS-authorized), topic `ride:{ride_id}`, so only the assigned rider and driver can subscribe — a random authenticated user must not be able to tail another trip's live GPS. Matching reads filter out **stale** locations (`updated_at` older than ~30s) so a driver whose app crashed is never dispatched to.

### 2.4 Security & privacy architecture

- **RLS on every table** except `driver_locations`. A rider reads only their own `rides`; a driver reads only rides offered to / taken by them; nobody reads another user's PII.
- **Phone OTP** auth; long-lived sessions so OTP is only sent on new-device login (cost + UX).
- **Server-validated state machine**: ride transitions are enforced by a Postgres function, not trusted from the client (prevents spoofed "completed").
- **Secrets**: service-role + SMS keys only in Edge Functions. App ships anon key + Maps keys (restricted by app signing / bundle id).
- **PII minimization**: store only what a live trip needs; never log names/phones/coords.
- **Safety**: trip-share link, emergency button, driver `doc_status` gate before going online.

### 2.5 Compliance / regulatory matrix (partner-owned, tracked here)

| Item | Owner | Status |
|------|-------|--------|
| Company registration (STP) | Partner + counsel | Phase 0 track |
| Transport / platform licensing | Partner + counsel | Phase 0 track |
| Driver contracts (independent contractor) | Partner + counsel | Before Phase 15 |
| Insurance expectations | Partner | Before Phase 15 |
| Data-protection / privacy notice | Felipe + partner | Phase 13 (in-app consent) |
| Pricing transparency / consumer protection | Partner | Phase 5 (upfront fare) |

---

## 3. Screen Architecture

> Two flavors share `core` + `shared`. Rider screens in `features/ride`; driver screens in `features/driver`; auth/map/profile shared.

### 3.1 Shared / auth
- `Splash` (branding, session check) · `PhoneEntry` · `OtpVerify` · `ProfileSetup` (name, role) · `PermissionsPrimer` (location, notifications).

### 3.2 Rider app
- `Home` (map + "where to?") · `SetPickup` / `SetDestination` (pin) · `ChooseVehicle` (car/moto + fare estimate) · `Searching` (dispatch in progress) · `DriverEnRoute` (live tracking, driver card, share/SOS) · `InProgress` (trip live) · `TripComplete` (fare, rate) · `RideHistory` · `SavedPlaces` · `Profile/Settings`.

### 3.3 Driver app
- `DriverHome` (online/offline toggle, today's earnings, map) · `IncomingRequest` (offer card + accept/decline timer) · `NavigateToРider` → `Arrived` → `TripInProgress` → `TripComplete` (rate) · `Earnings` · `RideHistory` · `DocsStatus` (upload + review state) · `Profile/Settings`.

### 3.4 Internal admin (minimal, Phase 12)
- A simple web view (Supabase Studio + a few SQL views or a tiny internal page): driver approval queue, live rides, fare config, basic metrics.

---

## 4. Vambora Branding System (EXACT values)

Full reference: `Vambora-Brand-Guide.html`. Encode once in `core/theme/`.

### 4.1 Colours (`core/theme/colors.dart`)

```dart
class VColors {
  static const gold      = Color(0xFFF4B63C); // signature
  static const goldDeep  = Color(0xFFC8911F); // small gold text on white, pressed
  static const ink       = Color(0xFF2A2E38); // text, dark surfaces, icon ground
  static const white     = Color(0xFFFFFFFF);
  static const paper     = Color(0xFFFAFAF7); // app background
  static const hairline  = Color(0xFFE7E7E2);
  static const muted     = Color(0xFF6B6B66);
  // semantic (system states only, never decoration)
  static const success   = Color(0xFF2E9E5B);
  static const danger    = Color(0xFFC0392B);
}
```

### 4.2 Typography
- **Manrope** — display, headings, logo, big numbers (weights 500/700/800).
- **Inter** — body, UI, labels, forms (400/500/600).
- Bundle both as app fonts (don't depend on network). Portuguese diacritics required.

### 4.3 Logo & icon
- Wordmark: "Vam" (`gold`) + "bora" (`ink`) + trailing **gold double-chevron**; on dark, "bora" → white. Assets in `/Branding` (`vambora-logo-light.svg`, `-dark.svg`, `-mono.svg`).
- App icon: **"V" badge** — `ink` V on a `gold` tile (`vambora-app-icon.svg`). Generate Android/iOS icon sets from it.
- The chevron is the recurring motion motif — reuse it for "go" / forward actions, never recoloured.

### 4.4 UI patterns
- Bold-minimal: gold as the hero accent on charcoal or as fills; charcoal text on white; deep gold for small gold text on white. Rounded corners (12–16px). No gradients/shadows beyond subtle elevation. Generous white space. Big, tappable targets (works one-handed, on the move).

---

## 5. Fare Model

Fares are computed **server-side** from `fare_config` (so prices change without an app release) and shown to the rider **before** they request.

```
fare = max(minimum_fare,
           base_fare
         + per_km     * distance_km
         + per_minute * duration_min)
```

- One `fare_config` row per `vehicle_type` (`car`, `moto`), currency `STN` (Dobra).
- The estimate uses the routed distance/duration from `MapProvider`; the final fare on completion uses actual distance/duration, **clamped to `[0.8×, 1.5×]` of the shown estimate** (factors live in `fare_config` so they can change without a release) to avoid bill-shock from GPS drift or detours. A clamp hit is logged for review.
- v1 is fixed-fare. Rider-offer/bargaining is a later experiment behind a flag.

---

## 6. Database Schema — FULL DDL (source of truth)

> Numbered migrations under `/backend/supabase/migrations/`. PKs `uuid default gen_random_uuid()`; every table has `created_at`/`updated_at` + trigger; RLS on every table except `driver_locations`. Enums created before tables.

### 6.0 Extensions & helpers (migration 0001)

```sql
create extension if not exists "pgcrypto";   -- gen_random_uuid()
create extension if not exists "postgis";    -- geography/geometry

create or replace function set_updated_at()
returns trigger language plpgsql as $$
begin new.updated_at = now(); return new; end; $$;

-- Is the current user the driver/rider on this ride?
create or replace function is_ride_party(r_rider uuid, r_driver uuid)
returns boolean language sql stable as $$
  select auth.uid() = r_rider or auth.uid() = r_driver;
$$;
```

### 6.1 Enums (migration 0002)

```sql
create type user_role     as enum ('rider','driver','both');
create type vehicle_type   as enum ('car','moto');
create type doc_status      as enum ('pending','approved','rejected');
create type ride_status     as enum
  ('requested','accepted','driver_arriving','arrived','in_progress','completed','cancelled');
create type cancel_actor    as enum ('rider','driver','system');
create type payment_method   as enum ('cash');   -- extend later
```

### 6.2 Users & profiles (migration 0003)

```sql
create table users (
  id           uuid primary key references auth.users(id) on delete cascade,
  phone        text not null unique,
  name         text,
  role         user_role not null default 'rider',
  rating_avg   numeric(2,1) not null default 5.0,
  rating_count int not null default 0,
  created_at   timestamptz not null default now(),
  updated_at   timestamptz not null default now()
);
```

### 6.3 Driver profiles (migration 0004)

```sql
create table driver_profiles (
  user_id        uuid primary key references users(id) on delete cascade,
  vehicle_type   vehicle_type not null,
  make           text,
  model          text,
  plate          text,
  colour         text,
  doc_status     doc_status not null default 'pending',
  is_online      boolean not null default false,
  last_location  geography(Point,4326),
  last_seen_at   timestamptz,
  created_at     timestamptz not null default now(),
  updated_at     timestamptz not null default now()
);
create index driver_profiles_geo_idx on driver_profiles using gist (last_location);
create index driver_profiles_avail_idx on driver_profiles (vehicle_type)
  where is_online and doc_status = 'approved';
```

### 6.4 Rides (migration 0005)

```sql
create table rides (
  id             uuid primary key default gen_random_uuid(),
  rider_id       uuid not null references users(id) on delete restrict,
  driver_id      uuid references users(id) on delete set null,
  status         ride_status not null default 'requested',
  vehicle_type   vehicle_type not null,
  pickup         geography(Point,4326) not null,
  pickup_label   text,
  dropoff        geography(Point,4326) not null,
  dropoff_label  text,
  requested_at   timestamptz not null default now(),
  accepted_at    timestamptz,
  started_at     timestamptz,
  completed_at   timestamptz,
  distance_m     int,
  duration_s     int,
  fare_estimate  numeric(10,2),
  fare_final     numeric(10,2),
  currency       text not null default 'STN',
  payment_method payment_method not null default 'cash',
  cancel_actor   cancel_actor,
  cancel_reason  text,
  created_at     timestamptz not null default now(),
  updated_at     timestamptz not null default now()
);
create index rides_rider_idx  on rides (rider_id, requested_at desc);
create index rides_driver_idx on rides (driver_id, requested_at desc);
create index rides_status_idx on rides (status);
-- A rider (and a driver) may have at most ONE active ride at a time.
create unique index rides_one_active_per_rider on rides (rider_id)
  where status in ('requested','accepted','driver_arriving','arrived','in_progress');
create unique index rides_one_active_per_driver on rides (driver_id)
  where driver_id is not null
    and status in ('accepted','driver_arriving','arrived','in_progress');
```

### 6.5 Ride events, ratings (migration 0006)

```sql
create table ride_events (
  id          uuid primary key default gen_random_uuid(),
  ride_id     uuid not null references rides(id) on delete cascade,
  from_status ride_status,
  to_status   ride_status not null,
  actor       uuid references users(id),
  reason      text,
  at          timestamptz not null default now()
);
create index ride_events_ride_idx on ride_events (ride_id, at);

create table ratings (
  id        uuid primary key default gen_random_uuid(),
  ride_id   uuid not null references rides(id) on delete cascade,
  from_user uuid not null references users(id) on delete cascade,
  to_user   uuid not null references users(id) on delete cascade,
  stars     int  not null check (stars between 1 and 5),
  comment   text,
  created_at timestamptz not null default now(),
  unique (ride_id, from_user)
);
```

### 6.6 Config, places, devices, locations (migration 0007)

```sql
create table fare_config (
  vehicle_type vehicle_type primary key,
  base_fare    numeric(10,2) not null,
  per_km       numeric(10,2) not null,
  per_minute   numeric(10,2) not null,
  minimum_fare numeric(10,2) not null,
  clamp_low    numeric(4,2)  not null default 0.80,  -- final fare floor as ×estimate
  clamp_high   numeric(4,2)  not null default 1.50,  -- final fare ceiling as ×estimate
  currency     text not null default 'STN',
  active       boolean not null default true,
  updated_at   timestamptz not null default now()
);

create table saved_places (
  id         uuid primary key default gen_random_uuid(),
  user_id    uuid not null references users(id) on delete cascade,
  label      text not null,
  location   geography(Point,4326) not null,
  created_at timestamptz not null default now()
);

create table devices (
  user_id    uuid not null references users(id) on delete cascade,
  fcm_token  text not null,
  platform   text not null,
  updated_at timestamptz not null default now(),
  primary key (user_id, fcm_token)
);

-- High-frequency, non-PII, RLS-FREE (perf). Only coords + driver id.
create table driver_locations (
  driver_id  uuid primary key references users(id) on delete cascade,
  location   geography(Point,4326) not null,
  heading    real,
  updated_at timestamptz not null default now()
);
create index driver_locations_geo_idx   on driver_locations using gist (location);
create index driver_locations_fresh_idx on driver_locations (updated_at);
-- CRITICAL: RLS off ≠ private. Lock the table to the service role (Edge Functions) only.
revoke all on driver_locations from anon, authenticated;

-- One active dispatch offer flows through here (Phase 5). Defined now so dispatch
-- never has to invent schema (§0.3 #2).
create table ride_offers (
  id         uuid primary key default gen_random_uuid(),
  ride_id    uuid not null references rides(id) on delete cascade,
  driver_id  uuid not null references users(id) on delete cascade,
  status     text not null default 'pending'
             check (status in ('pending','accepted','declined','expired','voided')),
  expires_at timestamptz not null,
  created_at timestamptz not null default now()
);
-- At most one *pending* offer per ride at any instant (enforces sequential dispatch).
create unique index ride_offers_one_pending on ride_offers (ride_id) where status = 'pending';
create index ride_offers_driver_idx on ride_offers (driver_id, status);
```

### 6.7 Matching + fare functions (migration 0008)

```sql
-- Nearest approved, online, FRESH, and currently-FREE drivers of a vehicle type
-- within radius (metres). Stale (crashed-app) and mid-ride drivers are excluded.
create or replace function nearby_drivers(
  p_pickup geography, p_vehicle vehicle_type, p_radius int default 4000,
  p_limit int default 8, p_max_staleness_s int default 30)
returns table (driver_id uuid, distance_m double precision)
language sql stable as $$
  select dp.user_id,
         st_distance(dl.location, p_pickup) as distance_m
  from driver_profiles dp
  join driver_locations dl on dl.driver_id = dp.user_id
  where dp.is_online and dp.doc_status = 'approved'
    and dp.vehicle_type = p_vehicle
    and dl.updated_at > now() - make_interval(secs => p_max_staleness_s)
    and st_dwithin(dl.location, p_pickup, p_radius)
    and not exists (
      select 1 from rides r
      where r.driver_id = dp.user_id
        and r.status in ('accepted','driver_arriving','arrived','in_progress'))
  order by distance_m asc
  limit p_limit;
$$;

-- Fare from config (server-side source of truth).
create or replace function quote_fare(p_vehicle vehicle_type, p_distance_m int, p_duration_s int)
returns numeric language sql stable as $$
  select greatest(fc.minimum_fare,
           fc.base_fare
         + fc.per_km     * (p_distance_m::numeric / 1000)
         + fc.per_minute * (p_duration_s::numeric / 60))
  from fare_config fc where fc.vehicle_type = p_vehicle and fc.active;
$$;
```

> A `transition_ride(ride_id, to_status, ...)` function (validates legal transitions + writes `ride_events`) and a `dispatch` Edge Function are built in Phases 5–8 and appended here as migrations 0010+.

### 6.8 RLS policies (migration 0009 — pattern, apply to ALL tables except `driver_locations`)

```sql
alter table users           enable row level security;
alter table driver_profiles enable row level security;
alter table rides           enable row level security;
alter table ride_events     enable row level security;
alter table ratings         enable row level security;
alter table saved_places    enable row level security;
alter table devices         enable row level security;
alter table ride_offers     enable row level security;
-- driver_locations: RLS intentionally DISABLED + grants revoked (non-PII, high-write). Writes via Edge Function only.

-- users: own row, plus your counterpart on a shared ride (needed for name/rating cards).
create policy "own user row"      on users for select using (auth.uid() = id);
create policy "own user update"   on users for update using (auth.uid() = id);
create policy "read ride counterpart" on users for select using (
  exists (select 1 from rides r
          where (r.rider_id = users.id and r.driver_id = auth.uid())
             or (r.driver_id = users.id and r.rider_id = auth.uid())));

-- driver_profiles: owner manages own row; the rider on an assigned ride reads it
-- (vehicle/plate/rating driver-card, Phase 7.03). Without this the driver card is empty.
create policy "own driver profile" on driver_profiles for all
  using (auth.uid() = user_id) with check (auth.uid() = user_id);
create policy "rider reads assigned driver" on driver_profiles for select using (
  exists (select 1 from rides r
          where r.driver_id = driver_profiles.user_id and r.rider_id = auth.uid()));

create policy "rides I'm part of" on rides for select using (is_ride_party(rider_id, driver_id));
create policy "rider creates"     on rides for insert with check (auth.uid() = rider_id);
-- Forward status changes go through transition_ride() SECURITY DEFINER (Phase 5), not direct updates.
-- The ONE sanctioned direct update: a rider self-cancelling before any driver is assigned
-- (Phase 4.06 ships before transition_ride exists). Narrowly scoped so it can't touch live rides.
create policy "rider cancels own pending ride" on rides for update
  using  (auth.uid() = rider_id and driver_id is null and status = 'requested')
  with check (auth.uid() = rider_id and status = 'cancelled');

create policy "own saved places"  on saved_places for all using (auth.uid() = user_id) with check (auth.uid() = user_id);
create policy "own devices"       on devices      for all using (auth.uid() = user_id) with check (auth.uid() = user_id);
create policy "ratings I wrote/received" on ratings for select using (auth.uid() = from_user or auth.uid() = to_user);
create policy "rate my completed ride"   on ratings for insert with check (auth.uid() = from_user);
-- A driver sees only offers addressed to them (the dispatch loop reads/writes via Edge Function).
create policy "driver reads own offers"  on ride_offers for select using (auth.uid() = driver_id);
```

### 6.9 Storage buckets
- `driver-docs` (private) — licence/vehicle photos; read by owner + admin only.
- `avatars` (public-read) — optional profile photos.

---

## 7. Phased TODO List

> Execute sequentially within each phase. Each task has `AC:`. `[HUMAN]` = needs credentials/dashboard/device (guardrail §0.3 #3). Each phase ends with a **Phase Gate** that must pass before advancing.

---

### PHASE 0 — Foundations & infrastructure

```
[ ] 0.01 flutter create app at "/app" (org st.vambora); set up flavors rider+driver (Android product flavors + iOS schemes/configs).
         AC: `flutter run --flavor rider` and `--flavor driver` both launch a default screen.
[ ] 0.02 Set pubspec.yaml to PINNED versions (§2.1); flutter pub get; commit lockfile.
         AC: `flutter pub deps` shows pinned versions; analyze clean.
[ ] 0.03 Folder structure: lib/core/{config,theme,router,di,env,flags}, lib/features/{auth,ride,driver,map,profile}, lib/shared/{widgets,models,utils}, test/.
         AC: dirs exist with a placeholder so git tracks them.
[ ] 0.04 core/theme: VColors (§4.1), text theme (Manrope/Inter bundled as assets), ThemeData.
         AC: a demo screen renders gold/charcoal + both fonts.
[ ] 0.05 Bundle brand fonts + generate Android/iOS app icons from vambora-app-icon.svg per flavor.
         AC: installed app shows the V-badge icon; splash uses brand.
[ ] 0.06 envied typed env from env.json (gitignored) + env.example.json with the ENV contract (below).
         AC: app reads env via core/env; missing key fails fast at startup.
[ ] 0.07 [HUMAN] Create Supabase project (EU region). Put URL + anon key in env.json.
         Agent part: write steps + key list into /docs/SETUP.md; create env.example.json.
         AC: SETUP.md lists steps; env.example.json has every key empty.
[ ] 0.08 Write migrations 0001–0008 (full DDL §6.0–6.7) + 0009 RLS.
         AC: `supabase db reset` applies all with zero errors, re-runnable; every table except driver_locations has rowsecurity=true.
[ ] 0.09 Seed fare_config (car + moto) with placeholder Dobra rates; seed a test driver.
         AC: seed script runs; quote_fare('moto',3000,600) returns a number.
[ ] 0.10 supabase_flutter init; core/di providers for the client; auth state listener.
         AC: app connects; session restores on relaunch.
[ ] 0.11 go_router with auth-gated routes (unauth → phone entry; rider/driver home stubs).
         AC: launching unauthenticated lands on PhoneEntry.
[ ] 0.12 [HUMAN] Choose + configure SMS provider for +239 (Twilio/Plivo/MessageBird) in Supabase Auth; send ONE real test OTP.
         Agent part: SmsProvider interface + SETUP.md steps. AC: a real +239 phone receives an OTP and logs in. (THE key Phase-0 risk — prove it here.)
[ ] 0.13 Sentry init (both flavors), PII scrubbing config (§0.3 #9).
         AC: a thrown test error reaches Sentry with no PII.
[ ] 0.14 .gitignore (env.json, *.keystore), README, /docs/SETUP.md; git init + first commit.
         AC: `git status` shows no secrets staged.
```
**ENV contract** (`env.example.json`):
```
{
  "SUPABASE_URL": "",
  "SUPABASE_ANON_KEY": "",
  "APP_URL": "https://vambora.st",
  "GOOGLE_MAPS_API_KEY_ANDROID": "",
  "GOOGLE_MAPS_API_KEY_IOS": "",
  "SENTRY_DSN": ""
}
```
(Server-only, set as Supabase secrets, NEVER in the app: `SUPABASE_SERVICE_ROLE_KEY`, `SMS_PROVIDER_KEY`, `FCM_SERVER_KEY`.)

**Phase 0 Gate:** both flavors build & launch · migrations apply cleanly & re-runnable · every table except `driver_locations` has `rowsecurity=true` and `driver_locations` grants are revoked from `anon`/`authenticated` · **a real +239 OTP login works** · Sentry receives a scrubbed error · commit `Phase 0: foundations`.

---

### PHASE 1 — Design system & core UI

```
[ ] 1.01 VButton (primary/secondary/ghost/danger; sm/md/lg; loading/disabled).
[ ] 1.02 VTextField (phone, text; label, error, helper).
[ ] 1.03 VOtpField (6-box code input, auto-advance/paste).
[ ] 1.04 VCard, VBottomSheet, VBadge, VAvatar (initials fallback).
[ ] 1.05 VVehicleChip (car/moto with icon + price).
[ ] 1.06 VDriverCard (name, rating, vehicle, plate, ETA).
[ ] 1.07 VBanner/VToast (success/error/info), VEmptyState, VSpinner.
[ ] 1.08 VMapScaffold (full-bleed map + draggable bottom sheet pattern).
[ ] 1.09 VLogoLockup + VChevron widgets (from /Branding; reuse the motion motif).
[ ] 1.10 Showcase screen at /_dev/components behind core/flags.dart.
```
**Phase 1 Gate:** showcase renders every component with no analyzer/console errors · components use only VColors/theme (no magic numbers) · build green · commit.

---

### PHASE 2 — Auth (phone OTP) & profile

```
[ ] 2.01 PhoneEntry — +239 default, E.164 formatting, validation.   AC: valid number triggers OTP send.
[ ] 2.02 OtpVerify — VOtpField, resend timer, error states.          AC: correct code → authenticated session.
[ ] 2.03 New-device-only OTP / long session.                         AC: relaunch does not re-prompt OTP.
[ ] 2.04 ProfileSetup — name, role (rider/driver/both) → users row.  AC: users row created with role.
[ ] 2.05 SmsProvider interface + chosen impl; WhatsApp-OTP spike note in /docs.  AC: provider swappable via DI.
[ ] 2.06 PermissionsPrimer — location + notifications rationale → request.  AC: permissions granted flow works on a device.
[ ] 2.07 Rate-limit OTP requests (server + client guard).            AC: >N/min returns a friendly error.
[ ] 2.08 Sign-out + session-expiry handling.                         AC: expired/again-signed-out → PhoneEntry.
```
**Phase 2 Gate:** full phone-entry→OTP→profile→home works on a real device · sign-out/expiry handled · users row + role persisted · build green · commit.

---

### PHASE 3 — Map & location

```
[ ] 3.01 MapProvider interface (camera, route, ETA, reverse-geocode) + GoogleMapProvider impl.  AC: all map calls route through the interface.
[ ] 3.02 [HUMAN] Add Google Maps API keys (Android+iOS), restrict by bundle id.  AC: SETUP.md documents; map tiles render on device.
[ ] 3.03 Live device location via geolocator (foreground); center map; "my location" button.  AC: map centers on the device in São Tomé.
[ ] 3.04 Pin-based location picker (center pin + reverse-geocoded label fallback to coords).  AC: dragging the map sets a pickup/drop point + label.
[ ] 3.05 Map styling to brand (subtle), low-data considerations.     AC: map matches brand, readable.
```
**Phase 3 Gate:** rider can see themselves on the map and drop a pickup + destination pin · all map/geocode calls go through MapProvider · build green · commit.

---

### PHASE 4 — Rider request flow

```
[ ] 4.01 Home "where to?" → SetPickup (defaults to current location) → SetDestination (pin).  AC: both points captured.
[ ] 4.02 Route + distance/duration via MapProvider; draw the polyline.   AC: route shown between points.
[ ] 4.03 ChooseVehicle — car/moto chips with fare estimate from quote_fare RPC.  AC: each option shows a Dobra price.
[ ] 4.04 Create ride (status=requested) on confirm; write ride_events.   AC: rides row created; rider sees "Searching".
[ ] 4.05 Searching screen subscribes to its ride row (Postgres Changes).  AC: status updates reflect live.
[ ] 4.06 Cancel-before-match.                                        AC: status→cancelled(actor=rider); UI returns home.
```
**Phase 4 Gate:** a rider can request a car or moto and see an upfront fare + "Searching" state backed by a real ride row · cancel works · build green · commit.

---

### PHASE 5 — Dispatch & matching (backend)

```
[ ] 5.01 Edge Function `dispatch`: on new requested ride, call nearby_drivers(); offer to the closest with a 15s timeout.  AC: offer recorded; cascades on decline/timeout.
[ ] 5.02 Use the `ride_offers` table (§6.6) for dispatch state; the partial unique index already guarantees one pending offer per ride.  AC: a second pending offer for the same ride is rejected by the DB.
[ ] 5.03 `transition_ride()` SECURITY DEFINER fn enforcing legal transitions + writing ride_events.  AC: illegal transition raises; legal one logs an event.
[ ] 5.04 Driver accept (in transition_ride/Edge Function) claims the ride with a single
         conditional update — `update rides set driver_id=:d, status='accepted'
         where id=:r and status='requested' and driver_id is null returning id` — and
         treats "0 rows" as "already taken". Mark the winning ride_offer 'accepted', void the rest.
         AC: no double-accept possible (tested with concurrent accepts; loser gets a clean "ride taken").
[ ] 5.05 No-driver-found path (radius exhausted/timeout).            AC: rider told "no drivers nearby"; ride→cancelled(system).
```
**Phase 5 Gate:** a requested ride is offered to the nearest eligible driver, accept assigns the ride atomically, decline/timeout cascades, and no-match ends cleanly · concurrency tested · build green · commit.

---

### PHASE 6 — Driver flow

```
[ ] 6.01 DriverHome: online/offline toggle → Presence + driver_profiles.is_online; today's earnings header.  AC: toggling updates availability.
[ ] 6.02 Publish location: broadcast GPS every 3–5s while online; upsert driver_locations every 10–15s (Edge Function or RPC).  AC: driver appears in nearby_drivers().
[ ] 6.03 IncomingRequest card: pickup/drop, distance, fare, accept/decline + countdown.  AC: accept assigns ride; decline cascades.
[ ] 6.04 NavigateToRider: route to pickup; "Arrived" action.        AC: status→driver_arriving→arrived with events.
[ ] 6.05 Start trip → in_progress; live route to destination.       AC: status transitions; rider sees it.
[ ] 6.06 Background-location handling + clear UX while online.       AC: location continues briefly in background per platform rules.
```
**Phase 6 Gate:** a driver can go online, appear in matching, receive + accept an offer, and drive the ride state forward to in_progress · build green · commit.

---

### PHASE 7 — Live tracking

```
[ ] 7.01 Rider subscribes to the assigned driver's Broadcast channel; animate the vehicle marker.  AC: driver marker moves smoothly (<1s lag).
[ ] 7.02 Live ETA + status copy ("A tua boleia chegou", etc.).      AC: ETA + status update during pickup and trip.
[ ] 7.03 Driver card on rider screen (name, rating, vehicle, plate, call/message stub).  AC: shown from accept→complete.
[ ] 7.04 Reconnect/resume tracking after network blips.              AC: tracking recovers without restarting the app.
```
**Phase 7 Gate:** the rider watches the driver approach and the trip progress live, resilient to brief network loss · build green · commit.

---

### PHASE 8 — Ride completion, cash, ratings

```
[ ] 8.01 Driver "Complete" → compute final distance/duration; fare_final via quote_fare (clamped to estimate band); status=completed.  AC: rides row finalized; events written.
[ ] 8.02 Cash settlement UI both sides ("Cobra Db X em dinheiro" / "Paga Db X").  AC: amount shown to both.
[ ] 8.03 TripComplete + two-way rating (1–5 + optional comment) → ratings; update rating_avg.  AC: rating persisted; averages recompute.
[ ] 8.04 Mid-trip cancellation rules + reasons (rider/driver).       AC: status→cancelled with actor+reason; no rating prompt.
```
**Phase 8 Gate:** a real end-to-end cash trip completes with a final fare and both sides can rate · cancellations handled · build green · commit.

---

### PHASE 9 — History & earnings

```
[ ] 9.01 Rider RideHistory (list + detail, RLS-scoped).             AC: rider sees only their rides.
[ ] 9.02 Driver RideHistory + Earnings (day/week totals, ride count).  AC: totals match completed rides.
[ ] 9.03 SavedPlaces (Home/Work) create/use in request flow.        AC: saved place selectable as pickup/drop.
```
**Phase 9 Gate:** both sides see correct, RLS-scoped history; driver earnings reconcile · build green · commit.

---

### PHASE 10 — Push notifications

```
[ ] 10.01 [HUMAN] Firebase project + FCM config per flavor (google-services / plist).  AC: SETUP.md documents; token obtained on device.
[ ] 10.02 Register device token → devices table.                    AC: row upserted on login.
[ ] 10.03 Edge Function sends FCM on key events (offer to driver, accepted/arriving to rider).  AC: device receives the right notification.
[ ] 10.04 Tap-through deep links to the right screen.                AC: tapping opens the active ride.
```
**Phase 10 Gate:** drivers get ride offers and riders get status pushes, with correct deep links · build green · commit.

---

### PHASE 11 — Safety

```
[ ] 11.01 Share-trip link (share_plus) — a tokenized live trip view.  AC: shared link shows live status to a contact.
[ ] 11.02 Emergency button (url_launcher to local emergency number) + visible during trips.  AC: button dials; documented number.
[ ] 11.03 Driver docs upload (driver-docs bucket) + doc_status gate before going online.  AC: unapproved driver cannot go online.
```
**Phase 11 Gate:** trip-share + emergency button work; only approved drivers can go online · build green · commit.

---

### PHASE 12 — Minimal admin

```
[ ] 12.01 SQL views/dashboards: driver approval queue, live rides, daily KPIs (§3 metrics).  AC: queryable in Supabase Studio.
[ ] 12.02 Approve/reject drivers (set doc_status).                  AC: status change reflected in app.
[ ] 12.03 Edit fare_config (no app release).                        AC: price change appears in next estimate.
```
**Phase 12 Gate:** the team can approve drivers, watch live rides, and tune fares without a deploy · commit.

---

### PHASE 13 — Localization & polish

```
[ ] 13.01 Extract all strings to ARB; pt written in full; en scaffolded.  AC: app runs fully in Portuguese.
[ ] 13.02 Dobra currency + date/number formatting (intl).           AC: prices show as Db with correct formatting.
[ ] 13.03 In-app consent / privacy notice + terms acceptance.       AC: acceptance recorded.
[ ] 13.04 Empty/error/offline states across flows; retry UX.        AC: no dead-ends on a flaky network.
```
**Phase 13 Gate:** the app is fully Portuguese, formats Dobra correctly, captures consent, and degrades gracefully offline · build green · commit.

---

### PHASE 14 — Testing & hardening

```
[ ] 14.01 Unit tests: quote_fare math, state-machine transitions, dispatch eligibility, distance utils.  AC: green; meaningful coverage on logic.
[ ] 14.02 Widget/golden tests for core screens (request, driver offer, tracking).  AC: goldens stable.
[ ] 14.03 Integration test against local Supabase (Docker) with seeded data: request→match→complete.  AC: passes in CI.
[ ] 14.04 RLS cross-user denial tests (rider cannot read another's ride).  AC: denied as expected.
[ ] 14.05 GitHub Actions CI: analyze + test + build on every PR.    AC: CI green on a clean PR.
[ ] 14.06 Performance/network: throttled-network pass; payload + map-tile review.  AC: usable on simulated 3G.
```
**Phase 14 Gate:** CI green (analyze+test+build); RLS proven; usable under throttled network · commit.

---

### PHASE 15 — Store prep & launch

```
[ ] 15.01 [HUMAN] Google Play developer account ($25 one-time; identity verification). Apple Developer ($99/yr) for iOS.  AC: accounts ready; documented.
[ ] 15.02 Store listings (pt): icon, feature graphic, screenshots, description, privacy policy URL.  AC: listings drafted for both stores.
[ ] 15.03 [HUMAN] Play CLOSED TESTING — recruit 12 testers, run the mandatory 14-day test.  AC: 14-day/12-tester requirement satisfied.
[ ] 15.04 Build signing (Android keystore, iOS provisioning); release flavors.  AC: signed release builds produced.
[ ] 15.05 iOS build + TestFlight pass.                              AC: app runs on a real iPhone via TestFlight.
[ ] 15.06 Real-network QA in São Tomé (with partner): full trip on CST + Unitel.  AC: a real cash trip completes on-island.
[ ] 15.07 Staged rollout: supply-first soft launch in the densest corridor.  AC: launch checklist done; metrics dashboards live.
```
**Phase 15 Gate:** approved on Play + TestFlight; closed test passed; a real on-island trip completed; staged rollout live · commit `Phase 15: launch`.

---

### Post-launch (Phase 16+, not scheduled)
Digital payments (mobile money / GTI Switch) behind the payment interface · promos/referrals · rider-offer pricing experiment · Príncipe expansion. Gate: sustained liquidity in São Tomé first.

---

## 8. Verification Plan

**Automated (every Phase Gate):** `flutter analyze` · `flutter test` · a successful `flutter build` for the touched flavor · migrations re-apply cleanly.

**End-to-end (Phase 14–15):** phone OTP login → set pin pickup/drop → choose car/moto → request → driver online → offer → accept → drive → live track → complete → cash → rate. Run on real Android + iOS devices on real STP networks.

**Security:** RLS cross-user denial on `rides`/`ratings`/`saved_places`; state-machine spoof attempts (client cannot force `completed`); secrets-in-bundle grep; PII-in-logs grep.

**Marketplace correctness:** concurrent accept (no double-assign); dispatch cascade on decline/timeout; no-driver-found path; fare estimate vs final within band.

---

## 9. Session Execution Guide

1. Start every session with the **§0.4 preamble**.
2. Work the lowest-numbered unchecked task in the current phase; obey §0.3 guardrails.
3. Meet each task's `AC:` before checking it off.
4. Run the **Phase Gate** before advancing; commit `Phase N: <name>`.
5. `[HUMAN]` tasks → do the code part, document manual steps in `/docs/SETUP.md`, stub, continue.
6. **The two riskiest things come early on purpose:** real +239 OTP delivery (Phase 0) and the concurrent dispatch/accept correctness (Phase 5). Prove both before building on top of them.
7. **Estimate:** ~24–30 focused sessions. This is NOT a single one-shot — it is a sequence of individually one-shottable, independently verifiable units.
