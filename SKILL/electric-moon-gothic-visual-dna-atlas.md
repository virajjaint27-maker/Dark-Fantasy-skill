# Electric Moon Gothic — Visual DNA Atlas

> **Role:** This atlas converts the repository's reference images into a reusable visual language. Use it with `dark-fantasy-closed-loop-director.md` whenever the user asks for their own idea to feel native to this world.
>
> **Non-negotiable:** The atlas supplies *how the world looks and feels*. The user supplies *what happens in it*. Never let a reference motif overwrite the user's character, setting, story, or composition lock.

This is not an artist-imitation prompt library and not a claim that every reference is identical. It is an explicit record of recurring visual decisions visible across the supplied set. The descriptions below are `[INFERRED]` visual guidance unless labelled otherwise. Filenames identify the source material that supports each module. In the tables, a number such as `37` means the image whose filename begins with that stable prefix—for example `37-knight-seated-by-waterfall.png`; the two `OZAVRY-*` filenames are written in full.

---

## 1. Activate the right visual modules, never all of them

The reference collection contains a coherent core and several deliberate side modes. A successful image selects a small number of compatible modules instead of putting every motif—moon face, red door, giant tree, cathedral, knight, waterfall, and stars—into one crowded frame.

### 1.1 Core modules

| Code | Visual module | What it contributes | Strong references |
|---|---|---|---|
| `NOCTURNE_BLUE` | cobalt darkness | near-black/navy mass; electric-blue sky, portal, cave, moon, or water as the dominant illumination | `04`, `06`, `13`, `20`, `31`, `33`, `36`, `37`, `38` |
| `RITUAL_CRIMSON` | sacred red punctuation | one small red/moon/door/eye/candle/cloth event that punctures the blue-dark field | `02`, `07`, `09`, `16`, `18`, `22`, `26`, `27`, `29`, `35` |
| `WET_RELIC` | tactile wet material | blackened armor, saturated moss, rain-dark stone, and broken water reflections | `06`, `11`, `12`, `25`, `34`, `37`, `38` |
| `THRESHOLD` | passage and invitation | cave mouth, tree tunnel, bridge, stair, arch, door, or valley that pulls the eye to a far point | `02`, `04`, `06`, `18`, `29`, `33`, `34`, `36` |
| `MONUMENTAL_WITNESS` | scale and solitude | a small lone figure witnessing a far larger natural, architectural, or cosmic presence | `04`, `09`, `16`, `17`, `19`, `25`, `29`, `32`, `37` |
| `ANIMATED_WORLD` | living geology and flora | faces in moons, bark, rock, or sky; giant hands; impossible trees; landscape as a being | `01`, `08`, `13`, `15`, `17`, `21`, `23`, `24`, `25`, `31`, `35` |
| `SACRED_RUIN` | gothic age and ceremony | black arches, old stone, flooded floors, thrones, candles, cathedral or ritual-space geometry | `06`, `07`, `09`, `18`, `26`, `27`, `29`, `32` |
| `SILENT_RITUAL` | story cadence | stillness, vigil, encounter, offering, watching, music, or pilgrimage instead of a crowded battle | `05`, `07`, `11`, `16`, `17`, `19`, `26`, `27`, `30`, `37` |

### 1.2 Deliberate alternate modes

These are useful when selected; they must never appear by accident in an otherwise core Electric Moon Gothic render.

| Mode | Use only when the user selects it | References | Default conflict |
|---|---|---|---|
| `VERDANT_RELIC` | enchanted sun-through-leaves, gold water, green valley, heroic warmth | `11`, `12`, `23`, `34` | conflicts with near-black nocturne dominance |
| `MAGENTA_REVERIE` | pink/magenta canopy, violet cosmic sky, dreamlike spectral glow | `05`, `18`, `OZAVRY-01`, `OZAVRY-02` | can weaken the disciplined blue/crimson hierarchy if overused |
| `PSYCHEDELIC_FRACTURE` | intentional checkerboard, vortex, exaggerated impossible perspective | `10` | conflicts with grounded wet-material cinematic realism |
| `LOW_POLY_FABLE` | deliberately simplified game-like creature/world styling | `14` | conflicts with tactile armor, stone, and cinematic surface detail |
| `COSMIC_HORROR` | moon/stone face, starfield, ember or orange eyes, alien scale | `01`, `15`, `21`, `24`, `35` | must remain a single focal event, not visual noise |

### 1.3 Module-selection rule

For a default still, choose:
- **one** primary environment module: `THRESHOLD`, `SACRED_RUIN`, `WET_RELIC`, or `ANIMATED_WORLD`;
- **one** story module: `MONUMENTAL_WITNESS` or `SILENT_RITUAL`;
- **one** lighting module: `NOCTURNE_BLUE`, optionally plus `RITUAL_CRIMSON`;
- **zero or one** alternate mode only when the user explicitly requests it.

If more than four modules are active, simplify before rendering. Density is not fidelity.

---

## 2. The visual hierarchy

### 2.1 Value architecture

The style works because darkness is structural, not because the entire image is simply underexposed.

**Default render directive `[INFERRED]`:**
1. Build a near-black/navy enclosure around the image edges and behind the focal event.
2. Place one unmistakable luminous blue mass or source: water, moon, portal, cave opening, celestial field, or distant atmospheric beam.
3. Let that source create a physically plausible localized spill, rim, and/or broken reflection.
4. Add one restrained warm/crimson event only when the scene needs a counterpoint.
5. Keep skin, armor, stone, and foliage readable at the focal plane without lifting the whole image into flat grey.

**Reject these drifts:**
- flat global blue wash with no source;
- daylight exposure with blue decoration added afterward;
- several equal-brightness glows competing for attention;
- completely crushed foreground with no usable silhouette;
- red filling the entire frame when it should act as a signal.

### 2.2 Colour roles

| Colour family | Narrative role | Correct use | Wrong use |
|---|---|---|---|
| Electric cobalt / ultramarine | supernatural key, distance, water, moon, portal, revelation | a dominant source with local blue return on surfaces | a random cyan filter over every object |
| Black / blue-black / charcoal | age, enclosure, mystery, weight | outer frame, cave depth, armor voids, blocked foliage | featureless black that erases the story |
| Crimson / ember red | ritual alarm, sacred object, danger, chosen focal punctuation | one moon, door, object, small cloth element, eyes, candle family | large unmotivated red sky, red fog, and red armor all at once |
| Magenta / violet | dream-state, celestial haze, altered reality | controlled cloud, canopy, wing, distant sky event | replacing the core contrast system without selecting `MAGENTA_REVERIE` |
| Moss green / dark teal | living material and moisture | low/mid-value supporting texture around water or stone | cheerful broad spring landscape unless `VERDANT_RELIC` is active |
| Gold / orange | rare warmth, sacred contrast, sun-through-leaves, ember response | tiny reflection, object, forest shaft in an alternate mode | generic fantasy sunset grade |

### 2.3 Accent budget

Treat colour accents as a budget, not a list of decorations:
- In core nocturne scenes, blue is the **main luminous family**.
- Red is normally the **single secondary emissive family**.
- Magenta is either an atmospheric modifier **or** a subject event, not both by default.
- Green is material/substrate, not a competing light source.
- If the user locks a red environment or a gold forest, record the exception in the Render Contract and do not force the default hierarchy.

---

## 3. Spatial grammar: how the images are staged

### 3.1 One impossible anchor

Each reference uses a memorable, simple anchor: an enormous moon face, a red door, a waterfall, a giant hand, a tree face, a cage, a throne, a bridge, a crown, or a single strange object. The anchor is more important than a long list of fantasy nouns.

**Prompt test:** if the scene cannot be described in one visual sentence, it needs simplification.

### 3.2 Three-plane depth pattern

Use this pattern unless the user's photo/composition overrides it:

| Plane | Job | Typical treatment |
|---|---|---|
| Foreground | create entry and scale | near-black root, rock, armor edge, wet bank, branch, or shadow silhouette |
| Middle | carry the human/character action | lone figure, ritual grouping, bridge, basin, path, stone platform |
| Far | hold the impossible anchor and dominant light | moon, waterfall, portal, giant face, castle, blue cave opening, distant throne |

The foreground should frame, not block, the important subject. The far plane should feel larger than the character's ordinary world.

### 3.3 Path and threshold grammar

Where compatible with the user’s idea, use one directional device:
- a winding wet path to a red door;
- shallow water or reflection line toward a cave/arch;
- bridge-to-castle/portal trajectory;
- stairs ascending into blue light;
- trees or roots forming a tunnel;
- a canyon that narrows around a lone witness.

Do not add every device at once. A single clear visual route gives the image its cinematic pull.

### 3.4 Figure scale and stance

Default character staging:
- full body or an intentional partial silhouette;
- lower third, side third, or centred only when symmetry is the concept;
- readable contact with stone/water/ground;
- posture of witness, guardian, explorer, musician, ritual participant, or exhausted survivor;
- avoid fashion-pose body language and action-poster exaggeration unless the user asks for combat.

A character must not accidentally obscure the world anchor. If the user wants their character to dominate, move the anchor into the background rather than removing it.

---

## 4. Material and light behaviour

### 4.1 Wet relic materials

| Surface | Required response | Common failure | Repair language |
|---|---|---|---|
| Black armor | sparse, hard cobalt edges; dark core; dents/age; blue or red reflections only where sources justify them | flat grey, chrome, plastic, or uniformly cyan armor | “wet blackened metal, selectively rim-lit, near-black shadow core, localized blue reflection” |
| Stone | uneven dampness, moss at seams, broad low-gloss planes, sharply caught edges near light | clean game-asset masonry or dry beige rock | “rain-dark ancient stone, irregular wet sheen, moss in fissures, blue spill only on source-facing facets” |
| Water | broken, rippled, source-coloured reflection; disturbed at contact points | smooth mirror or blue glow with no reflected source | “rippled dark water with fragmented cobalt and crimson returns, physically tied to visible light source” |
| Roots / bark | twisted silhouette, low-saturation organic detail, moss or tiny light points | clean ornamental fantasy tree | “ancient gnarled root architecture, damp bark, deep shadow mass, sparse blue fireflies” |
| Mist / bloom | depth separation around bright source; restrained halo; foreground remains dimensional | full-frame fog or blown-out neon | “thin local blue mist and controlled bloom hugging the luminous source” |

### 4.2 Source-first lighting

For every generated image, answer these questions before accepting it:
1. What is the dominant light source in the world?
2. Which side of the subject receives its rim or key light?
3. Where is the light visible on wet ground, water, metal, stone, or fog?
4. What object casts or receives contact shadow?
5. Is the crimson/magenta event a real source, a reflective response, or an unlit object?

If the candidate cannot answer those questions visually, classify it as `LIGHT_DIRECTION` or `PHYSICAL_INTEGRATION` failure and repair it.

### 4.3 Bloom, grain, and focus

The references have a soft, high-contrast, mobile-cinematic treatment. That does **not** mean blur everything.
- Keep the focal object and silhouette geometry legible.
- Let bloom belong to high-energy light sources, wet highlights, and star/firefly points.
- Use haze to separate depth, not hide missing detail.
- Use subtle chromatic instability only as a finishing accent, never as a substitute for composition.

---

## 5. Story logic: the world must mean something

The strongest references feel like a single moment from a larger myth. Use one active relationship:

| Relationship | Examples of user's own idea translated into the world |
|---|---|
| Witness ↔ Monument | their character confronts a giant tree, moon face, stone hand, or castle |
| Guardian ↔ Threshold | their character protects or crosses a cave, bridge, door, or blue-lit stair |
| Pilgrim ↔ Relic | their character carries, finds, plays, offers, or studies one charged object |
| Mourner ↔ Ruin | their character pauses beside a flooded cathedral, fallen knight, or empty throne |
| Hunter ↔ Presence | their character senses a vast creature/face without turning the image into generic combat |

The assistant may create atmosphere and supporting detail, but must not invent a major new story event, named lore, enemy, or relationship that conflicts with the user's concept.

---

## 6. Approval-gated learning from the user's own work

The skill becomes more accurate over time only if it distinguishes approved output from rejected output.

### 6.1 Keeper protocol

After every render the user explicitly approves, capture a **Keeper Record**. Never turn an unapproved candidate into a house rule.

```yaml
keeper_record:
  id: user-world-[unique-id]
  source: user-supplied photo | user-approved generation
  status: approved
  authority: identity | wardrobe | environment | composition | lighting | full-look
  locks:
    character: [facts that must persist]
    environment: [facts that must persist]
    visual: [facts that must persist]
  reference_roles: [filenames and their contribution]
  do_not_change: [user-stated prohibitions]
  note: [why the user approved it]
```

### 6.2 Rejection memory

When the user rejects a result, retain only the named failure—not the failed visual as a new target.

```yaml
rejection_record:
  candidate_id: [version]
  failure_type: IDENTITY | COMPOSITION | LIGHT_DIRECTION | PALETTE_OR_VALUE | MATERIAL_RESPONSE | ATMOSPHERE | CONTINUITY | TECHNICAL_ARTIFACT
  observed_failure: [specific, visual, testable]
  next_repair: [minimal correction]
  never_promote_to_keeper: true
```

### 6.3 User-world memory rules

- A supplied personal photo is a scene/identity authority only for the scope the user grants.
- An approved master keyframe becomes the preferred character/world reference for later shots.
- Do not blend two different user characters, worlds, wardrobes, or locations unless the user explicitly requests a crossover.
- Do not make one approved lighting choice mandatory for every future story; store it by world/scene role.
- When a new user reference conflicts with a Keeper Record, ask which source is canonical instead of averaging them.

### 6.4 Veyrûne canon cast integration

If the user names **Viraj**, Nara, Ioren, Morrow, Elion, Sable, King Veska, Sarr-Kael, or the Stone Choir, load `viraj-cobalt-oath-character-bible.md` before compiling the prompt. Copy the named character's Continuity Locks and signature prop/hand rules into the Render Contract. The bible’s character and location facts are user-approved world canon—not optional style suggestions.

If the user wants Viraj to resemble them personally, their supplied portrait controls facial likeness. Keep the fictional knight’s costume, silhouette, right-hand oathblade rule, and world role unless the user explicitly changes canon. Do not infer the user’s real appearance from their name.

---

## 7. Exactness escalation ladder

Use the strongest control the task needs. Do not promise exactness at a lower control level than the task requires.

| Need | Minimum evidence/control | Correct claim |
|---|---|---|
| “Give my idea this mood” | written idea + selected visual modules | style-guided original result |
| “Keep my character recognizable” | multiple character views / direct image reference / Keeper Record | identity-conditioned result |
| “Keep my composition and environment” | target photo + image/depth/edge/pose conditioning where available | faithful scene transfer |
| “Make a consistent video” | verified master frame + shot ledger + per-shot continuity review | continuity-controlled sequence |
| “Make it exactly pixel-identical” | original image editing/compositing workflow, not a fresh generative render | direct edit, not claimed as a new exact generation |

If the user has only a written idea, the skill should create a polished original scene. If the user supplies a photograph, it can pursue high scene fidelity. Do not blur these promises.

---

## 8. Pre-render visual regression checklist

Before a candidate is accepted, the assistant must answer all relevant checks.

### Core Electric Moon Gothic
- [ ] A single primary focal anchor exists and is readable at thumbnail size.
- [ ] The near-black/navy enclosure is structural, not accidental underexposure.
- [ ] A visible cobalt source explains blue spill, reflections, and rims.
- [ ] Crimson/magenta is restrained and narratively placed, or intentionally absent.
- [ ] Materials look damp, aged, heavy, and locally illuminated.
- [ ] The scene has a clear foreground/middle/far depth relationship.
- [ ] The character has ground contact and does not block the anchor without intent.
- [ ] The tone is eerie, sacred, lonely, or monumental—not generic action-poster fantasy.
- [ ] There is no text, UI, signature, creator mark, watermark, logo, or accidental border.

### User idea and character
- [ ] All user-locked identity traits, wardrobe details, props, and exclusions survive.
- [ ] The image does not substitute a generic knight, wizard, castle, monster, or forest for the user's named concept.
- [ ] Any approved Keeper Record is honored.
- [ ] Changes to the user's photo are explicitly requested transformations, not drift.

### Video-only
- [ ] The same character face, costume, prop side, and scale hold across shots.
- [ ] The blue source, red accent, and environmental anchor maintain geographic logic.
- [ ] The camera move respects the established world rather than teleporting through it.
- [ ] First/middle/last frames of each shot were checked before sequence acceptance.

---

## 9. Prompt compiler: turn an idea into this world without losing it

Use this order; replace brackets with the user's facts rather than generic defaults.

```text
USER IDEA, LOCKED: [their exact character / action / setting / required objects / exclusions].
STAGING: [foreground], [character placement and pose], [far impossible anchor], [camera and aspect ratio].
ACTIVE DNA: [one environment module] + [one story module] + [one lighting module] + [optional alternate mode].
SOURCE-FIRST LIGHT: [visible cobalt source] from [direction], [localized consequence on materials], [single restrained crimson/magenta role].
MATERIAL TRUTH: [wet black metal / damp stone / broken water return / bark / moss as applicable].
ATMOSPHERE: [mist, particles, bloom, depth, focus treatment].
REJECT: [user exclusions] + readable text + watermarks + social UI + flat fill + generic fantasy substitutions + anatomy / prop duplication.
```

**Do not append a list of unrelated visual adjectives.** When a prompt becomes crowded, return to the user idea, one anchor, and the active modules.

After compiling the prompt, pass the exact unedited string to the Closed-Loop Director as `prompt_sent_verbatim`. The same string must be shown to the user after the renderer returns the image; a friendly prompt summary is not an acceptable substitute.

---

## 10. Required handoff to the Closed-Loop Director

After using this atlas, hand the following to `dark-fantasy-closed-loop-director.md`:

```text
ATLAS SELECTION
- Active mode: [FAITHFUL_TRANSFER / WORLD_EXPANSION / STYLE_STUDY / VIDEO_CONTINUITY]
- User idea locks: [exact facts]
- Primary environment module: [one]
- Story module: [one]
- Lighting module: [one]
- Alternate mode: [none or one]
- Reference anchors: [3–6 filenames and roles]
- Keeper Records: [approved records only]
- Drift to reject: [specific failure modes]
- Prompt provenance: capture this exact compiled prompt before each render call
```

The Closed-Loop Director then owns the candidate comparison, scorecard, immutable Prompt Receipt, mismatch register, repair pass, and final Visual Match Report.
