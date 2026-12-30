# Technical findings - initial research

Research date: 2026-12-31

## Most important discovery: existing open-source seat-level implementation reference

The public MIT-licensed project [auscinema-seatfinder](https://github.com/miloli-git/auscinema-seatfinder) documents read-only cinema adapters for Event, HOYTS, Reading and Village in Australia. Its README says it reads public session/seat endpoints and hands booking back to the cinema. This is a technical reference, not proof that Dugout has independently validated the endpoints or has permission for every intended use.

Reference docs:
- [Chain endpoint notes](https://github.com/miloli-git/auscinema-seatfinder/blob/main/docs/endpoints.md)
- [Repository README](https://github.com/miloli-git/auscinema-seatfinder)

## HOYTS Australia - technical lead, permission gate

The reference project documents:
- Public cinema catalogue API.
- Per-cinema sessions API.
- Public seat-map API keyed by cinema and session.
- Seat map distinguishes sold/unavailable flags, seat areas, seat types and grouped seats/daybeds.
- Session feed includes local date/time, screen/experience tags and allocated-seating flag.

The documented AU bases are:
- `https://apim-aea.hoyts.com.au/cinemaapi-au-live/api/`
- `https://apim-aea.hoyts.com.au/ticketing-au-live/api/v1/`

The documented routes and response semantics are recorded in [HOYTS validation plan](HOYTS_VALIDATION_PLAN.md). These are undocumented third-party-researched routes and have not been independently tested by Dugout.

**Access + permission gate:** HOYTS' current [Australian Terms of Use](https://www.hoyts.com.au/terms-and-conditions) state that its Online Services are made available solely for access from places in Australia and to users located in, or ordinarily resident in, Australia. The user is operating this project from India, so do not manually access the AU booking flow or call its endpoints as a workaround. The terms also limit content use to personal, non-commercial use unless expressly authorized in writing. Do not run automated collection, archive/re-publish the data, or schedule a collector unless HOYTS confirms an authorized access route and the intended use in writing. The [NZ terms](https://www.hoyts.co.nz/terms-and-conditions) contain a separate NZ territorial restriction. No live probe has been run.

## Village Cinemas Australia - technical route documented; authorization gate

The independent reference adapter documents these unauthenticated GET routes (not queried by Dugout):
- Sessions: `GET https://villagecinemas.com.au/api/algolia/sessions/hits` with optional repeated `f.c={cinemaId}`, `f.m={movieHoCode}`, and `f.d={YYYY-MM-DD}` facets. Cinema IDs are 3-digit Vista site codes; movie IDs are Vista `HO...` codes. Hits include local showtime, `seatsAvailable`, allocated-seating flag, experience label, cinema and movie metadata. Screen/auditorium label is not present in the documented feed.
- Seat map: `GET https://villagecinemas.com.au/api/session/seat-map?clientClass=WWW&cinemaId={cinemaId}&sessionId={sessionId}`. Both IDs and `clientClass=WWW` are required according to the reference documentation. Seat cells include `available`, `status`, `seatType`, area/category and explicit `position.row` / `position.column`.
- Documented seat-state interpretation: `available:true` is not sufficient alone; the reference requires `status:0` and a bookable seat type. `status:-1` with empty seat ID is a structural gap; carer and wheelchair seats need separate special handling. Preserve raw status and availability fields; do not equate every unavailable/held seat with a confirmed sale.
- Documented experience labels include Standard, Gold Class, IMAX, Vmax, Vpremium and 4DX. Preserve raw label/code and normalize projection format separately from premium experience. Session feed does not expose a screen/auditorium label in the documented shape.
- The independent project reports the adapter as implemented and live-checked by its author; that is not independent verification by Dugout.

**Official terms review:** [Village Cinemas Terms and Conditions](https://villagecinemas.com.au/terms-and-conditions) clause 14.2 requires written permission for public republication/communication of website content and other listed reuse; clause 14.3 permits browser viewing and one copy/download for personal, non-commercial use. Clause 17.2 prohibits interfering with or disrupting the website or its servers/networks. The reviewed terms do not expressly grant permission for automated API collection or recurring archival. They do not show the same explicit Australia-only access restriction found in the HOYTS AU terms. Do not infer that an unauthenticated JSON route or personal-project status authorizes automated access. Before any API probe, scheduled collector, or retention/republication beyond a single personal copy, request written confirmation from Village. No Village endpoint has been called by Dugout.

Official references: [terms](https://villagecinemas.com.au/terms-and-conditions), [FAQ](https://villagecinemas.com.au/faq), [contact](https://villagecinemas.com.au/contact-us).

## Reading Cinemas Australia / New Zealand
The reference project documents:
- A public bootstrap settings route that returns a short-lived bearer token, then cinema/session routes.
- Australia and New Zealand country identifiers (AU=1, NZ=2).
- Session records include scheduled film ID, local timestamp, auditorium, reserved-seating flag, available seats and total capacity.
- A ticketing seat-plan POST returns individual seat cells, category codes, booked/available flags and explicit row/column coordinates.
- The documented AU adapter was validated by its author against AU venues; NZ still requires independent validation.

No live Dugout validation has been run. Review official terms and authorization before automated integration.

## Event Cinemas Australia
The reference project documents public session and seat-map JSON routes with per-seat status and area categories.

**Compliance hold:** Event Cinemas' own terms prohibit data mining, robots, screen scraping and use of site content (including session times) for commercial purposes. Do not build or run an automated Event collector without written permission or a clearly authorized data channel.

## Third-party showtime feeds and cost
- Showtimes API announced coverage of 310+ AU/NZ cinemas in December 2026, but its published country pricing is A$99/month for Australia and NZ$119/month for New Zealand. It is showtime data, not seat-level sales data. This is not selected as a core dependency.
- API Cinéma's AU guide describes HOYTS/Event/Palace showtimes, but explicitly says ticket prices are not included; its free tier is 100 requests/week for trial/non-commercial use. Not selected as a core dependency.

## Data quality requirements
1. Preserve raw source values alongside normalized values.
2. Never label unavailable seats as sold without evidence.
3. Keep verified and estimated figures separate.
4. Exclude taxes and convenience/booking fees from ticket face-value gross.
5. Record source, capture time, currency and confidence for every observation.
6. Do not invent missing prices, capacities, seat states or sales.
7. Preserve raw format/experience values; normalize projection format separately from premium experience and presentation class.
8. Seat maps and available-seat counts are not proof of historical tickets sold. Snapshot deltas are estimates only unless a source exposes confirmed sold counts.

## Next sequence
1. Obtain written confirmation from HOYTS that the user may access the relevant AU/NZ online services from India and that the proposed personal research/data retention is permitted.
2. After authorization, test one AU cinema, one selected movie/date, one session and one seat map only.
3. Validate the returned seat states against the official booking UI, without checkout/payment.
4. Validate ticket face value independently of fees/taxes.
5. Village AU route shapes are documented as a technical lead, but no live Dugout request is permitted until written confirmation covers India-based access, low-rate read-only API requests, personal research, snapshot retention and any intended sharing.
6. Research Reading AU/NZ terms and authorized data routes before implementing those adapters.
