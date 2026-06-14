# Vambora — Platform Briefing

> Give this file to any AI so it instantly understands what Vambora is.

## What It Is

**Vambora** is a ride-hailing mobile app for **São Tomé and Príncipe** that connects riders with nearby drivers — both **cars** and **moto-taxis**. It is cash-first, Portuguese-first, and built to stay usable on patchy mobile networks. The name comes from the Portuguese *"vamos embora"* → **"let's go."**

## The Problem

Getting around São Tomé means flagging down a moto-taxi in the street or asking a hotel to phone a taxi. There is no reliable on-demand option, no upfront pricing, no live tracking, and no accountability or safety layer. Uber is technically listed but not meaningfully operational, and the remaining "options" (Hannk, OpaTaxi) are thin global aggregators with no real local presence.

## The Solution

On-demand rides in a few taps, designed around how the island actually moves:

1. **Pin-based pickup & drop-off** — map-pin selection, because typed-address/geocoding data is sparse for STP
2. **Car or moto** — moto-taxi is a first-class vehicle type, not an afterthought
3. **Upfront fare estimate** — transparent, distance + time pricing in Dobra (Db / STN)
4. **Nearest-driver matching** — PostGIS proximity + sequential dispatch
5. **Live tracking** — watch the driver arrive and follow the trip in real time
6. **Cash payment** — paid directly to the driver; no money moves through the app in the MVP
7. **Two-way ratings** — trust and accountability on both sides
8. **Safety basics** — share-trip link + emergency button
9. **Portuguese UI** — localized from day one

## Who It's For

- **Riders** in São Tomé city who want a fast, fair, trackable ride
- **Car drivers and moto-taxi riders** wanting a steady stream of fares and cashless dispatch (the ride is cashless to find; payment is cash)
- **Later:** Príncipe island, and digital/mobile-money payments as they mature

## Business Model

| Stream | Model |
|--------|-------|
| **Commission per ride** | A take-rate on each completed ride (settled with drivers; cash-first in v1) |
| **Future: digital payments** | In-app wallet / mobile money once providers (e.g. GTI Switch) mature |
| **Future: promotions** | Sponsored placements, partner promos |

The MVP optimizes for **liquidity** (enough drivers online for fast matches), not profitability.

## Competitive Advantage

- **Local-first**: built for São Tomé — Portuguese, Dobra, pin-based UX, low-data networks
- **Moto-first**: the dominant local transport mode is a core vehicle type
- **Cash-first**: matches a cash-dominant economy instead of fighting it
- **No entrenched competitor**: a focused, well-localized app can own the market
- **Cheap to run**: ~$25–75/month infra at MVP scale (see implementation plan §9)

## Tech Stack

- **App**: Flutter (Dart) — one codebase, Android first, **iOS at launch**
- **State / nav / models**: Riverpod · go_router · freezed
- **Backend**: Supabase — PostgreSQL + **PostGIS**, Auth (phone OTP), Realtime, Edge Functions
- **Realtime**: Broadcast (live GPS) · Presence (driver online) · Postgres Changes (ride status)
- **Maps**: Google Maps display behind a swappable `MapProvider` (routing can move to Mapbox)
- **Push / errors**: Firebase Cloud Messaging · Sentry
- **Auth**: phone-number OTP via an SMS provider with confirmed +239 routing
- **Payments**: cash-first; digital deferred (payment logic isolated behind an interface)

## Team

- **Felipe** — newly graduated software developer, technical lead. Speaks Portuguese, English, Spanish.
- **Santomean co-founder** — native of São Tomé and Príncipe with local connections; owns on-the-ground driver onboarding, go-to-market, and the legal/regulatory track.

## Target Market (Priority Order)

1. 🇸🇹 **São Tomé city** — launch market; highest density of riders and moto-taxis
2. 🇸🇹 **Rest of São Tomé island** — expand outward as supply grows
3. 🇸🇹 **Príncipe** — second island, post-launch
4. **Digital payments & new verticals** — once liquidity is proven

## Key Regulatory Notes (partner-owned, outside the code)

- Company registration in STP
- Any transport/operator or ride-hailing platform licensing
- Driver agreements (independent-contractor terms) and insurance expectations
- Consumer-protection / pricing transparency
- Data protection for personal + location data

## Branding

- **Name**: Vambora ("let's go")
- **Colours**: Vambora Gold `#F4B63C`, Charcoal `#2A2E38`, White `#FFFFFF`; Deep Gold `#C8911F` for small gold text on white
- **Logo**: wordmark "Vam" (gold) + "bora" (charcoal) + trailing gold double-chevron; "bora" turns white on dark
- **App icon**: "V" badge — charcoal V on a gold tile
- **Type**: Manrope (display/headings/logo), Inter (body/UI)
- **Voice**: warm, direct, Portuguese-first — "Bora!", "A tua boleia chegou", "Paga em dinheiro"
- Full system: `Vambora-Brand-Guide.html` + `/Branding/`

## Codebase Location

`C:\dev\Personal\Vambora\`

- `/Branding/` — logo SVGs, app-icon-on-phone, brand reference
- `Vambora-Brand-Guide.html` — full brand guide
- `VAMBORA_BRIEFING.md` — this file
- `implementation_plan.md` — execution-ready build plan
- `/app/` — Flutter application (to be built)
- `/backend/supabase/` — migrations + edge functions (to be built)
