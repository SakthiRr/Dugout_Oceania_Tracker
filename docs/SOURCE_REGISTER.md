# Source register

Research is based on public chain pages reviewed on 2026-12-31. A public session page is not proof of an API or seat-state endpoint. No seat-level collector is verified yet.

| Country | Chain | Showtime evidence | Seat-map evidence | Price evidence | Current status |
|---|---|---|---|---|---|
| AU | HOYTS | Official session-times page; public API routes documented by independent MIT seatfinder project | Seat-map route and seat states documented by independent project; not independently re-tested by Dugout | Ticket selection follows seat selection; booking fee is separate | **Access + permission gate:** HOYTS AU online services are stated to be for access from Australia and users located in or ordinarily resident in Australia. The project is operated from India. Do not manually validate the booking page or run automated probes until HOYTS confirms in writing that access from India and the intended personal research use are authorized. Content reuse remains subject to its terms. |
| AU | Event Cinemas | Official site has Times & Tickets and cinema/session listings | Official support confirms allocated seating and seat-map legend | Needs authorized live checkout test | Public web flow confirmed; automated extraction on hold - site terms prohibit scraping/data mining and commercial reuse |
| AU | Village Cinemas | Official FAQ plus public sessions index route documented by independent MIT seatfinder project | Public seat-map route and per-seat status/geometry documented by independent project; not independently re-tested by Dugout | Official terms say listed website prices include GST where applicable; booking fee is separate. Session-specific face-value ticket price still unverified | **Permission gate:** official terms allow browser viewing and a single copy for personal non-commercial use, but prohibit public republication of website content without written permission and prohibit interference/disruption. Automated collection/retention is not expressly authorized. Ask Village for written approval before any API probe or collector |
| AU | Reading Cinemas | Official movie pages; public API documented by independent MIT seatfinder project | Seat-plan route and per-seat states documented by independent project; not independently re-tested by Dugout | Ticket types/seat-plan flow documented; face-value extraction still needs validation | Research candidate; verify terms and authorization before any automated integration |
| NZ | HOYTS | Official NZ session-times page | Booking guide describes seat selection; NZ-specific API/seat states untested | Official guide distinguishes NZ booking fees and session surcharges | Public web flow confirmed; API investigation pending and subject to NZ terms |
| NZ | Event Cinemas | Research pending | Research pending | Research pending | Research pending |
| NZ | Reading Cinemas | Official movie pages; same API family documents countryId=2 for NZ | Shared Vista-backed seat-plan flow is documented for AU; NZ live validation pending | Not yet tested | Research candidate; verify terms and authorization before any automated integration |

## External showtime API leads (not selected as core dependency)

- Showtimes API announced AU/NZ coverage in December 2026, claiming 310+ cinemas, including major chains and independents. It is a third-party showtime feed; it does not establish ticket prices, seat states or sales counts. Evaluate coverage and cost before use.
- API Cinéma documents an Australia feed for HOYTS, Event and Palace. Its published free tier is limited to 100 requests/week for trials/non-commercial projects; paid plans are not assumed acceptable for this project. It explicitly does not include ticket prices.

## Evidence links

- HOYTS AU sessions: https://www.hoyts.com.au/session-times
- HOYTS AU terms: https://www.hoyts.com.au/terms-and-conditions
- HOYTS NZ sessions: https://www.hoyts.co.nz/session-times
- HOYTS online booking steps: https://support.hoyts.com.au/hc/en-us/articles/217685347-How-to-Purchase-Tickets-Online
- AusCinema seatfinder endpoint notes: https://github.com/miloli-git/auscinema-seatfinder/blob/main/docs/endpoints.md
- Event Cinemas AU cinemas: https://www.eventcinemas.com.au/Cinemas
- Event allocated seating: https://support.eventcinemas.com.au/support/solutions/articles/51000369864-what-is-allocated-seating-
- Village Cinemas FAQ: https://villagecinemas.com.au/faq
- Village Cinemas contact: https://villagecinemas.com.au/contact-us
- Village Cinemas terms: https://villagecinemas.com.au/terms-and-conditions
- Reading Cinemas AU: https://readingcinemas.com.au/
- Reading Cinemas NZ: https://readingcinemas.co.nz/
- Third-party Showtimes API announcement: https://showtimes-api.com/announcements
- API Cinéma AU guide: https://api-cinema.com/en/guides/cinema-showtimes-api-australia

## Status definitions
- Research pending: not yet tested.
- Public web flow confirmed: official public pages expose relevant movie/session or booking steps.
- API verified: a repeatable authorized endpoint has been tested.
- Seat map verified: a session seat map has been retrieved through an authorized channel.
- Seat states verified: individual states have been validated against the live interface.
- Price verified: ticket face-value price is available and distinguished from taxes/fees.
- Integrated: automated collector passes repeatable tests.
- Permission gate: technical route may be documented, but automated use is paused pending permission/authorized channel.
- Blocked: access is unavailable or requires unsupported/private credentials; include evidence.
