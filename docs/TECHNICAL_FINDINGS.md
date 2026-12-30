# Technical findings - initial research

Research date: 2026-12-31

## Most important discovery: existing seat-level implementation reference

The public MIT-licensed project [auscinema-seatfinder](https://github.com/miloli-git/auscinema-seatfinder) documents working read-only cinema adapters for Event, HOYTS, Reading and Village in Australia. Its README says it refreshes cached sessions and reads the seat map live, and hands booking back to the cinema. This is a technical reference, not proof that Dugout has independently validated the endpoints or has permission for every intended use.

Reference docs:
- [Chain endpoint notes](https://github.com/miloli-git/auscinema-seatfinder/blob/main/docs/endpoints.md)
- [Repository README](https://github.com/miloli-git/auscinema-seatfinder)

## Chain-by-chain technical leads

### HOYTS Australia
The reference project documents:
- Public cinema catalogue API.
- Per-cinema sessions API.
- Public seat-map API keyed by cinema and session.
- Seat map distinguishes sold/unavailable flags, seat areas, seat types and grouped seats/daybeds.
- Session feed includes local date/time, screen/experience tags and allocated-seating flag.

The published HOYTS API host differs from an older public cinema catalogue mirror. Do not hardcode either host without a fresh validation against the live official site.

### Village Cinemas Australia
The reference project documents:
- Public sessions search route with cinema/movie/date facets.
- Public seat-map route requiring cinema and session identifiers.
- Per-seat availability, status, seat type, area/category and physical position.
- Session feed includes experience labels and live seats-available count.

### Reading Cinemas Australia / New Zealand
The reference project documents:
- A public bootstrap settings route that returns a short-lived bearer token, then cinema/session routes.
- Australia and New Zealand country identifiers (AU=1, NZ=2).
- Session records include scheduled film ID, local timestamp, auditorium, reserved-seating flag, available seats and total capacity.
- A ticketing seat-plan POST returns individual seat cells, category codes, booked/available flags and explicit row/column coordinates.
- The documented AU adapter was validated by its author against AU venues; NZ still requires independent validation.

### Event Cinemas Australia
The reference project documents public session and seat-map JSON routes with per-seat status and area categories.

**Compliance hold:** Event Cinemas' own terms prohibit data mining, robots, screen scraping and use of site content (including session times) for commercial purposes. Do not build or run an automated Event collector without written permission or a clearly authorized data channel. Official support confirms allocated seating, but that does not grant extraction permission.

## Third-party showtime feeds and cost

- Showtimes API announced coverage of 310+ AU/NZ cinemas in December 2026, but its published country pricing is A$99/month for Australia and NZ$119/month for New Zealand. It is showtime data, not seat-level sales data. This is not selected as a core dependency.
- API Cinéma's AU guide describes HOYTS/Event/Palace showtimes and booking links, but explicitly says ticket prices are not included; its free tier is 100 requests/week for trial/non-commercial use. Not selected as a core dependency.

## What this means for Dugout

1. Do not start with a paid showtime API.
2. Prioritise independent validation of HOYTS AU, Village AU and Reading AU/NZ.
3. Treat Event AU as blocked for automated collection until permission/authorized access is established.
4. Preserve raw experience/format values; normalize projection format separately from premium experience and presentation class.
5. Seat states must remain explicit: available, sold/booked, blocked/unavailable, companion/special, spacer, unknown. Never infer sold from unavailable.
6. Seat maps and available-seat counts are not proof of historical tickets sold. Snapshot deltas can estimate movement only; verified gross needs actual paid ticket price and sold counts or an explicitly labelled estimate.

## Next validation sequence

- Validate HOYTS AU catalogue → sessions → one live seat map at low request rate, checking official terms first.
- Validate Village AU sessions → seat map and price-category source.
- Validate Reading AU, then NZ countryId=2, including seat-plan response.
- Keep Event out of the automated run until authorization is resolved.
