# Dugout Oceania Tracker

Independent public-data box-office tracking project for Australia and New Zealand.

## Initial markets
- Australia (AU)
- New Zealand (NZ)

## Initial cinema research targets
Australia: HOYTS, Event Cinemas, Village Cinemas.
New Zealand: HOYTS, Event Cinemas, Reading Cinemas.

These are research targets only. No integration or data access is assumed until verified.

## Tracking goals
1. Movie and showtime discovery.
2. Cinema, venue, auditorium, date and session identifiers.
3. Seat-level availability snapshots where publicly accessible.
4. Ticket category and face-value pricing, separated from taxes and booking fees.
5. Verified sold-seat counts, gross and occupancy where the source supports them.
6. Historical snapshots and country/city/chain/movie reporting.

## Data-quality rules
- Preserve raw source values alongside normalized values.
- Never label unavailable seats as sold without evidence.
- Keep verified and estimated figures separate.
- Exclude taxes and convenience/booking fees from ticket face-value gross.
- Record source, capture time, currency and confidence for every observation.
- Do not invent missing prices, capacities, seat states or sales.

## Architecture
Android-friendly maintenance through GitHub UI and GitHub Actions. Python collectors, structured configuration, and a durable historical data store will be added after source research.

This repository is independent of Dugout India Tracker and Dugout UK Tracker. No changes to those projects are required.

## Current status
Repository scaffold only. Cinema endpoints, authentication requirements, coverage and seat-level capabilities remain under investigation.
