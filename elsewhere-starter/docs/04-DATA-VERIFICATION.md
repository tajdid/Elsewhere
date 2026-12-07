# Data model and verification policy
## Source of truth
`src/lib/schema.ts` defines Zod validation and inferred TypeScript types. `src/data/places.json` is the actual fixture dataset. `src/lib/places.ts` validates at import/build and checks ID/slug uniqueness. Data does not need an API. Optional future database tables are described below; they are not required to run.

## Place contract
| Field | Type | Rules |
|---|---|---|
| id | stable string | Required, unique, immutable across name changes |
| slug | lowercase URL string | Required, unique; changing needs redirect |
| name | string | Required, user-facing; never interpreted as HTML |
| isSample | boolean | True for every fixture; keep labels for all sample records |
| category | enum | Café / Co-working / Restaurant / Hotel lounge |
| neighbourhood | string | Controlled editorial spelling; fixture areas are real Dubai area names |
| summary | string | Practical description, no unsupported superlatives |
| image, imageAlt, imageCredit | strings | Local source, meaningful alt, attribution/provenance |
| modes | enum array | Focus / Casual / Meetings / Together; editorial fit only |
| priceNote | string | Currency, range, unit and qualifiers visible |
| hoursNote | string | Human-readable qualifier shown with the hours (or instead of them when `hours` is null) |
| policyNote | string | Laptop windows, purchase/booking requirements if sourced |
| address | string or null | Null for all sample venues |
| coordinates | `{lat,lng}` or null | Valid latitude/longitude ranges, null for all fixtures |
| website | URL or null | Null for all fixtures; shown only when set, opening in a new tab |
| amenities | object | All five evidence records required |
| wifiSpeed | `{downMbps, upMbps or null, measuredAt, source}` or null | One dated speed test. Older than 90 days or future-dated reads “needs retest”. Not allowed when Wi-Fi is “no” |
| wifiAccess | `{value: open/password/signup/unknown, password or null, source, checkedAt}` | Known values need a source and date. `password` only when the value is `password`. It's shown with Copy and its listed date, since passwords change |
| hours | `{source, checkedAt, week: {mon…sun: [open, close] or null}}` or null | Usual hours in 24-hour Dubai time; a close at or before the open runs past midnight; equal times mean 24 hours; null day = closed |

Fixture amenities: wifi, power, laptops, calls, stepFree. Wi-Fi speed, Wi-Fi access and usual hours are separate dated records (above), never inferred from the Wi-Fi evidence. Toilets, noise, prayer space, outdoor seating, accessibility beyond step-free entry, and sockets per table are **not inferred**. Add separately verified fields if introduced.

## Evidence contract
```
{
  "value": "yes | no | unknown",
  "status": "unknown | reported | verified | conflicting",
  "source": "editorial source reference or null",
  "checkedAt": "UTC ISO-8601 timestamp or null",
  "note": "scope, limitations and relevant context"
}
```
`stale` is derived, never stored. Verified requires a known yes/no value, source and date. Unknown status requires unknown value. A conflicting record should use unknown value because sources disagree; UI still says Conflicting reports. Starter schema enforces minimum verified/unknown invariants; production editorial review must enforce all governance rules and source adequacy.

## State and display table
| Stored situation | Display | Positive amenity filter |
|---|---|---|
| unknown / unknown | Not checked | Exclude |
| reported / yes | Yes · Reported | Exclude |
| reported / no | No · Reported | Exclude |
| verified / yes, ≤90 days | Yes · Verified | Include |
| verified / no, ≤90 days | No · Verified | Exclude |
| verified / yes or no, >90 days | Yes/No · Needs recheck | Exclude |
| verified with future timestamp | Yes/No · Needs recheck | Exclude; investigate bad clock/data |
| conflicting | Conflicting reports | Exclude |

Exactly 90 days old remains current; one millisecond older becomes stale. Clock is injectable in tests. Date aging is UTC elapsed duration; display is Asia/Dubai. The verified filter evaluates each selected amenity independently and requires all selected flags. Even a reported “yes” from venue staff is not an independent visit verification.

## Editorial procedure for real venues
1. Create draft with real identity, category, area and nullable address/coordinates. Keep all amenities unknown until evidence exists. Confirm the venue permits listing and that available imagery is licensed for the intended use.
2. Record source for each claim: venue page with URL/access date, direct dated staff confirmation, or dated editorial observation with observer reference and time/context. Keep staff personal details private.
3. Venue statements and community submissions become Reported. Independent editor observation may become Verified when it directly establishes the fact. A speed test must include measured Mbps, time, device/context and method in a future separate schema; Wi-Fi yes alone cannot imply speed.
4. Record limitations: sockets in one seating zone, laptops weekdays only, calls outside, meal service exclusions, minimum spend. A visit at 10am does not justify “quiet all day”.
5. Have a second editor review positive laptop policy, access claims and directions target. For step-free entry, inspect the entire approach/entrance route; do not describe full wheelchair accessibility from that field alone.
6. Publish only approved records, rebuild static site and verify links. Set recheck deadline. Run a daily freshness/build job in a future production workflow; the starter includes none.
7. When credible contradictory evidence arrives, mark Conflicting immediately, suppress positive matching, review both sources, resolve with new evidence and retain a private audit trail.
8. When evidence expires, render Needs recheck automatically. Reverify with a fresh source/date; never update a timestamp without a new check.

Proposed production extension: add `modeEvidence[]` with mode, reason, editorRef, observedAt; media rights fields (sourceUrl, rightsHolder, license, approvalAt); structured price ranges (currency AED, unit, min/max, source/date); multiple evidence sources and private audit log. The starter's single source string is intentionally lightweight and is not a production evidence management system.

## Optional relational mapping
- places: id PK, slug unique, name, category, neighbourhood, address, lat/lng, status draft/published/archived, updated_at.
- amenity_observations: id PK, place_id FK, amenity_key, value, evidence_state, observed_at, source_id, note, editor_id. Keep history, derive latest approved effective observation.
- sources: id PK, method, URL/private reference, captured_at, approved_by.
- place_modes: place_id, mode, reason, observed_at, editor_id.
- media: id, place_id, path, alt, source_url, rights_holder, license, approved_at.
Saved places remain client-only in MVP; no users table is needed.

## Place inventory
53 places from the owner's Notion database “WFH in Dubai” (collection dbf937f7…), imported 13 Nov 2026 by a one-off converter. Mapping:
- **Name, website, menu link, Google Maps link** are copied. A plain-text “Directions” value becomes `locationNote`.
- **Tags** (Cafe, Co-working, Restaurant, Bar) become `tags`, and the first tag becomes `category`. Untagged places show “Type not added”.
- **Speed (Mbps)** becomes `wifiSpeed`, dated to when the entry was added. **Password** becomes `wifiAccess`: “No password” is open, “Sign up” is sign-up, “Ask server” is a password from staff with none listed, and any other value is the guest password itself (`wifiAccess.password`, 13 places). It's shown on cards and the place page with a Copy button and the month it was listed.
- **Sockets** (⚡ count, 1–5) become `sockets` and Reported power evidence. **Noise level** becomes `noise` and Reported calls evidence (loud is a reported “no”). **Entry type** becomes `entry`. **Visited** becomes `visited` and source “Elsewhere visit”; otherwise the source is “Elsewhere list”.
- **Area** is set only where the list names it (title, directions, notes or website): 24 of 53. Everything else reads “Area not added”.
- **Laptop policy, step-free access and hours** are not in the list, so they stay unknown. Work modes are derived from noise and co-working tags as suggestions.
- **Photos:** temporary stock photos (scene-1 to scene-8) are assigned by type in rotation. Alt text and credit say “not this venue”, and the place page captions each one.

## Wi-Fi details and usual hours
- **Speed** is a snapshot from one test, shown with its tester and date and a plain tier: 50+ Mbps “Plenty for video calls”, 20+ “Good for video calls”, 5+ “Fine for email and browsing”, otherwise “Slow for most work”. A speed never upgrades the Wi-Fi evidence and does not count towards the Verified Wi-Fi filter.
- **Access** says how to get on (no password, password from staff, sign-up page). Publishing passwords is out of scope: they change, and venues may not want them shared. The report form asks visitors not to include them, and the payload has no password field.
- **Hours** are usual hours as checked, with a source and date. The UI says “Usually 8 am – 5 pm today” or “Usually closed today”, with today worked out in Dubai time when the page is read, and never “open now”. The visit panel adds that public holidays and Ramadan hours may differ, and still tells visitors to check with the venue.

## Parking and pets (added Nov 2026)
Suggested by visitors. Both are separate dated records beside the amenities, like Wi-Fi access, and start as `unknown` for every place: the owner's Notion list has no parking or pet information, and nothing is inferred from a venue's type or location.
- `parking`: `value` is `street`, `carpark` (mall or building), `valet`, `none` or `unknown`; `cost` is `free`, `paid` or `unknown`, and stays `unknown` unless there is parking to pay for. Prices are deliberately not stored: they change too often to keep accurate.
- `pets`: `value` is `inside` (welcome inside), `outdoor` (outdoor seating only), `no` or `unknown`. Policies often differ between inside and the terrace, so there is no plain yes.
- Any known value needs a `source` and `checkedAt`. Place pages show "Not added yet" for unknown, otherwise the answer with "Reported <month year> · <source>"; pets add "Policies change, so check with staff first."
- Visitors report both through Submit a place; reports land in the Sheet as Pending and reach the list only through the owner's import. There is no parking or pet filter yet: add one once enough places have answers.

## Visitor reports added to the list (26 Nov 2026)
Two reports from the Submit a place Sheet were reviewed by the owner and added as new places: **Café De Paris** (Business Bay; Google's listing name "Café De Paris - Best Shisha in Business Bay" was shortened, and the area taken from Google's address rather than the suggested Downtown Dubai) and **Counter Culture Café** (Dubai Marina).
- Each answered question becomes Reported evidence with source "Visitor report" and the report's timestamp; "not sure" answers stay unknown. `visited` stays false: the report isn't an Elsewhere visit.
- Only the Google place ID is stored (in `src/data/google-places.json`, confirmed 26 Nov 2026); Google's address and coordinates are not copied.
- `entry` gains a third value, `buy` (expected to buy something to sit and work), alongside `free` and `paid`; search data only states free entry for `free`. Counter Culture Café's price note records the reported "unlimited tea and coffee for 30 AED".
- Not added: Counter Culture Café's website (the Sheet shows a truncated Instagram link) and its guest Wi-Fi password (none was given).

## Submissions added to the list (27 Nov 2026)
Thirteen more rows from the Submit a place Sheet were marked Published by the owner and added (68 places in all). None is marked visited by Elsewhere, and nothing is Verified.

**Visitor reports:** **Splendour Fields** (JLT; Google's name "Splendour Fields - The Park JLT" shortened, "The Park" kept as the location note) and **Single Fin Cafe** (Umm Suqeim; "Dubai" dropped from the name, and the reported "Umm Suqeim 2" grouped as Umm Suqeim).
- Same mapping as 26 Nov: answers become Reported evidence with source "Visitor report" and the report's timestamp; sockets 1–5 use the Notion wording; parking, pets and entry ("buy") are copied as answered.
- These are the first places with usual weekly `hours`, taken from the report's hours, sourced and dated like the rest. The place page now says "Reported <date> · <source>" under hours instead of "Checked".
- Google place IDs are stored in `src/data/google-places.json` (confirmed 27 Nov 2026). Google's address and coordinates are not copied. The reporter's contact email is not published.

**Owner entries from a community recommendation:** BookHero, Artisan Bakers (Umm Suqeim); RAW Coffee Company, KAVE, Cassette (Al Quoz); DRVN by Porsche (Bluewater Island, the list's existing spelling, so it groups with Coffee Club); Little Neighborhood (Palm Jumeirah); Culture Deli (Al Wasl); Cars Café, Kana Café (Motor City). And one Instagram find: Thirtyfour at Clubist (Dubai Marina).
- The owner's Sheet notes say the details came from desk research and still need checking. So every answer is Reported with source "Community recommendation" (or "Instagram"), dated 27 Nov 2026 (the day they were entered), and "not sure" stays unknown.
- The addresses are kept as `locationNote` (shown under Area, used in the labelled Google Maps search), not as `address`: they aren't validated, so directions stay a search by name.
- Hours are copied only where they were unambiguous. DRVN's "until 1 am at weekends" and Cassette's "another listing says 7 pm" are noted beside the hours. Hours are left out for KAVE (Monday unknown), Artisan Bakers (conflicting) and Thirtyfour at Clubist (none given).
- Short summaries restate the Sheet notes (seating, shisha, members' club access). Not copied: phone numbers and emails (no field), the name of the person who recommended them, and parking or pet hints that appear only in the notes, not in the parking/pets answers (KAVE, DRVN, Little Neighborhood, Cars Café, Artisan Bakers, Kana Café, Cassette, Clubist).

## Notion places hidden (27 Nov 2026)
At the owner's request the 53 places imported from the Notion list are no longer listed. The site now shows the 15 places from the Submit a place Sheet.
- They are parked unchanged in `src/data/hidden-places.json`. Their confirmed Google place IDs moved there too (`googlePlaceId`, `googlePlaceConfirmedAt`, `googleName`), so `src/data/google-places.json` only covers listed places. That file is bundled to the browser and is the `/api/places` allowlist.
- Nothing under `src/` imports the hidden file (a unit test checks this), so no hidden name, Wi-Fi password or place ID reaches the build. To list a place again, move its entry back into `places.json` and its Google match back into `google-places.json`. Don't re-run `scripts/notion-to-places.py` over `places.json`.
- Their old URLs (`/places/<slug>/`, area pages like `/dubai/jlt/`, and the four collection pages) now return the 404 page. Browsers drop saved IDs that are no longer listed (`parseSaved`).
- Work modes for the three moderate-noise visitor reports (Counter Culture Café, Splendour Fields, Single Fin Cafe) follow the import's rule: moderate noise suggests Casual and Meetings. Focus and Together have no places yet, and Discover says "None yet".
- Area and collection pages still need 3 and 5 places: only Al Quoz and Umm Suqeim have area pages, and no collection is published. Discover hides an empty guide column. About is counted from the data. Its sources card now shows visitor reports and recommendations, and the Visited term only appears when a place is visited.

## Owner estimates for Wi-Fi speed and noise (7 Dec 2026)

None of the 15 listed places has a speed test, and 12 have no noise report. At the owner's request, each place now carries an `estimate` (src/lib/schema.ts): Wi-Fi 30–60 Mbps for all 15, and Moderate noise for the 12 without a reported level. The owner plans to replace them after visiting each place.

- Estimates are not evidence. Cards, place pages, the Saved comparison and area tables label them "est." or "estimate"; a place page with an estimate says so under its key facts, and About explains the term.
- They never pass the Fast Wi-Fi or Okay-for-calls filters, never set work modes, never qualify a place for a guide or indexing, and never appear in titles, descriptions, FAQ answers or JSON-LD (tests/discovery.test.ts).
- A tested speed or reported noise level replaces the estimate: the schema rejects a place with both.
