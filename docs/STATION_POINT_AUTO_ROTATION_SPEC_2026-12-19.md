# Protocol Sakha — Station & Point Allocation Specification
Date: 2026-12-19
Base: release-signed-2026-12-16
Safety: implementation work must remain on this branch; do not modify main or the snapshot branch.

## Required workflow
1. Select any police station (same flow for all stations).
2. Show that station's configured routes.
3. Select a route and show its configured points.
4. Configure point-wise rank requirements once (PI, PSI, ASI, HC, PC); save as defaults. Allow later edits without requiring re-entry.
5. On each duty date, select the eligible staff pool/rank counts for the station.
6. Show the station-level selected staff list and PDF/photo output as currently supported.
7. Provide a separate explicit button: "પોઈન્ટ ઉપર ફાળવણી". Do not push staff to points merely by entering counts or saving station demand.
8. When the button is pressed, allocate the already selected station staff to the route points using saved point/rank requirements; display the point-wise names and export that final arrangement to PDF/photo.
9. If point allocation is not requested, preserve the existing station-level allocation and export workflow.

## Rotation rules (all police stations)
- Keep a persistent duty history by employee, date, police station, route, point, and rank.
- Primary fairness constraint: avoid assigning the same employee to the same police station on a subsequent allocation when eligible alternatives exist. A different point within the same station does NOT count as a fresh station rotation.
- Also balance route and point history as secondary fairness criteria.
- Rank eligibility must be respected; never assign an employee to a post they do not hold.
- Never assign one employee to two simultaneous points/slots for the same duty period.
- Consider availability/leave, manual locks/pins, paired duty, reserve priority and previous manual overrides.
- Optimize fairness across the whole allocation batch, not greedily point by point.
- If the hard station-repeat avoidance cannot be satisfied due to insufficient eligible staff, show a clear shortage/conflict report and require admin override; do not silently violate the rule.
- Admin override must record who changed what, when, and the reason; history remains auditable.

## Data and safety requirements
- Preserve existing UI, colors, logo, station-level workflow, records, and exports.
- Keep point requirements as reusable defaults per station+route+point+rank.
- Separate configuration from daily allocation records.
- Use a transaction/atomic save so partial allocation cannot leave duplicate or missing assignments.
- Add tests for repeat-station avoidance across all stations, rank matching, shortage handling, reserve priority, point defaults/editing, optional point allocation, no duplicate staff, and export consistency.
- Do not claim feature completion until implementation, tests, Android/Windows builds, and on-device/desktop verification pass.

## Same-day multiple duty rounds and cross-station movement (added 2026-12-19)

The allocation model must support multiple sequential duty rounds on the same calendar date (normally 1–3, with no hard-coded limit). A duty round is a separately saved operational session with a unique round/session ID, start/end or sequence order, and its own station/route/point assignments. Do not overwrite the earlier round when creating a later round.

Examples that must work:
- Round 1: employees assigned at Infocity can be moved to Adalaj, while employees assigned at Adalaj can be moved to Infocity.
- CM/VVIP outbound and return movement: after the first deployment at Infocity, a later return route via Adalaj can allocate the Infocity group to Adalaj in the next round, subject to availability and rank requirements.
- A subsequent round can reverse or otherwise change station groups again if operational needs require it.

Rules:
1. Enforce one-person/one-place only within the same active/concurrent round. A person assigned in a completed earlier round may be assigned again in a later sequential round on the same date.
2. Keep each round's immutable assignment history and audit timestamp; editing a past round must be explicit and audited. Never silently replace or erase earlier-round records.
3. Rotation scoring must include station history across all earlier rounds, including same-day rounds. Prefer moving staff to a different station from their most recent completed assignment; avoid assigning the same person to the same station again when eligible alternatives exist. A same-station repeat is permitted only when staffing/rank/availability constraints require it and must be shown as a conflict/override.
4. Route/point history remains a secondary fairness signal. Same route/point return-journey continuity may be retained only when the operational setting explicitly requests continuity; it must not block a new round's cross-station movement.
5. Each round independently respects rank, leave/unavailability, fixed-station pins, paired/jodi constraints, reserve priority, manual overrides and staffing shortages. A pin is a restriction only if the admin has explicitly enabled it.
6. UI flow: create/select a duty round (e.g. પ્રથમ ડ્યુટી / પરત ડ્યુટી / ત્રીજી ડ્યુટી), then allocate station-wise; point allocation remains a separate optional action. Existing station-wise workflow and exports must continue to work when no point allocation is requested.
7. Reports and PDF/photo exports must clearly identify the round and show its station/route/point allocation without mixing names from different rounds.
8. Persist session IDs with assignments and migrate legacy date-only records conservatively. Do not auto-convert old assignments into multiple rounds or discard them; preserve legacy data and provide a safe migration/backup path.

Acceptance tests:
- Create two and three rounds on one date; earlier round records remain visible and unchanged.
- Move Infocity staff to Adalaj and Adalaj staff to Infocity in round 1; allocate an Infocity-to-Adalaj CM return deployment in round 2.
- Same employee cannot appear at two simultaneous points in one round, but can appear in a later sequential round.
- Cross-round station rotation is preferred; if impossible, show the exact shortage/repeat conflict and require an audited admin override.
- Reload/reopen and export each round; round identity and historical assignments remain correct.
