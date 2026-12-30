# Village Cinemas Australia - validation and authorization plan

Research date: 2026-12-31

## Current decision

<badge>Authorization required</badge>

Village is a strong technical candidate, but Dugout has **not** accessed Village's website endpoints. The independent reference project documents a working sessions and seat-map adapter; this is technical evidence only, not authorization for this project's use.

The project is operated from India and is intended for personal, non-commercial research. The official Village terms reviewed do not show the same explicit Australia-only territorial restriction found in the HOYTS AU terms. They also do not expressly authorize automated collection or recurring snapshots.

## Official terms reviewed

Source: https://villagecinemas.com.au/terms-and-conditions

- Clause 14.2 requires written permission for specified reuse of website content, including reproducing, adapting, republishing, transmitting, communicating to the public or making website content publicly available.
- Clause 14.3 permits viewing the website in a browser and saving, printing or downloading a single copy for personal, non-commercial use.
- Clause 17.2 prohibits interfering with or disrupting the website, its hosting server, or connected servers/networks.
- Ticket prices quoted on the website are in AUD and include GST where applicable (clause 13.3).
- Online booking fees are separate (FAQ: https://villagecinemas.com.au/faq).

Interpretation: these clauses do not clearly grant permission for automated API requests, repeated polling, bulk archival, or public dashboard publication. A personal/non-commercial project and a publicly reachable endpoint are not, by themselves, authorization.

## Technical reference - not independently tested by Dugout

Reference: https://github.com/miloli-git/auscinema-seatfinder/blob/main/docs/endpoints.md

### Session discovery

```
GET https://villagecinemas.com.au/api/algolia/sessions/hits
```

Documented optional filters:
- `f.c={cinemaId}` - cinema ID; repeat for multiple cinemas
- `f.m={movieHoCode}` - movie Vista HO code
- `f.d={YYYY-MM-DD}` - local session date
- `f.x={experienceCode}` - experience facet

The reference reports session hits with session ID, local showtime/date, seats-available count, allocated-seating flag, experience, cinema metadata and movie metadata. It reports no auditorium/screen label in the session hit.

### Seat map

```
GET https://villagecinemas.com.au/api/session/seat-map?clientClass=WWW&cinemaId={cinemaId}&sessionId={sessionId}
```

The reference reports a seat map grouped by area and row, with seat ID, row label, explicit row/column position, status, availability, seat type and category. Both cinema and session IDs are required.

### Data-quality handling if authorization is obtained

- Preserve raw `status`, `available`, `seatType`, area/category and coordinates.
- Do not map every unavailable seat to sold. Distinguish sold evidence from held/unavailable/unknown states.
- Treat gaps/aisles as structural spacers, not seats.
- Keep wheelchair and carer/companion positions separate from ordinary sellable seats.
- Preserve raw experience codes/labels (e.g. Gold Class, IMAX, Vmax, Vpremium, 4DX) and normalize experience separately from projection format (2D/3D/etc.).
- Do not infer screen/auditorium, price, capacity or tickets sold when the source does not provide them.
- Session `seatsAvailable` is a live availability count, not a confirmed sales ledger.
- Ticket face value must be separated from online booking fee and any other charges. The public terms say displayed website prices include GST where applicable; do not subtract GST unless the displayed amount and applicable tax treatment are validated for the specific ticket.
- Snapshot deltas remain estimates, not verified sales, unless the source semantics are independently validated.

## Permission request gate

Before any manual API validation, automated API probe, recurring polling, or historical snapshot retention, obtain written confirmation from Village that it permits:
1. Access by a project operator located in India.
2. Low-rate, read-only requests to the documented public sessions and seat-map routes.
3. Capturing and retaining timestamped session/seat-availability snapshots for personal, non-commercial research.
4. Any proposed public display or sharing of derived aggregate results (if intended).

Contact route: https://villagecinemas.com.au/contact-us

No proxy, VPN, browser challenge workaround, bulk crawl, or recurring workflow should be used to bypass a restriction.

## One-session validation after written authorization

Only after written approval:
1. Select one AU cinema, one movie, one date and one allocated-seating session.
2. Make the minimum permitted request sequence: filtered session lookup, then one seat-map request.
3. Compare the returned seat map with the normal booking interface without selecting tickets or proceeding to payment.
4. Record the raw response, capture time, response status and terms/authorization reference.
5. Validate seat-state mapping, experience tags, projection format and any visible ticket face value.
6. Stop if access is denied, rate-limited, challenged, or the response suggests the route is not intended for this use.

## Release gate

No Village collector or scheduled GitHub Actions workflow until written authorization covers India-based access, the proposed read-only request pattern, personal research and snapshot retention. This plan adds documentation only; it does not call Village endpoints or change other trackers.
