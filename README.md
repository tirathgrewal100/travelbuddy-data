# Travel Buddy data

Public travel data (places, stays, rest stops, distances, warnings) used by the Travel Buddy app. All prices are estimates.

## Budget levels (data_version 2026.11.24.1, app v1.0.7)

- `tiers`: planning assumptions for four budget levels (budget-friendly, mid-range, upper mid-range, high-end): food per adult per day (veg / non-veg), tickets, activities, guides, local transport, shopping and snacks, plus the train / bus class and fare point each level uses. These are Travel Buddy estimates, not quoted prices.
- `stayTiers` (per destination): ₹ per room per night for each level, derived from that destination's researched `prices` (high-end is approx.).
- Older app versions ignore both fields (schema_version stays 1).

## v1.0.9 data (data_version 2026.12.07.2, app v1.0.9)

- `sights` per destination: entry fees per place (adult / child / camera, guide, options) with source URL and checked date; `localRates`; top-level `sightRules`. Unknown fee = not given (the app shows "not confirmed").
- Stays: `level` (Travel Buddy grouping, approx), `geo`, `parking`, `contact` (phone / email only from official or government pages, with source and checked date).
- Places: `geo` (OpenStreetMap Nominatim / Wikipedia, approx), `photo` (Wikimedia Commons, CC-BY / CC-BY-SA / CC0 / PD, with author, licence and file page), `parking`, `contact`.
- Rest stops: `geo` (`geoTown: true` = only the town position is known).
- `safety` per destination: zones (sourced police / tourism / government / repeated news; neutral wording; `caution` or `avoidNight`; optional `until` for temporary zones), helplines, women-traveller notes, best time and transport; `offices` (India Tourism offices, official booking sites).
- `verify` (top level): red-flag phrases and the 1930 / cybercrime.gov.in report links used by Click & Verify.
- `privacy.html`: the app's privacy policy (English, Punjabi, Hindi).
- Older apps ignore the new fields (schema_version stays 1).
