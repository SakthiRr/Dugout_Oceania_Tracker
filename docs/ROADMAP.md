# Development roadmap

## Phase 0 - Source research
- [ ] Verify public movie/showtime discovery for each target chain.
- [ ] Identify venue identifiers, session identifiers and date parameters.
- [ ] Determine access requirements, rate limits and geographic restrictions.
- [ ] Obtain written authorization for any automated access not clearly permitted by the chain's terms.
- [ ] Test whether seat maps expose individual seat states.
- [ ] Determine whether ticket face-value prices are available before fees/taxes.
- [ ] Record evidence and limitations per chain.

## Phase 1 - Showtime foundation
- [ ] Canonical movie, venue and session models.
- [ ] Per-chain showtime adapters.
- [ ] Duplicate-session detection.
- [ ] Raw response archival and capture metadata.

## Phase 2 - Seat and price collection
- [ ] Seat-map adapters where permitted and technically accessible; do not treat public endpoint visibility as permission.
- [ ] Explicit available / sold / blocked / unknown state handling.
- [ ] Dynamic ticket-category and price mapping.
- [ ] Capacity and price validation.

## Phase 3 - Box-office calculations
- [ ] Verified sold tickets and face-value gross.
- [ ] Estimated figures kept separate from verified figures.
- [ ] Occupancy excludes unknown and zero-capacity sessions.
- [ ] Country, city, chain, venue, language and format rollups.

## Phase 4 - Automation and reporting
- [ ] GitHub Actions schedules and manual dispatch.
- [ ] Historical database and backups.
- [ ] Static dashboard and exports.
