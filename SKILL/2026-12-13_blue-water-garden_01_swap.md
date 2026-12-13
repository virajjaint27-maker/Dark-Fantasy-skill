---
reavm_swap: 1.0
from_card: 2026-12-13_blue-water-garden_01
your_subject: "unspecified — no description or reference image supplied"
---

# SWAP PLAN — transfer a subject into the blue-water sequence

Operation: `TRANSFER`; preserve the environment and sequence; replace only the cast if present.

## LOCKED — stage, do not touch
| field | value | why it's load-bearing |
|---|---|---|
| light.key | blue water feature as dominant luminous mass; local spill on stone and basin | keeps the blue source spatially grounded |
| light.ratio | near-black enclosure against saturated water; no broad fill | preserves focal hierarchy |
| tone.* | key p50 0.187, p95 0.583, p99 0.788; black 0.001 | retains dark enclosure while allowing a bright basin |
| colour.* | key R:B 0.045; blue palette dominates | warm or neutral water changes the identity |
| camera.* | portrait 268:477; centred water axis; sequence of wide/medium/close/very wide/return | preserves visual progression |
| atmosphere.* | rippled water, pinprick reflections, dark foliage/stone | prevents a flat, dry-looking stage |

## REPLACE — cast
| field | was | becomes |
|---|---|---|
| foreground subject | no clear foreground person in key frame | your subject, if intended; description/reference not supplied |
| water / garden / hall | blue fountain, basin, foliage, stone hall | keep as stage; do not replace with the subject |

## HIDDEN STAGE — re-derive all four
1. **shadow** — no distinct cast shadow measurable in key frame; if the subject enters, derive direction and softness from local blue spill — [GUESS].
2. **reflection** — basin is visibly reflective; place a broken, rippled colour return under the subject, not a sharp mirror-double — [INFERRED].
3. **silhouette_edge** — blue separation should face the water source; exact body-side rim depends on blocking — [GUESS].
4. **occupancy** — key water column is centred and large; keep a new subject from obscuring its full axis unless the chosen shot specifically permits it — [INFERRED].

Motion notes — [GUESS] pending a supplied subject and intended blocking:
- **gait/speed:** no character movement to copy; derive crossing time from the selected shot duration.
- **silhouette rhythm:** match a consistent contour across the garden, close-water and hall views.
- **interaction:** feet disturb basin/ground reflections only when physically on that surface; do not ripple distant water without contact.
- **mass:** settle weight at foot contact; keep scale and ground contact consistent across cuts.

## RELIGHT BRIEF
Key: blue water feature, position per shot; local spill only, no invented warm key. Rim: blue edge facing the water. Bounce: broken blue return from wet ground/basin. Placement and eyeline depend on the missing subject reference and shot blocking — [GUESS]. Keep the subject below water highlights and within the dark-to-mid range rather than painting the whole silhouette cyan — [INFERRED].

## WATCH OUT
- Do not equalize exposure across all shots: the fountain close-up and hall insert are measured brighter than the garden views.
- Do not turn rippled water into a smooth mirror or erase its broken blue points.
- Do not place a large subject over the centred water axis in every shot; the sequence's focal element must remain visible.

## SERIES PASSES

Source: 15-second vertical Reel; 15 frames sampled at 1 fps, native 536×954. Scene-change detection and visual review support five shots; cut boundaries are approximate.

| # | in–out | size | camera | subject / action |
|---|---|---|---|---|
| 1 | 0.00–2.83 | wide, full environment | slow push [INFERRED] | dark garden, blue fountain |
| 2 | 2.83–5.83 | medium | slow track [INFERRED] | benches and wet garden, fountain beyond |
| 3 | 5.83–8.80 | close | static [INFERRED] | water column and bright basin |
| 4 | 8.80–11.77 | extreme wide | slow tilt down [INFERRED] | blue-lit hall; fountain at distance |
| 5 | 11.77–15.00 | wide, full environment | slow pull out [INFERRED] | garden returns |

- **Rhythm:** 5 shots, 15s total, average 3.0s; four hard cuts, approximate. The return shot repeats the garden setting — [SEEN]/[INFERRED].
- **Continuity:** preserve dark enclosure, blue water source and wet reflections; measured p50 varies 0.009–0.187, warmth R:B 0.044–0.521, so do not force a single exposure on the hall and close insert.
- **Sound:** audio stream exists but was not audibly assessed; ambience and music remain unspecified — [GUESS].

## VERIFY
Render the selected subject into the sequence and bring back the result. Compare against the relevant native frame(s), not the upscaled extraction. Use `/home/user/REAVM-/scripts/compare.py <render.png> --source /home/user/reavm_work/ig_reel/native/n_007.png` for the close-water key, then patch the card where measured colour, luminance, occupancy or reflection drifted. Cards get patched, never replaced.

## OPEN
- Subject description/reference image and blocking are missing; shadow, silhouette edge, scale and eyeline are not final instructions.
- Camera motion and exact cut points are estimates from 1 fps sampling; source is 30 fps and compressed.
- Audio is present in the file, but was not audibly inspected; do not infer a soundtrack from the imagery.
