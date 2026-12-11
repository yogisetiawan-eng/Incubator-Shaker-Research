# Project context for AI assistants

Read this before helping with this repository. It is the short, current summary of the design journal: https://yogisetiawan-eng.github.io/Incubator-Shaker-Research/ (the journal wins if the two disagree).

## Goal
Add 19 mm orbital shaking for 3D organoid culture to an existing automated CO2 incubator (INC V6), with shake/static switchable per hotel, plates clamped while shaking, and the fewest parts and motors.

## Fixed constraints (confirmed)
- Chamber tub and footprint stay exactly V6: 618 × 700 × 818 mm outside. Usable width 566 mm (duct on one wall). No space under the floor.
- Storage and hotels may be redesigned. The V6 ceiling robot (Y / rotate / Z / spatula) and its program stay.
- 2 static manual caddies (2 × 10 slots) stay for manual load/unload, and the V6 auto load port stays for transfer to other instruments.
- Capacity: **144 shaking plates (9 hotels × 16 slots at 34.5 mm) + 20 caddy slots**.

## Requirements (status)
| Requirement | Value | Status |
|---|---|---|
| Environment | 37 °C ±0.2, 5 % CO2, ≥ 90 %RH, H2O2 decontamination | Source / assumed |
| Motion | Orbital, 19 mm diameter, plate translates without rotating | Source (protocols) |
| Speed | 30–150 rpm ±1, 3–5 s ramp, one speed per row | Assumed (issue #4) |
| Shaking duty | ≈ 95 %; rows pause seconds per robot move, ~10 s per park/unpark | Assumed (issue #2) |
| Labware | SBS plates ≤ 22 mm tall, ≤ 3 mL per well, ≤ 0.15 kg | Assumed (issue #5) |
| Vibration, noise, cost | Not defined | Open (issue #8) |

## Decisions made
1. **Concept A1** (11 Dec 2026): one sealed motor and AT5 belt per row (2 rows, run 180° apart); a 3-crank stage (e = 9.5 mm) under each 92 mm sheet-metal hotel at the V6 105 mm pitch; neighbour gap 3.5 mm at full orbit; crank stack fits under the first plate, so no slot is lost.
2. **Robot rule:** at HOME every hotel stands at its V6 position. Both rows ramp down and hold at HOME whenever the robot moves; the robot runs its normal V6 moves and idles mid-aisle at heading 90° while rows shake.
3. **Per-hotel park:** a fixed plunger in the plinth, pressed by the robot carriage (Z 624, +20 mm Z stroke is the only robot change). Push-push latch (Sugatsune NS2) holds 4.6 mm; a lever lifts a THK LF6X ball-spline nut off a Ø2 dowel in the pulley (clutch out) and raises a Misumi D8 cone pin into the hotel base. A reed switch confirms SHAKE/PARK. One open nut hole means re-engagement only at the HOME angle (in phase). Park states are mechanical and survive power loss.
4. **Rejected:** A2 row table, B2 carousel (only 133 + 20 in a detailed model, belts do not fit, play/balance/service problems), A3 zoned rows, A4 motor per hotel. See the journal section 6.

## Open questions
Issues #1–#9: https://github.com/yogisetiawan-eng/Incubator-Shaker-Research/issues?q=label%3Aopen-question

## Rules for any proposal
- **Real parts only:** every bought part must exist in a catalog, with maker, part number and catalog dimensions, and a link to the source. Say when a value is unverified.
- **Check against the constraints:** 144 + 20 capacity, the V6 tub, 19 mm orbit, robot program unchanged. Give numbers (clearances, forces, margins) and where they come from.
- **No confidential information:** this repository is public. Do not add internal part numbers, client company names, file paths, CAD file names or drawings not cleared for publication.
- **How changes land:** open an issue (Idea, Question or Decision template) or a small pull request. The journal owner merges agreed changes into the journal source; do not rewrite `index.html` wholesale, it is generated.
- Keep answers short, factual and in plain language.
