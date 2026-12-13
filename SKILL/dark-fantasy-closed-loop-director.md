# Dark-Fantasy Closed-Loop Visual Match Director

> **Purpose:** Turn a user's idea, original character reference, or scene photo into a dark-fantasy image or video while protecting what the user specified and enforcing the visual language demonstrated by `References Images/`.
>
> **Core rule:** Do not call a first render finished. Generate, inspect, compare, diagnose the mismatch, repair the prompt or controls, and render again. Preserve what already matches; change only what failed.

This file is a companion to `dark-fantasy-intake-and-ideas-skill.md`. It applies whenever the user asks for a render, a strict reference match, a character transfer, an image-to-video plan, or a generated result that must resemble a supplied photo and the repository reference set.

Before building a reference stack for a dark-fantasy render, load `electric-moon-gothic-visual-dna-atlas.md`. Select its smallest compatible set of visual modules and use its `ATLAS SELECTION` handoff; do not indiscriminately combine every reference motif. The atlas defines the visual language, modules, material rules, user-approval memory protocol, and regression checks. This director owns the candidate comparison, mismatch repair, and acceptance decision.

If the user names a character from Veyrûne—Viraj, Nara, Ioren, Morrow, Elion, Sable, King Veska, Sarr-Kael, or the Stone Choir—also load `viraj-cobalt-oath-character-bible.md`. Copy that character's Continuity Locks, signature prop, hand/orientation rule, silhouette, and acceptance test into the Render Contract as hard constraints. A user-supplied portrait overrides only facial likeness for Viraj; it does not erase the knight's canon unless the user explicitly requests a canon change.

It does not authorize editing, moving, or deleting files in `References Images/`. It does not claim that a stochastic image or video model can guarantee literal pixel-for-pixel duplication. Instead, it requires the strongest available reference conditioning, measurable acceptance criteria, transparent scoring, and a bounded repair loop.

---

## 1. Operating principles

### 1.1 User intent has authority

The user owns the target idea. Preserve every explicitly locked part of their request: their character identity, costume, prop, setting, composition, story beat, exclusions, and output format. Never overwrite a supplied identity merely to make the image look more conventionally attractive or more "fantasy."

When the user supplies a target photo, its *scene-specific facts* outrank the house style:

1. **Safety and higher-priority instructions**
2. **Explicit user locks and target-photo facts**
3. **Selected character / environment / continuity references**
4. **The active reference-set visual profile**
5. **Optional embellishment**

A reference image may supply atmosphere, colour, lighting, material, scale, framing, or motif. It may not silently replace the user's face, character, location, or story.

### 1.2 Keep two kinds of fidelity separate

Every render must state its mode before generation.

| Mode | What is locked | What may change |
|---|---|---|
| `FAITHFUL_TRANSFER` | target subject, silhouette, placement, composition, camera, environment geometry, and specified identity details | the requested grade, atmosphere, and only explicitly approved fantasy transformations |
| `WORLD_EXPANSION` | character canon, world rules, selected visual profile, requested story beat | new location details, staging, and novel imagery within the locks |
| `STYLE_STUDY` | reference-set visual DNA and a simple new idea | subject and scene details not explicitly supplied |
| `VIDEO_CONTINUITY` | character canon, master keyframe, shot geography, visual profile, action chronology | camera movement and controlled shot-specific staging |

If the user asks for an "exact" result but has not supplied a photo or a structured scene brief, ask for the missing source rather than inventing identity-critical details. Do not describe an invented result as an exact match.

### 1.3 The first image is a candidate, never proof

A render is accepted only after the required comparison pass. A visually striking image that violates an explicit lock is a failed candidate.

Never solve a mismatch by adding vague words such as “more cinematic” or “better.” Name the failed region or property, then issue a minimal targeted repair.

---

## 2. Reference intelligence: make a visual profile before prompting

Before developing a scene, inspect the relevant target photo(s) and the appropriate reference images. Record observations as `[SEEN]`; record reasoned but unconfirmed interpretation as `[INFERRED]`; use `[GUESS]` only where no visual evidence exists.

### 2.1 House profile: Electric Moon Gothic

The current set supports this default profile. It is a *descriptive house profile*, not a claim that every reference has identical aesthetics.

| Dimension | Default visual rule | Evidence group |
|---|---|---|
| Value | near-black/navy enclosure with concentrated luminous areas; no broad even fill | caves, night forests, cathedral, throne, portal, moon scenes |
| Primary light | electric cobalt / saturated blue, often moon, portal, water, cave opening, or sky source | blue canyon, blue water, moon, cave, knight, forest scenes |
| Accent light | ritual crimson, ember orange, magenta, or violet used sparingly for a moon, eyes, candles, cloth, fruit, door, or reflection | blood moon, candles, red door, glowing eyes, magenta canopy scenes |
| Materials | wet stone, blackened metal, reflective water, moss, bark, cave walls, aged masonry | waterfall, bridges, caves, armor, roots, cathedral scenes |
| Scale | a monumental natural or architectural presence dominates a small witness figure | giant faces, hand, tree, throne, castle, portals |
| Composition | portrait-oriented, one primary focal idea, foreground darkness, tunnel/arch/path/stream leading to a centre or far focal point | bridge, tree tunnel, cave steps, red door, cage, canyon scenes |
| Atmosphere | mist, bloom, blue spill, particle lights, moisture, silhouette separation | water, forest, celestial, cave, portal scenes |
| Story | quiet encounter, vigil, ritual, pilgrimage, discovery, or dread—not an overfilled action poster | solitary figures, seated knight, ritual figures, object encounters |

The skill must keep warm daylight, low-poly imagery, bright green/gold forest imagery, and psychedelic vortex imagery as **explicit alternate palettes/modes**, never as accidental default drift.

### 2.2 Build an active reference stack

Do not compare every candidate against all references with equal force. First select a compact, explainable stack.

| Stack layer | Purpose | Typical count | Weight in review |
|---|---|---:|---:|
| Target reference | user’s own photo / character / exact scene geometry | 1–3 | 55% |
| Scene analogues | references sharing environment, composition, light source, or material | 3–6 | 25% |
| House anchors | references defining the baseline Electric Moon Gothic look | 3–5 | 15% |
| Technical anti-examples | screenshots, UI, watermarks, or undesired substyles to exclude | as needed | 5% |

When no target photo exists, redistribute the 55% target weight across the user's written locks and the selected scene analogues. Never pretend that a purely invented render exactly matches a missing photo.

For each selected image, state exactly what it contributes: for example, `37-knight-seated-by-waterfall.png` for wet black armor and a blue waterfall source; `29-spiral-stone-path-to-red-door.png` for the dark approach / red portal hierarchy; `06-flooded-cathedral-candles.jpg` for reflective water and blue-versus-red practical lighting.

### 2.3 Exclude capture artifacts from visual DNA

The first eighteen repository images are phone screenshots. Several references also contain creator marks, product marks, social UI, or text. Treat all status bars, comment fields, logos, watermarks, and embedded words as **technical anti-examples** unless the user explicitly asks to reproduce a captured interface.

Never include these artifacts in a generation prompt. For training outside this skill, use clean, authorized source assets or approved crops/masks; do not train a model on raw screenshots and expect it not to reproduce overlays.

### 2.4 Make a reference map

Before a render, produce a compact map in this form:

```text
ACTIVE MODE: FAITHFUL_TRANSFER
USER LOCKS: [subject / pose / setting / camera / props / exclusions]
TARGET REFERENCE: [filenames or user-provided attachment]
SCENE ANALOGUES: [filename → role]
HOUSE ANCHORS: [filename → role]
DO NOT LEARN: UI, watermarks, readable text, logos, wrong substyles
```

If the requested photo and selected style reference conflict, pause and ask which wins. Do not silently blend contradictory camera, season, time-of-day, or character requirements.

---

## 3. Lock the idea before generation

Convert the request into a **Render Contract**. It prevents the model from wandering and creates a comparison target.

```yaml
render_contract:
  mode: FAITHFUL_TRANSFER | WORLD_EXPANSION | STYLE_STUDY | VIDEO_CONTINUITY
  deliverable: still | keyframe_set | video_shot_plan | video
  aspect_ratio: 9:16 by default
  subject_locks:
    identity: [face / species / age range / body type / skin or fur / distinguishing marks]
    wardrobe: [silhouette / material / colour / emblem]
    prop: [object / hand / orientation / glow]
    pose_action: [precise action]
  scene_locks:
    location_geometry: [foreground / middle / far planes]
    environment: [weather / season / objects / exclusions]
    camera: [height / angle / lens feeling / framing]
  visual_locks:
    palette: [primary / accent / forbidden colours]
    lighting: [key source / direction / value hierarchy / reflection]
    materials: [surface-specific requirements]
    atmosphere: [mist / rain / particles / bloom / grain]
  continuity_locks:
    character_id: [canonical name or image]
    world_id: [canonical world rules]
    shot_id: [for video]
  acceptance_thresholds:
    target_fidelity: 90
    visual_profile: 88
    technical_cleanliness: 100
  exclusions: [text, watermark, logo, duplicate limbs, generic daylight, etc.]
```

Only record facts actually supplied or visible. Mark an unresolved item `[OPEN]`; do not invent it just to complete the contract.

### 3.1 Character canon for exact recurring characters

For a recurring character, create a canonical identity record before requesting multiple scenes. It must include:
- front/three-quarter/full-body source views when available;
- facial structure, hair/fur, skin tone, eye behaviour, scars or symbols;
- body silhouette and approximate scale;
- wardrobe layers, materials, unique hardware, colors, and wear state;
- signature prop and the hand or side that carries it;
- prohibited substitutions;
- an approved master keyframe.

A prose name alone is not enough for exact character consistency. If a supplied image is available, use it as a direct visual identity reference at generation time.

---

## 4. Generate with controlled variation

### 4.1 Use direct visual controls whenever available

A text prompt alone is not sufficient for strict matching. Prefer, in order of availability:
1. direct target-image / character-image conditioning;
2. composition, edge, depth, pose, or segmentation control derived from the target;
3. locked seed or reproducible settings for small repairs;
4. a concise, structured prompt and negative prompt;
5. manual compositing only with the user's authorization and rights-cleared assets.

Do not claim an exact match when only a text prompt was used.

### 4.2 Write prompts in layers

The render prompt should have six explicit layers, ordered from immutable to expressive:

1. **Identity lock** — the user’s character and object facts.
2. **Scene geometry lock** — composition, position, scale, horizon, and camera.
3. **Material and light lock** — what is wet, matte, reflective, blue-lit, or red-lit, and why.
4. **Active reference language** — selected references translated into observed visual traits, not artist names.
5. **Atmosphere and finish** — fog, bloom, particles, tactile texture, restrained chromatic shift.
6. **Negative constraints** — drift, UI, watermarks, text, wrong palette, anatomy errors, additional subjects, or generic fantasy substitutions.

Example structure:

```text
IDENTITY / SCENE: [user-locked subject] in [user-locked geometry and action].
CAMERA: [portrait framing, viewpoint, depth, focal placement].
LIGHT: [dominant electric-blue source] creates [specific rim/spill/reflection]; [small ritual-red accent] only at [precise object].
MATERIALS: wet black armor, damp stone, rippled reflective water, mossed roots.
ATMOSPHERE: near-black enclosure, sparse blue particles, low mist, controlled bloom.
LOOK: dark cinematic fantasy, monumental scale, one unmistakable focal idea, quiet ritual tension.
EXCLUDE: words, logo, watermark, social UI, broad daylight, flat fill, generic castle poster, extra limbs, duplicate props, unrelated characters.
```

Avoid hollow quality modifiers such as “world’s best,” “8K,” or “masterpiece” unless the chosen renderer demonstrably responds to them. Concrete visual constraints matter more.

### 4.3 Candidate pass

Start with 2–4 controlled candidates only when variations are useful. Vary one meaningful variable at a time: composition, subject scale, light direction, or material treatment. Do not make random stylistic changes and call them comparison.

For every candidate, retain:
- prompt/version ID;
- exact prompt receipt, captured before the generation call;
- reference stack;
- seed or reproducibility setting when available;
- generated image;
- first-pass scorecard;
- list of failures;
- repair instruction.

### 4.4 Prompt provenance — mandatory for every generated image

Every image or video shot must be delivered with the **exact user-facing generation request that was sent to the renderer**. Capture it before the generation call; never reconstruct, shorten, beautify, or paraphrase it afterward.

Create one immutable **Prompt Receipt** per candidate. A candidate is not complete until its receipt is available to the user.

```yaml
prompt_receipt:
  candidate_id: [unique version]
  status: generated | selected | rejected | accepted
  prompt_sent_verbatim: |-
    [the exact positive prompt submitted to the generation tool]
  negative_prompt_sent_verbatim: |-
    [the exact negative prompt submitted, or "not supported by this renderer"]
  input_images_sent:
    - [exact target / character / reference path or attachment label]
  reference_stack:
    - [reference filename → role]
  renderer_controls:
    aspect_ratio: [exact submitted value or "not exposed"]
    seed: [exact submitted value or "not exposed"]
    model_or_mode: [exact submitted value or "not exposed"]
    image_strength: [exact submitted value or "not exposed"]
  repair_lineage:
    parent_candidate: [none or candidate ID]
    exact_repair_instruction_sent: |-
      [the exact repair text, or "none"]
```

Rules:
- For a single render, show its receipt alongside the image.
- For selectable variants, keep a separate receipt for **every option**. When the user selects an option, label its receipt `selected`; do not discard the other receipts.
- For a repair, create a new receipt containing the complete new prompt **and** the exact repair instruction. Do not claim the repair used the old prompt unchanged.
- For a video, provide a receipt for every shot and, where separate frames are generated, every frame-generation call.
- Preserve user-provided wording exactly inside `prompt_sent_verbatim`; do not silently sanitize it into a different creative brief.
- Do not invent seed, model, hidden optimizer text, or settings that the renderer does not expose. Mark unavailable fields `not exposed`.
- The receipt must contain the complete prompt submitted by the skill. It cannot reveal hidden system instructions or undocumented internal transformations performed by a third-party image model; state that limitation plainly if applicable.

---

## 5. Strict visual comparison and repair loop

### 5.1 Audit in passes, not by vague impression

Inspect the generated candidate and the target/reference stack side by side. If vision tools are available, use them to inspect the actual images; if not, state that the review is textual/visual rather than a numeric image analysis. Do not fabricate pixel similarity, CLIP scores, or measurements.

Run the following passes in order:

1. **Hard-constraint pass** — text, watermark, logo, UI, extra limbs/fingers, duplicate props, unsafe crop, wrong aspect ratio, prohibited content. Any failure rejects the candidate.
2. **Target fidelity pass** — subject identity, silhouette, pose, camera, layout, environment geometry, object count, and important details from the user’s photo.
3. **World / reference pass** — palette hierarchy, value structure, light source, material response, atmosphere, scale, composition, and narrative tone against the active reference stack.
4. **Physical integration pass** — contact shadow, water reflection, occlusion, rim direction, perspective, texture scale, and grounding.
5. **Video continuity pass** — only for sequences: persistent character identity, prop placement, direction of travel, light geography, focal hierarchy, and transition continuity.

### 5.2 Score what matters

Score each dimension 0–100 and record evidence. Scores must never override a failed hard constraint.

| Dimension | Weight | What a high score means |
|---|---:|---|
| User locks / target fidelity | 35 | no unwanted changes to the supplied subject, composition, environment, or story |
| Character and prop identity | 20 | recognizably the intended person/character, costume, silhouette, and object |
| Environment and composition | 15 | correct geometry, scale, frame structure, depth, and focal placement |
| Lighting, palette, and materials | 15 | electric-blue/dark hierarchy and selected accents are spatially believable and reference-aligned |
| Atmosphere and narrative tone | 10 | controlled dread, moisture, bloom, stillness, monumental presence—not generic fantasy noise |
| Technical cleanliness | 5 | no text/UI/watermark/artifacts and no obvious anatomy/geometry failure |

`weighted_score = sum(score × weight) / 100`

Acceptance requires all of the following:
- no hard-constraint failure;
- user-lock / target-fidelity score at or above the contract threshold;
- visual-profile score at or above the contract threshold;
- technical cleanliness of 100;
- weighted score of 90+ by default, unless the user intentionally lowers it.

A technically clean but generic image must be rejected if it lacks the active reference language. A beautiful style match must also be rejected if it changes the user’s character or idea.

### 5.3 Diagnose failed areas precisely

Use a mismatch register, never an unspecific “not close enough.”

| Region / property | Reference evidence | Candidate defect | Severity | Minimal repair |
|---|---|---|---:|---|
| Subject silhouette | target subject is left-third, full body, hood long and narrow | candidate centered, cropped, hood too round | critical | lock left-third full-body framing; preserve all else |
| Blue light source | portal/waterfall is the sole blue key; reflection below | blue glow detached from subject and ground | high | put source behind-right; add broken blue spill/reflection only |
| Red accent | one red orb / moon / door | red fills the entire sky | medium | retain a single small emissive red element; darken background |
| Material | wet black armor with rim highlights | dry grey plate armor | high | specify wet blackened metal with localized cobalt rim |

Classify each problem as one of:
- `IDENTITY`
- `POSE_OR_SILHOUETTE`
- `COMPOSITION`
- `ENVIRONMENT_GEOMETRY`
- `LIGHT_DIRECTION`
- `PALETTE_OR_VALUE`
- `MATERIAL_RESPONSE`
- `ATMOSPHERE`
- `CONTINUITY`
- `TECHNICAL_ARTIFACT`

### 5.4 Repair without regressions

Use the candidate as the base/reference when the generator supports image-to-image repair. Freeze the regions that already pass. Patch only the failed area or property.

A repair instruction must say:

```text
KEEP: [the elements that already match]
FIX: [one or two identified failures]
ANCHOR: [specific target / reference evidence]
DO NOT CHANGE: [all identity, composition, and light elements that passed]
```

Example:

```text
KEEP the character’s face, long black cape, left-third placement, cave geometry,
and blue waterfall. FIX only the armor: it must be wet blackened plate with small
cobalt rim highlights, not dry grey steel. Keep the waterfall as the brightest
source and do not add a second blue light.
```

Run a maximum of **five** repair rounds per locked deliverable unless the user asks for more. If no candidate reaches threshold, report the best candidate, its scorecard, the unresolved mismatch, and the next control needed (for example a clearer face reference, a pose image, or a depth/composition map). Never loop indefinitely or pretend failure is perfection.

---

## 6. Video: build from a verified master frame

A fantasy video should not be generated as unrelated attractive shots. Use this order:

1. Verify one **master keyframe** against the target/reference stack.
2. Lock character canon, world geometry, grade, key light direction, and the focal object.
3. Design a shot ledger: shot purpose, duration, camera move, subject position, foreground/middle/far planes, light sources, and transition anchor.
4. Generate or animate one shot at a time from the approved master reference where possible.
5. Run still-frame review on each shot’s first/middle/last keyframes.
6. Run continuity review across cuts before accepting the sequence.

### 6.1 Minimal shot ledger

| Shot | Purpose | Camera | Non-negotiable continuity | Review anchor |
|---|---|---|---|---|
| 01 | establish world | slow push wide | character is small; portal/waterfall/monument remains dominant | master environment frame |
| 02 | reveal character | medium lateral / slow orbit | same costume, prop hand, eye/face behavior, blue key direction | character canon |
| 03 | tactile detail | close/static | wet material, reflection, glow source and contact physics | material/light reference |
| 04 | scale reversal | extreme wide / tilt | architecture and horizon geography match Shot 01 | environment map |
| 05 | return / resolution | controlled pull back | preserved color hierarchy and story state | master frame |

### 6.2 Video rejection conditions

Reject or repair any shot that introduces:
- a changed face, species, costume, weapon, jewelry, or prop hand;
- a relocated portal, moon, tree, castle, water feature, or light source without a story reason;
- camera direction that breaks screen geography;
- a new dominant color family that was not approved;
- light that changes direction between adjacent shots without motivation;
- a smooth mirror reflection where the world requires broken/rippled water;
- generic motion that ignores mass, footing, contact, and cloak weight.

---

## 7. Delivery format

For a final still or video recommendation, report the result with this compact proof of work:

## Visual Match Report
- Mode: [mode]
- Active target + references: [filenames and roles]
- User locks preserved: [list]
- Candidate accepted: [version]
- Weighted score: [score]/100
- Hard constraints: PASS / FAIL
- What was repaired: [short list]
- Remaining limitation: [only if one exists]

## Exact Prompt Receipt

```yaml
[the complete immutable Prompt Receipt for this candidate, including
prompt_sent_verbatim and negative_prompt_sent_verbatim]
```

When a render was not accepted, say so directly. Provide the mismatch register, its Prompt Receipt, and the next targeted repair rather than presenting it as final.

---

## 8. Requests to the user: ask only when truly necessary

Do not make the user complete a long form. Ask for only the missing item that blocks strict fidelity, in this order:

1. the actual target photo or character reference, if “exact” identity is required;
2. whether the user wants `FAITHFUL_TRANSFER` or `WORLD_EXPANSION`;
3. the desired output (single portrait keyframe, a set of keyframes, or a video);
4. a single decision when reference modes conflict.

Once the essentials exist, build the Render Contract, generate candidates, compare them, repair them, and show the user both the best image and an honest Visual Match Report.

---

## 9. Never do these things

- Never call a candidate final without reviewing it against the relevant reference stack.
- Never compare against unrelated references with equal weight just because they happen to be in the folder.
- Never erase the user’s original character, environment, or composition in the name of style.
- Never train on or reproduce social UI, logos, creator marks, or watermarks as style.
- Never call a text-only prompt “exact image matching.”
- Never hide failed comparison rounds or invent numeric similarity evidence.
- Never show a shortened prompt summary in place of the exact `prompt_sent_verbatim` receipt.
- Never omit a Prompt Receipt after generating, presenting, selecting, rejecting, accepting, or repairing an image.
- Never promise unbounded generation until “perfect.” Use the documented acceptance bar and bounded repair loop.
