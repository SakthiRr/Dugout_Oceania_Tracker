# HOYTS Australia validation plan

Status: **permission gate - no live collector or probe run yet**  
Research date: 2026-12-31

## Why the live test is paused

HOYTS' current Terms of Use say Online Services content may be used only for personal, non-commercial use unless expressly authorised in writing by HOYTS or its affiliates. The terms also reserve the right to deny access for conduct considered a breach. A publicly reachable endpoint and a third-party reverse-engineered adapter do not override those terms.

Official terms: https://www.hoyts.com.au/terms-and-conditions

Before Dugout runs automated requests or stores/re-publishes HOYTS session/seat data, obtain written permission or confirmation of an authorized data channel that covers the intended use. Do not assume that a public GitHub repository, low request rate, no-login endpoint, or read-only access grants that permission.

## Technical reference (not yet independently validated by Dugout)

The MIT-licensed [auscinema-seatfinder](https://github.com/miloli-git/auscinema-seatfinder) documents these AU routes:

| Stage | Documented route | Key information |
|---|---|---|
| Cinema catalogue | `GET https://apim-aea.hoyts.com.au/cinemaapi-au-live/api/cinemas` | Cinema ID, name, state, slug, timezone and features |
| Sessions | `GET https://apim-aea.hoyts.com.au/cinemaapi-au-live/api/sessions/{cinemaId}?partnerId=ALL` | Session ID, Vista movie ID, local date, session type, experience tags, screen name and allocated seating |
| Seat map | `GET https://apim-aea.hoyts.com.au/ticketing-au-live/api/v1/ticket/seats/{cinemaId}/{sessionId}/` | Areas, rows, individual seats, sold/unavailable flags and grouped seats |

Reference endpoint notes: https://github.com/miloli-git/auscinema-seatfinder/blob/main/docs/endpoints.md

These undocumented routes can change. They must not be treated as stable APIs or queried until the permission gate is cleared.

## Planned single-session test after authorization

1. Fetch the AU cinema catalogue once.
2. Select one cinema and one user-selected movie/date.
3. Fetch that cinema's session list once and filter locally by movie ID and local date.
4. Select one currently bookable allocated-seating session.
5. Fetch exactly one seat map.
6. Save a redacted, minimal diagnostic record: capture timestamp, cinema/session identifiers, raw experience labels, area/category labels, and seat-state totals. Do not store personal or payment data.
7. Compare the result with the official seat-selection UI. Do not attempt checkout or payment.
8. Repeat only if needed to diagnose a discrepancy; no polling schedule or bulk sweep in this phase.

## Seat-state normalization contract

- `sold=true` => `sold` (source flag explicitly says sold).
- `unavailable=true` => `unavailable` (do not count as sold).
- neither flag present => `available`, subject to seat-type rules.
- wheelchair => `special`; companion/carer => `companion`.
- gap => `spacer`; do not include in capacity.
- unknown or malformed state => `unknown` / `unavailable`, never sold.
- grouped daybed/lounge seats must be expanded into their individual seat members without double-counting.

A seat map is a point-in-time availability view, not a ticket-sales ledger. It cannot by itself prove paid tickets, ticket face values, gross or historical sales. Snapshot deltas may be reported as estimated movement only, and only after validating hold/release behaviour.

## Price and format checks still required

- Confirm whether the booking flow exposes per-seat-category face value before booking fees, taxes and surcharges.
- Preserve source-native `typeId`, `originalTags`, `screenName` and area names.
- Normalize projection (2D/3D/etc.) separately from premium experience (XTREME/LUX/etc.) and presentation class. Never collapse these into one field.
- Do not infer a ticket price from a seat-area name.

## Release gate

A live GitHub Actions probe may be added only after the project has documented permission or an authorized channel covering automated access and intended data use. Until then, HOYTS remains a research-only candidate and no HOYTS endpoint is called by Dugout workflows.
