# Source register

Research is based on public chain pages reviewed on 2026-12-31. A public session page is not proof of an API or seat-state endpoint. No seat-level collector is verified yet.

| Country | Chain | Showtime evidence | Seat-map evidence | Price evidence | Current status |
|---|---|---|---|---|---|
| AU | HOYTS | Official session-times page | Official booking guide says seat selection is part of checkout; endpoint/state untested | Ticket selection follows seat selection; booking fee is separate | Public web flow confirmed; API/seat states unverified |
| AU | Event Cinemas | Official site has Times & Tickets and cinema/session listings | Official support confirms allocated seating and seat-map legend | Needs live checkout test | Public web flow confirmed; API/seat states unverified |
| AU | Village Cinemas | Official FAQ describes cinema/movie/date session-time filter and online sales | Terms say allocated seating allows seat choice where applicable | Booking fees and premium surcharges are separately described | Public web flow confirmed; API/seat states unverified |
| AU | Reading Cinemas | Official movie pages indexed with cinema-specific session times | Not yet tested | Not yet tested | Public showtime pages observed; further testing required |
| NZ | HOYTS | Official NZ session-times page | HOYTS booking guide describes seat selection; NZ-specific endpoint/state untested | Official guide distinguishes NZ booking fees and session surcharges | Public web flow confirmed; API/seat states unverified |
| NZ | Event Cinemas | Research pending | Research pending | Research pending | Research pending |
| NZ | Reading Cinemas | Official movie pages indexed with cinema-specific session times | Not yet tested | Not yet tested | Public showtime pages observed; further testing required |

## External showtime API leads (not selected as core dependency)

- Showtimes API announced AU/NZ coverage in December 2026, claiming 310+ cinemas, including major chains and independents. It is a third-party showtime feed; it does not establish ticket prices, seat states or sales counts. Evaluate coverage and cost before use.
- API Cinéma documents an Australia feed for HOYTS, Event and Palace. Its published free tier is limited to 100 requests/week for trials/non-commercial projects; paid plans are not assumed acceptable for this project. It explicitly does not include ticket prices.

## Evidence links

- HOYTS AU sessions: https://www.hoyts.com.au/session-times
- HOYTS NZ sessions: https://www.hoyts.co.nz/session-times
- HOYTS online booking steps: https://support.hoyts.com.au/hc/en-us/articles/217685347-How-to-Purchase-Tickets-Online
- Event Cinemas AU cinemas: https://www.eventcinemas.com.au/Cinemas
- Event allocated seating: https://support.eventcinemas.com.au/support/solutions/articles/51000369864-what-is-allocated-seating-
- Village Cinemas FAQ: https://villagecinemas.com.au/faq
- Village Cinemas terms: https://villagecinemas.com.au/terms-and-conditions
- Reading Cinemas AU: https://readingcinemas.com.au/
- Reading Cinemas NZ: https://readingcinemas.co.nz/
- Third-party Showtimes API announcement: https://showtimes-api.com/announcements
- API Cinéma AU guide: https://api-cinema.com/en/guides/cinema-showtimes-api-australia

## Status definitions
- Research pending: not yet tested.
- Public web flow confirmed: official public pages expose relevant movie/session or booking steps.
- API verified: a repeatable unauthenticated or documented public endpoint has been tested.
- Seat map verified: a session seat map has been retrieved.
- Seat states verified: individual states have been validated against the live interface.
- Price verified: ticket face-value price is available and distinguished from taxes/fees.
- Integrated: automated collector passes repeatable tests.
- Blocked: access is unavailable or requires unsupported/private credentials; include evidence.
