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
