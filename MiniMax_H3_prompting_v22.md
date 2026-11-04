# MiniMax H3 — Prompting Knowledge

**Version:** 22.0
**Checked:** November 1, 2026
**Purpose:** compact AI-facing rules for writing/revising H3 prompts. Inference, loaders, VRAM, schedulers and acceleration belong in `MiniMax_H3_knowledge_v31.md`. For evidence-ranked visual/style recipes, see `MiniMax_H3_prompting_deep_v4.md`.

# 0. Default playbook

An H3 prompt is a **short audiovisual directing plan**. Prefer observable events over abstract style labels.

1. Route by the **semantic role** of inputs.
2. Give every reference an explicit job.
3. Describe events in playback order.
4. Use one main camera behavior; add a second only if needed.
5. Direct audio explicitly.
6. Preserve only diagnostic identity/object/environment traits.
7. Write constraints in **positive form by default**: describe the desired visible/audible state or behavior. Use a negative prohibition only as a narrow last resort for a plausible or observed failure that positive wording does not disambiguate.
8. Use exact timecodes only when timing truly matters.
9. State a final state only when the task requires one.
10. Remove contradictions, redundancy and unverifiable decoration.

**Language:** instructions/descriptions in English. Preserve literal dialogue/lyrics inside `<d>` and visible text in the required source language. Do not translate service labels such as `<Picture 1>`, `<Video 1>`, `<Audio 1>`, `<Subject 1>`, `[Shot 1]`.

## 0.1 Mode routing

| Mode | Use when |
|---|---|
| `T2VA` | no visual/audio reference is required |
| `I2VA` | image must be the exact first frame |
| `FL2VA` | supplied images must be exact first/last frames |
| `L2VA` | image must be the exact last frame |
| `Ref2VA` | refs provide identity/object/style/motion/camera/voice/music/environment/source structure, not exact target keyframes |
| editing | source video is the temporal plate to modify |
| continuation | output must continue an existing timeline without reset |

Hybrid/custom diffusion loaders do **not** change prompt semantics. Single-frame H3 output is an output-shape feature, not a new prompt mode.

## 0.2 References: attribute ownership and conflict resolution

Assign an explicit **job to every asset**: `Picture 1 = face/hairstyle`, `Picture 2 = outfit`, `Picture 3 = room layout`, `Video 1 = walking rhythm + camera timing`, `Audio 1 = voice timbre only`. One asset may own several compatible attributes; avoid two competing owners for a critical attribute.

**Attribute-ownership rule (practical heuristic):** decide which source controls each important property *before* writing the scene. Identity, clothing, geometry, lighting/style, motion, camera and audio may have different owners. Name the owner where the attribute is introduced and again at the shot where it applies. If an image provides only identity, its photographic style/background does not automatically become the target style/background.

```text
<Subject 1> is the woman from <Picture 1>; preserve her facial identity and hairstyle.
Her dark-blue coat and silver brooch come from <Picture 2>.
<Picture 3> provides the room layout and window positions, not the woman's appearance.
<Video 1> supplies walking rhythm and camera timing, not wardrobe or environment.
```

For Ref2VA, express ownership consistently in `subject_definitions`, `retention_analysis` and the relevant part of `detailed_description`; use the **official** relationship markers in section 4.2. These sentences are **natural-language guidance**, not new H3 control tags. Prioritize explicit first/last-frame anchors when the task calls for I2VA/FL2VA/L2VA; do not downgrade those anchors into loose appearance references.

**Conflict check:** same face claimed by two different portraits? Same object color claimed by two sources? Motion reference contains unrelated clothes/scene? Choose the intended owner, remove or narrow the competing reference, then re-anchor only the decisive attributes. Do not solve conflicting inputs by repeating `preserve exactly` many times.

## 0.3 Timing, density and long clips

- Prefer chronological prose to micro-timing. **Practical tendency, not deterministic control:** H3 often interprets the order of described events as their intended playback order. Write events in the sequence they should appear, while checking the generated result rather than assuming exact adherence.
- Match the action plan to the requested duration. Official H3-hosted/CLI output is normally **4–15 s** (see section 0.5); local frame-count workflows are separate.
- Timing matters → exact timecode (`At 00:04.000 ...`). Timing does not matter → no number. Avoid vague timing such as `about 2 s` or `roughly halfway` when synchronization matters.
- **Illustrative action-density heuristic, not a quota:** `4–6 s` ≈ one main action; `7–10 s` ≈ 1–2 stages; `11–15 s` ≈ 2–4 simple stages. Complexity, continuity and the time needed for each action matter more than the raw count.
- **Short video + overpacked plan:** actions may be skipped, rushed or blended. **Longer video + thin plan:** repeated motion, stalled development or drift may appear. Adapt event count, causal complexity and ordering first; adjust descriptive detail second. There is **no fixed recommended word count** for ordinary modes.
- ~30 s can be attempted in some local workflows but is less reliable in reported practice: more drift, repetition and weakened late prompt adherence. Prefer short semantic chunks + continuation/re-anchor.
- Community music-video practice suggests ~7 s as a useful reroll A/B, **not** an H3 optimum; re-anchor wardrobe/accessories across independently generated clips.

## 0.4 Prompt economy, positive-first constraints and negatives

For T2VA/I2VA/FL2VA/L2VA, default to **short + specific + chronological + consistent**. Prefer concrete observable visual/audio instructions over abstract praise or mood filler. **Prompt density is not word count:** budget for distinct events, how difficult they are, their causal dependencies and the time available to show them. Reinforce a repeatedly missed effect only with mutually compatible descriptions of the same target (motion → physical consequence → visible result).

**Positive-first rule:** say what should happen, what should remain visible, and what physical/visual mechanism should be present. Rewrite exclusions into a positive target whenever possible. Example: prefer `her gaze remains fixed on the camera` to `do not look away`; prefer `matte clay with visible fingerprints and stepped stop-motion` to a broad `no CGI`.

Use negative wording only as a **last-resort disambiguator** when (a) two plausible interpretations compete, (b) a failure has been observed repeatedly, or (c) preserving a critical reference property requires an explicit exclusion. Keep it to one short local contrast when possible: `stepped stop-motion, not smooth CG`. Never use generic negative blacklists.

**Ref2VA exception:** the official full-reference guide wants `detailed_description` detailed and explicit, not aggressively compressed. For generation tasks it is normally **350–500 English words**; dialogue-heavy content should fit the spoken timeline instead of chasing a word count, and editing descriptions scale with source complexity. Each shot should explicitly cover the current composition, subject appearance/position, environment/lighting, action/state change, camera, current sound, and where referenced content takes effect.

## 0.5 Documented limits: hosted model, MMX CLI, API, local workflows

Keep **prompt-format advice** separate from limits imposed by a particular submission path:

| Source / interface | Documented limits relevant to prompt planning |
|---|---|
| **MiniMax MMX CLI (`mmx video generate`, H3)** | **7,000 characters maximum** for `--prompt`; output duration is a whole number **4–15 seconds**; up to **9 reference images, 3 reference videos, 3 reference audios, 12 total**. Local uploads additionally have CLI-specific media and request-body limits. |
| **Official H3 model card / reference input specification** | Output **4–15 seconds**; Ref2VA: up to **9 images**, **3 video clips** (each **2–15 s**, combined **≤15 s**) and **3 audio clips** (each **2–15 s**, combined **≤15 s**), with **≤12 mixed items**. FL2VA-family modes use **0–2 boundary images** rather than these Ref2VA roles. |
| **Hosted API / other providers** | Validate the exact API version, endpoint, input mode and provider separately. A CLI validator is not automatically the API's validator, nor are limits identical across third-party providers. Frame-anchor and Ref2VA inputs cannot be assumed combinable in the same request. |
| **Local inference / ComfyUI** | **Do not automatically apply the hosted CLI/API 7,000-character cap, duration window or upload-count limits.** Local encoder/context handling, conditioning support, VRAM, context/frame budgets and workflow nodes determine actual constraints; extra frames or references are not guaranteed to remain effective. |

The reference counts and durations above are **documented interface/model-card specifications**, not proof of reliable semantic adherence at the maximum. Repeating `<Video 1>` in prose does **not** upload a second reference video or enlarge the reference count. Sources: [MiniMax MMX CLI skill](https://github.com/MiniMax-AI/cli/blob/main/skill/h3-video/SKILL.md), [MMX media preflight](https://github.com/MiniMax-AI/cli/blob/main/skill/h3-video/references/h3-video.md), [official H3 model card](https://huggingface.co/MiniMaxAI/MiniMax-H3/blob/main/README.md). See `MiniMax_H3_knowledge_v31.md` for local execution specifics.

# 1. Camera and direction

## 1.1 Official controlled camera vocabulary

MiniMax now publishes a specific H3 camera-motion vocabulary. Prefer these exact English expressions when they match the requested move:

`Zoom In / Zoom Out`; `Push In / Pull Out`; `Pan Left / Pan Right`; `Truck Left / Truck Right`; `Tilt Up / Tilt Down`; `Pedestal Up / Pedestal Down`; `Arc Shot`; `Tracking Shot`; `Static Shot`; `Shake Slightly / Shake Strongly`; `POV`; `Roll Clockwise / Roll Counterclockwise`.

Optional official modifiers:
- amplitude: `with small amplitude` / `with large amplitude`; medium is normally omitted;
- speed: `at slow speed` / `at fast speed`; normal is normally omitted.

Use them as **natural English actions inside the shot**, not as bracketed tags or a keyword pile:

```text
The camera pushes in with small amplitude at slow speed toward the letter.
The camera pans right with large amplitude at fast speed, revealing the doorway.
The camera holds a static shot as the runner exits the frame.
```

These are documented expressions, but not deterministic control tokens. Other cinematography terms (`handheld`, `rack focus`, lens language, etc.) can still be useful natural-language instructions; do not label them as part of MiniMax's fixed H3 motion vocabulary unless documented. Prefer camera motion over a cut when only distance or angle changes.

Good camera instruction = **motion type + amplitude + speed + target/path when useful**. Avoid incompatible stacks such as static + orbit + handheld + extreme zoom.

For direction, bare `left/right` is ambiguous:
- image/camera frame: `screen left/right`, `camera-left/right`;
- anatomy: `her right hand`, `his left shoulder`;
- if critical, bind both frames: `her right hand, appearing on screen left while she faces camera`.

Treat this direction wording as a robust prompting heuristic, not an official guarantee.


## 1.2 First-person POV / FPV grammar

`POV` is part of the documented H3 camera vocabulary, but a reliable first-person shot needs the **entire shot grammar** to stay inside the camera/viewpoint frame. Treat FPV as a viewpoint constraint, not as a character-action label.

Start the shot with a strong viewpoint anchor:

```text
First-person POV from natural eye height.
The camera looks forward through the canopy.
```

Then describe motion as **camera/viewpoint/gaze trajectory + visible consequence**:

```text
The viewpoint dips slightly forward, then rises smoothly to standing eye height.
The dashboard moves lower in frame as the viewpoint rises.
The gaze turns right toward the illuminated console with subtle natural head-bob.
```

Preferred FPV vocabulary:
- `first-person POV` / `POV from natural eye height`;
- `the camera looks...`; `the gaze turns...`; `the viewpoint rises/dips/leans...`;
- `eye-level`, `head-height`, `natural head-bob`;
- visible parallax or framing consequences caused by the viewpoint motion.

Avoid switching the same shot back into third-person narrative such as `the character stands up`, `the pilot looks right`, or `the man walks forward`. Those formulations introduce an externally observable subject and can weaken the first-person viewpoint. Rewrite them as what the camera experiences:

```text
Weak: The pilot stands up and looks toward the console.
Better: First-person POV. The viewpoint rises from seated eye height to standing eye height; the console drops lower in frame, then the gaze turns toward it.
```

Do not introduce a visible body unless it is compositionally necessary. If hands or limbs must enter frame, define them locally as first-person foreground elements (`both hands enter the lower foreground and grip the controls`) rather than describing the full person.

For FPV, positive-first wording is especially important. Prefer `The entire shot remains a continuous first-person viewpoint at natural eye height` over `do not switch to third person`; prefer a concrete visible frame description over `do not show the body`.

**FPV consistency check:** every sentence in the shot should be writable from the viewpoint of `camera / gaze / viewpoint / visible foreground`. If a sentence requires an outside observer to see the protagonist, rewrite it.

## 1.3 Style: labels + concrete visual grammar

The official base guide gives these as **common style expressions**: `Cinematic`, `live-action`, `2D-animated`, `3D CG`, `claymation`, `watercolor`, `vintage film`. They are documented vocabulary/examples, **not proven hard trigger tokens**. Use the user's actual visual target; do not force one of these labels when a more concrete description is better.

MiniMax also publishes style-specific H3 production skills. The useful transferable rule is: **do not rely on one style adjective when style matters**. Define only the dimensions that make the look recognizable:

```text
style/medium + material/rendering + lighting/palette + composition/depth + motion language
```

Examples of compact style grammar:
- premium product film → restrained composition, negative space, controlled highlights/rim light, faithful product color/material, slow precise product/camera motion;
- stylized 3D animation → explicit rendering/material language + readable silhouettes/proportions + facial/pose performance + animation timing;
- papercraft/collage → visible cut edges/fibers/layer thickness + physical shadows + foreground/midground/background separation + stepped stop-motion/parallax rather than smooth CG;
- hand-drawn/live-action fusion → real photographic environment + explicit stroke medium/texture + continuous drawable form + physically plausible contact + camera behavior;
- beat-driven MV → lock one visual preset/lighting language across shots; make cuts, camera or typography respond to explicit musical events rather than adding unrelated effects.

**Reference-style separation:** when a reference is used for identity, product shape/color, motion, or another narrow role, do not accidentally inherit its photographic/rendering style unless style is also assigned to that reference. Conversely, a style reference should not silently redefine identity or product color.

Prefer positive style ownership and material/motion descriptions first. Use a negative style contrast only when a plausible confusion remains (`stepped stop-motion, not smooth CG`; `paper fibers and cut edges, not plastic 3D`). Treat the negative form as a local exception, not the default grammar.


### 1.3.1 Style preservation across shots (practical rule)

A style label alone rarely defines enough. Select **2–4 diagnostic visual anchors** and reuse them across independently generated clips or cuts: e.g. `clean ink contours`, `flat two-tone cel shading`, `warm muted palette`, `held poses with stepped animation`. Assign the style to its own source if references mix identity and visual treatment; never let an identity photo silently overwrite a stylized target.

- **2D/cel/anime:** define linework, fill/shadow treatment, palette, silhouette consistency and animation cadence rather than repeating `anime style`.
- **Stop-motion/collage:** preserve material edges and thickness, shadows, layer separation and intentionally discrete motion rather than smooth interpolation.
- **Photographic/product:** preserve lighting direction, material reflectance, color and lens/composition language; don't let a style ref recolor an identity or product reference.
- **Continuous vs independent clips:** within a continuous shot establish style once; for independently generated segments re-anchor the small shared visual preset and character/object signatures.

Example: `Hand-drawn 2D cel animation with stable thin ink contours, flat two-tone shadows and muted teal-and-cream colors; brief held poses followed by clearly stepped movement.` Terms such as `on twos` / `on threes` describe animation cadence/held drawings, **not** a guaranteed output FPS control. If style still drifts, use a consistent visual style reference or post-production consistency workflow before adding more adjectives.

# 2. Audio, dialogue and visible text

H3 generates video and audio jointly. Separate **(1) scene-local speech, singing, diegetic music and synchronized action sounds**, **(2) overall ambience/physical sounds**, and **(3) non-diegetic score**. Specify source, timbre, onset, dynamics and synchronization only when they matter.

## 2.1 Dialogue, speaker binding and timing

Assign `(S1)`, `(S2)`, ... by **order of first actual vocal event in the target video**, independently of `<Subject N>` numbering. Reuse those IDs for every subsequent vocal event; `(S1,S2)` applies when already-numbered speakers vocalize together. Bind a visible referenced speaker as `<Subject N> (Sx)` when they speak.

```text
<Subject 1> (S1) turns toward the door and says calmly: <d>[Russian] Я вернусь до рассвета.</d>
She finishes speaking, closes her lips, and listens as <Subject 2> (S2) turns to answer.
```

Inside `<d>` keep **only** the language tag and exact spoken words (with ordinary `, . ? !` punctuation). Place delivery, acting, breathing and pauses *outside* `<d>`. Preserve the requested wording/language; for genuinely unintelligible source spans in Ref2VA use `[unclear]`, not invented text.

**Speech-budget heuristic, not an official limit:** for normal English delivery, roughly **2–2.5 words/s** is a starting estimate; estimate other languages and emotional performances from how long they take to speak aloud. Reserve screen time for starts, breaths, reactions, pauses and action. If a line cannot fit naturally, shorten it if permitted, lengthen the clip, or split the scene; don't force unnaturally fast delivery by packing more text into a short shot.

**Dialogue choreography:** establish who can speak, what the other characters do while listening, when the line starts/ends, and the visible lip/gesture correspondence. Sequence interacting speakers explicitly, rather than relying solely on `(Sx)` or exact timecodes. A pause is a visible/audio state (`She finishes speaking and listens as the room tone continues`); it is not a guarantee of sample-accurate silence. If the opening must be silent, state the preceding quiet action before the first line; verify the result.

**Official service syntax:**
- voiceover: use the exact phrase `says in an off-screen voiceover`. **Immediately after the corresponding voiceover `<d>...</d>` block**, state that the visible character associated with the voiceover keeps their lips completely closed. Do not place another action, shot or sound direction between the closing `</d>` and this instruction. Example: `The man (S1) says in an off-screen voiceover: <d>[English] I remember that road.</d> His on-screen lips remain completely closed throughout the voiceover.`;
- speech/dialogue crossing a cut: `<scenetrans>` at both connecting points **plus** prose saying that the audio continues across the cut;
- speech ending mid-line at the video boundary: `<cutoff>`.

These tags/phrases are format-level guidance, not substitutes for clear scene direction. Verify actual dialogue and lip-sync in the generated output.

## 2.2 Voice reference versus exact audio reuse

Keep three tasks distinct; do not use the same promise for each:

| Intended result | Prompt/reference relationship | Reliability rule |
|---|---|---|
| **Exact existing soundtrack/line** | audio signal reused (`fully_copy` / `partially_copy` in Ref2VA, according to what is actually copied) | Prefer a workflow that preserves the signal rather than asking H3 to generate a *similar* take; verify retained timing and words. |
| **Lip-sync to existing speech** | fixed supplied speech as the authoritative audio/timeline where supported | Keep shot, speaker and lip action aligned with the audio; if model-native reuse is inaccurate, use external lip-sync/post-production. |
| **New words in a reference voice** | `<Audio N>: reference` / `audio reference` (timbre/delivery, **not** audio copy) | Unreliable in some setups: content replay, unwanted lead-in, repeated words, clipped syllables and speaker voice bleed have been reported. |

For Ref2VA, bind the voice to the **same global target speaker ID**: `<Audio 1> is the voice-timbre reference for <Subject 1> (S1).` Place this in `subject_definitions`, use `reference` for that audio in `retention_analysis`, and cite the active audio role in `detailed_description`. **Do not** duplicate the reference's original spoken words inside `<d>` when only timbre is wanted. Do not assign a new speaker number to `<Audio N>` itself; audio and video indices are independent. An ordinary video containing sound does not imply an automatically addressable `<Audio N>` unless its audio track is actually enabled/supplied.

**Practical fallback:** start with clean, isolated speech if available (a plausible aid, not a validated H3 specification). For unexpected words or voice bleed, A/B-test with and without the voice reference while keeping everything else fixed. For non-negotiable transcript/voice fidelity, generate/validate external speech and reuse/synchronize the finished signal. Post-generation exact-transcript verification or trimming can **detect/remove** extra material but does not prevent the model from generating it. Do not promise an exact voice clone from text alone.

## 2.3 Audio direction and sound-field placement

**`integrated_multimodal_description` / `detailed_description`:** put dialogue, singing, music heard by characters, and *shot-synchronized* events where they occur (`the metal key hits the tray with a short clink as her hand releases it`). A sound tied to a visible action needs an onset/physical cause, not just a global style adjective.

**`overall_soundscape`:** 1–4 English sentences **in one continuous paragraph** covering environmental bed, physical effects and non-verbal sounds over the clip. Do **not** repeat dialogue, lyrics or background score. Use `N/A` only for explicitly complete silence; otherwise describe the quiet actual ambience.

**`non_diegetic_music`:** 1–3 English sentences for audience-only score. **Prefer concrete musical parameters**: instrument(s)/timbres, tempo or speed, beat/rhythmic pattern, dynamic evolution and how the music ends or cuts off. Emotion/mood labels may supplement these parameters but **must not replace them**. Use `N/A` when there is **no** such score. Radio/phone/on-set instruments audible to characters belong to scene-local diegetic sound, not this field.

```text
integrated_multimodal_description:
[Shot 1] The woman drops a brass key onto the steel tray; the impact produces one crisp metallic clink. She then says: <d>[English] Found it.</d>

overall_soundscape:
Quiet workshop room tone and a low ventilation hum continue throughout. The key impact rings briefly and decays into the room.

non_diegetic_music:
N/A
```

When a non-diegetic score is requested, a concrete alternative is: `A muted piano plays an even 80 BPM quarter-note pulse over soft sustained cello notes; the pulse grows slightly louder in the middle, then both instruments stop on the final frame.` This specifies audible structure rather than relying on `mysterious, emotional music` alone.

When a source audio asset is reused, state whether the original signal/segment is copied or merely referenced; attribute copied ambience to `overall_soundscape` and copied score to `non_diegetic_music` when applicable. These fields guide generation but do not guarantee source isolation or mixing precision.

## 2.4 Visible text

Quote required on-screen text **exactly** in English double quotation marks (even for non-English lettering) and keep its original language: `A red neon sign reading "营业中"`. Distinguish lettering on a sign from speech in `<d>`. For exact high-stakes typography/logo reproduction, inspect output or add the text in post-production.

# 3. Preserve constraints and scene geometry

Preserve only diagnostic traits: face shape, hairstyle, signature garment/jewelry; exact product proportions/logo/material; room geometry/window positions/camera angle. Long inventories dilute priority. Choose the asset that owns each preserved attribute (section 0.2).

## 3.1 Spatial anchors / geometry (practical heuristic)

Define a minimal **scene map** of 2–4 stable relationships, then keep it consistent whenever viewpoint or blocking changes:

- **World-space:** `the window stays behind the desk`; `the chair remains against the left wall`; `the doorway is opposite the sofa`.
- **Frame-space:** `the desk appears in the right foreground`; `the character enters screen left`; use this only for the relevant camera angle.
- **Body-space:** `her right hand picks up the cup` (different from screen right).
- **Depth/contact:** `the table remains between the woman and the window`; `the cup stays on the tabletop until she lifts it`.

```text
<Picture 3> owns the room geometry: a window behind the desk, the door on the adjacent wall.
The desk remains between the seated woman and the window as the camera trucks right.
She reaches for the single ceramic cup on the desk and lifts it from the tabletop.
```

Keep stable world-space relationships through camera movement and between shots; update apparent screen left/right when the camera angle reverses. Prefer one clear camera path over simultaneous viewpoint changes for scenes requiring precise geometry. If the layout is essential, use a dedicated environment/multi-view or composition reference rather than a longer prose inventory. **These are semantic anchors, not a 3D scene constraint system:** geometric drift can persist despite correct prompting.

# 4. Base schemas

## 4.1 T2VA / I2VA / FL2VA / L2VA

```text
integrated_multimodal_description:
[Shot 1] [style/format]. [initial composition + stable traits].
[chronological action]. [camera behavior]. [final state if needed].

[Shot 2] At 00:SS.mmm, the camera cuts to ...   # include timestamp for every subsequent shot

overall_soundscape:
[ambient + synchronized physical sound]

non_diegetic_music:
[music direction or N/A]
```

Mode anchors — preserve the official alignment instruction form when producing a strict H3 rewrite. **I2VA, FL2VA and L2VA: the alignment instruction occupies the entire first line, followed by exactly one empty line, then `integrated_multimodal_description:`** (no heading/preamble before the alignment line). T2VA has no alignment instruction and begins directly with the three core fields. In FL2VA/L2VA substitute the actual final shot index for `N` and format the effective video duration as `S.SS`, with **exactly two decimal places** (e.g. `8.00`, never `8` or `8.0`). This decimal requirement applies to **keyframe-alignment durations**; individual in-shot cut timecodes retain the `MM:SS.mmm` format.
- **I2VA first line:** `For the target video, at 0.00 seconds into the target video, <Picture 1> (from [Shot 1]) is fully referenced.` Then develop forward from that exact first frame.
- **FL2VA first line:** `How the reference pictures align with the target video — Picture 1 (from Shot 1) aligns with the 0.00-second mark of the target video; Picture 2 (from Shot N) aligns with the S.SS-second mark of the target video.` Use the actual final shot index and effective duration; describe **first-frame state → observable intermediate changes → progressively narrowing differences → last-frame state**. Make pose, object, camera and composition changes converge toward Picture 2 rather than merely describing two static images. FL2VA generally favors one continuous shot unless multiple shots are explicitly requested.
- **L2VA first line:** `How the reference pictures align with the target video — <Picture 1> (from [Shot N]) aligns with the S.SS-second mark of the target video.` Infer a plausible earlier state and converge continuously to the exact last frame.

For later shots, `[Shot 1]` has no timestamp; subsequent shots use increasing `At MM:SS.mmm` cut times. A cut should introduce new subject/space/state/viewpoint/time information; otherwise prefer camera motion. **The default editing transition is a direct `cut`** (`the camera cuts to` / `the shot cuts to`). Use `fade`, `wipe` or `cross-dissolve` **only on explicit user request**, not as interchangeable synonyms for a routine shot change. Avoid vague `transitions to` when a hard cut is intended.

## 4.2 Full Ref2VA

Use when several refs have different jobs:

```text
subject_definitions:
[define <Subject N> and each reference role]

summary:
[task type + relationship among refs]

retention_analysis:
[fully_preserved / partially_preserved / attribute_transfer / weak_reference]
[audio: fully_copy / partially_copy / reference / weak_reference]

detailed_description:
[1–2 English sentences establishing the overall target style]
[Shot 1] [playback-order target scene, action, camera, reference use, dialogue, final state]

overall_soundscape:
[ambient/physical sound]

non_diegetic_music:
[music or N/A]
```

For full-reference mode, establish the **target style once, in one or two English sentences before `[Shot 1]`**. Then describe each shot concretely. Do not repeat a long style stack in every shot unless the style itself changes.

`<Picture N>`, `<Video N>`, `<Audio N>` are concrete refs; `<Subject N>` is the reusable visible content unit (person/object/environment/clothing/style/action/pose/etc.). One `<Subject N>` may combine several assets when their roles are stated explicitly. `<Video N>` is for source/continuation/whole-video temporal structure; visible content extracted from a video still gets a `<Subject N>`.

The relationship markers above are **fixed English output values**, not prose to freely rename. Summary task-type prefixes are likewise controlled: `keyframe completion`, `reference generation`, `video editing`, `video continuation`, `audio reuse`, `audio reference`; combine applicable types with ` + `. `retention_analysis` says **what relationship survives**; `detailed_description` says **what happens** and where each reference takes effect.

**Reference-ownership audit:** each critical attribute in `subject_definitions` must have one clear owner; each `retention_analysis` marker must match the intended use, and each owner must appear in the actual shot where it matters. Markers describe **requested relationships**, not guaranteed fidelity. Do not add new ad-hoc sections to the six-field Ref2VA grammar.

# 5. Task-specific rules

## 5.1 Identity / small faces

Bind identity to `<Subject N>` and a specific picture; preserve only key facial/hair/costume traits. Reference resolution helps only until reference representation is adequate: if the face is tiny in the **target frame**, fix framing/screen area or use a separate refinement workflow rather than endlessly increasing reference size.

## 5.2 Motion transfer

Use video refs for the exact requested attributes (`walking rhythm`, `hand motion`, `camera timing`) and explicitly narrow unwanted source environment/style when necessary. Fast short events should be stated in text because semantic video understanding is sparsely sampled relative to dense VAE motion conditioning.

**Repeated `<Video 1>` references — exploratory hypothesis (not an official control token):** mentioning the same reference repeatedly *may* influence which source-to-target relationships H3 forms. It is **not** established that each text mention creates an independent temporal binding. Source bleed may manifest not only as copied source fragments, but also repeated motions, blended action stages or unintended transfer of camera path, surroundings, composition, wardrobe or other video properties. One precise reference may suffice; **do not ban repetition categorically** if each mention has a deliberate role.

Distinguish two prompting operations:

1. **Repeated textual citation:** `<Video 1>` is named again when a later shot needs its walking rhythm. This restates ownership but does **not by itself** explicitly request that a motion event replay.
2. **Explicit motion reuse:** `In [Shot 3], apply the same two-step shoulder turn from <Video 1> again, after the character pauses; keep the target setting and camera path unchanged.` This requests a second occurrence of the motion as a distinct event.

**Short-reference-as-motif hypothesis:** a single short source movement may be reusable at multiple points in a longer target clip (for example, the same gesture near its opening and ending). Test this with a fixed-seed A/B: one initial reference mention vs. repeated mention vs. an explicit second motion-reuse instruction; compare actual event count, identity, scene, and camera retention. More text mentions do not guarantee additional motion cycles, and overpacking a short timeline can merge or drop events. See `MiniMax_H3_prompting_deep_v4.md` §6.5 for an applied style/motion example.

## 5.3 Video editing / object replacement

Treat the source video as the temporal plate. Preserve background, camera path, lighting, non-target objects and source timing; replace only the target identity/object. If exact source audio matters, request preservation/reuse rather than “similar” regenerated audio.

## 5.4 FL2VA long-form continuation

When every segment has a new last-frame anchor, prompt **ongoing motion**, not artificial settling into the endpoint. The anchor already enforces the end. Preserve motion/camera continuity and avoid critical dialogue/story beats in the last few frames if the workflow may trim a frozen tail.

## 5.5 Arbitrary-video continuation

A masked imported prefix is the actual past of the target timeline. Prompt only the future: `Continue directly ... no temporal reset/cut`, preserving identity, clothing, camera rhythm, geometry and ambience. Do not describe the prefix as an example/reference clip.

## 5.6 Fixed soundtrack / segmented music videos

When a master soundtrack is authoritative, refer to the exact supplied timeline slice and preserve its rhythm, instrumentation, vocal timing and phrase boundaries. Independent short clips require explicit re-anchoring of continuity-critical wardrobe/props/hairstyle.

## 5.7 Sprite/game animation (community recipe)

H3 can synthesize one short motion cycle; frame selection, cadence, transparency, loop seam and final sprite-sheet layout are post-production. Keep one clip to one action (`idle`, `walk`, `attack`, etc.). For a loop, a practical FL2VA recipe uses the same neutral image as both first and last anchor; prompt the natural cycle, not a forced stop.

## 5.8 Complex physical interactions / staged action (practical heuristic)

Describe **starting state → visible cause → contact/transfer → physical consequence → resulting state** in playback order. Limit each short clip to one primary interaction chain; use 2–4 distinct stages only when the duration and framing can show them. Make props persist as identifiable single objects throughout the action.

```text
The woman holds the open coat by its collar. She slides her right arm into the near sleeve;
the fabric follows the arm over her elbow. She brings the coat across her shoulders,
then pulls the left lapel into place. The coat hangs naturally from both shoulders.
```

Prefer `hand touches handle → grip closes → door rotates on hinges → hand releases` over `opens the door realistically`. Define clear hand/object ownership and contact surfaces, and express a resulting visible change. **Do not** stack multiple independent difficult interactions (garment transfer, pouring liquid and turning while orbiting the camera) into the same few seconds. If geometry fails, simplify pose/camera, split the action, use a better anchor or composite the result rather than adding an ever-longer physics lecture. This is prompt sequencing, **not** a physics-engine guarantee.

## 5.9 Character sheets, multiview references and storyboards

Treat these as **different reference jobs**, not interchangeable image descriptions:

1. **Character sheet (identity/outfit):** give the entire sheet its own `<Picture N>` and define a reusable `<Subject N>`. Describe the panels (`front portrait`, `three-quarter profile`, `full-body back view`) and point the shot at the relevant view; specify whether outfit comes from the sheet or another source. A panel description is natural language, **not** a separate machine-addressable image; crop into separate images when a particular view must dominate.
2. **Multi-view environment/object sheet (geometry):** use one picture to own consistent shape/material and world layout from several views. Explicitly distinguish plan/top/front/detail views; name 2–4 spatial features that must remain invariant. Avoid borrowing placeholder colors or unrelated background from the sheet.
3. **Storyboard/composition reference:** treat rough panels as a plan for framing, actor positions, relative scale and shot order, usually `weak_reference` if only broad blocking should transfer. Match a panel to its shot, and keep detailed identity/style from separate references. If a specific picture must be the literal first/last frame, use the corresponding keyframe mode rather than a vague storyboard hint.

```text
<Picture 2> is a three-panel character sheet of <Subject 1>: a front-face close-up,
a left-side profile, and a full-body view showing the same blue jacket.
<Picture 3> is a rough storyboard for [Shot 1]: the character stands in the left
foreground while the doorway occupies the right background. It supplies blocking,
not sketch linework or character identity.
```

For crowded sheets with tiny figures or ambiguous panels, simplify to **one composition per shot** or split the sheet; when arrows, labels and grids are unnecessary, remove them from visual inputs to reduce possible leakage into the output. In Ref2VA, define references in `subject_definitions`, express their preservation scope in `retention_analysis`, and cite them in `detailed_description` at the relevant shots. Neither character sheets nor storyboards guarantee exact identity/pose/geometry.
# 6. Failure diagnosis / self-check

**First diagnose the failure type:** (a) contradictory/underspecified prompt, (b) inadequate/conflicting reference, (c) audio/timing overload, (d) model or workflow limitation. A correct syntax does **not** guarantee exact compliance. Reports below are practical heuristics, not confirmed universal failure rates or official fixes.

| Observed failure | First prompt/reference correction | If it persists |
|---|---|---|
| Identity or small-face drift | Give face/hair a single owner; preserve a few diagnostic traits; make face larger in target frame | Improve/crop reference, change framing, or refine face separately; more reference pixels alone may not fix a tiny target face |
| Clothing or color inherited from wrong source | Separate identity, outfit and style owners; remove conflicting cues | Use a dedicated wardrobe/style reference or generate segments with consistent anchors |
| Furniture moves / room geometry changes | Fix 2–4 world-space anchors and one camera path; name environment owner | Use a layout/keyframe reference, simplify camera/blocking or split shots; don't keep stacking geometry adjectives |
| Extra object, duplicated accessory or bad contact | State one object's initial location, ownership, contact and resulting location | Reduce simultaneous interactions, shorten the action or handle the object in a separate shot/post-process |
| Garment/body penetration, implausible physics | Describe cause → contact → consequence in observable stages | Break into shorter actions, change framing or composite; H3 does not simulate rigid/cloth physics deterministically |
| Dialogue too fast, clipped, repeated or unsolicited | Fit the transcript to the shot; separate speakers and listening beats; verify language tags and line endings | A/B without standalone voice reference; use fixed external speech + validation/postproduction when exact text matters |
| Speaker's voice migrates to other character | Pair `(Sx)` with the visible `<Subject N>` and each actual line; keep turns unambiguous | Produce speech separately per character and synchronize; speaker labels alone cannot ensure voice isolation |
| SFX, ambience or score placed incorrectly | Put local synchronized sound in shot; ambience in `overall_soundscape`; score only in `non_diegetic_music` | Use copied audio stems or mix externally for sample-accurate results |
| Visual style changes between cuts | Specify linework/material, palette and animation cadence; fix style owner | Re-anchor references per independent segment and use postproduction consistency pass |
| Action skipped, rushed or mixed in a short clip | Reduce independent beats and preserve cause → action → consequence ordering | Split the scene or extend local duration where supported; avoid compensating with more adjectives |
| Long clip loops an action or stalls | Add a small number of distinct, achievable developments or state changes | Segment the timeline/re-anchor; check local duration and conditioning |
| Unwanted movement, camera or setting leaks from `<Video 1>` | Narrow its job to one specified motion attribute; distinguish restatement from explicit motion replay | A/B a single citation against a targeted second application and inspect reference bleed |

**Escalation order:** resolve contradictions → tighten one observable causal instruction → correct/replace the reference → simplify action/camera/shot → switch workflow or post-production. Do not reflexively lengthen a prompt after repeated identical failures.

Before returning a prompt verify: correct mode; **single owners for critical ref attributes**; all labels bound; first-line alignment + one blank line for I2VA/FL2VA/L2VA; `S.SS` alignment duration; `cut` unless a different edit is requested; English instructions; literal dialogue/text preserved; voiceover closed-lips instruction immediately after its `<d>`; speech fits timeline and speaker IDs follow first vocal appearance; chronological action and causal contact; event complexity appropriate for duration; explicit world/frame/body coordinates when needed; coherent camera; `overall_soundscape` as one 1–4-sentence paragraph; instrumental/rhythmic/dynamic score parameters when score is requested; reference ownership and any intentional video-motif reuse; style anchors across independent segments; continuation without reset; no duplicated or contradictory instructions; interface-specific limits checked separately from local capabilities.

# 7. Optional H3 prompt embeddings

ComfyUI `v0.34.0+` supports normal `embedding:minimaxh3_*` syntax. Loading is confirmed; stable per-embedding semantics/strength/timing/interactions are not documented. Treat embeddings as optional A/B conditioning, never as replacements for observable scene/action/camera/audio instructions, and never place them inside literal `<d>...</d>` or visible text.

**Mode caveat:** an open ComfyUI user-support report finds `minimaxh3_bullet_time` and some other packaged embeddings visibly effective with reference conditioning but apparently ignored in pure T2V at fixed seed/settings. This is not yet a proven bug or contract; A/B embeddings in the **actual target mode** rather than assuming equal strength across T2VA and Ref2VA/I2VA.

# 8. Verification sources

Official style-specific H3 skills are **production recipes**, not additional model syntax. Use them as evidence for style construction, continuity and shot-planning heuristics; keep `h3-prompt-writing` as the authoritative prompt-format source.

- https://github.com/MiniMax-AI/cli/blob/main/skill/h3-video/SKILL.md — MMX CLI-specific 7,000-character cap and input limits
- https://github.com/MiniMax-AI/cli/blob/main/skill/h3-video/references/h3-video.md — documented media preflight and hosted/local-path distinction
- https://huggingface.co/MiniMaxAI/MiniMax-H3/blob/main/README.md — official model-card duration and reference specifications
- https://github.com/MiniMax-AI/MiniMax-H3/tree/main/skills/h3-prompt-writing
- https://github.com/MiniMax-AI/MiniMax-H3/blob/main/skills/README.md
- https://github.com/MiniMax-AI/MiniMax-H3/blob/main/skills/h3-prompt-writing/references/base-en.txt
- https://github.com/MiniMax-AI/MiniMax-H3/blob/main/skills/h3-prompt-writing/references/ref-en.txt
- https://github.com/MiniMax-AI/MiniMax-H3
- https://github.com/Comfy-Org/ComfyUI/releases/tag/v0.34.0
- https://github.com/Comfy-Org/ComfyUI/pull/15808
- https://huggingface.co/Comfy-Org/MiniMax-H3/tree/main/embeddings
- https://huggingface.co/MiniMaxAI/MiniMax-H3/discussions/32
- https://huggingface.co/MiniMaxAI/MiniMax-H3/discussions/64
- https://github.com/MiniMax-AI/MiniMax-H3/issues/17
- https://github.com/Comfy-Org/docs/blob/main/tutorials/video/minimax/minimax-h3-prompt-guide.mdx
- https://github.com/MiniMax-AI/MiniMax-H3/blob/main/skills/3d-animation-short-generator/references/storyboard-guidelines.md
- https://github.com/MiniMax-AI/MiniMax-H3/issues/82
- https://github.com/MiniMax-AI/MiniMax-H3/issues/84
- https://github.com/MiniMax-AI/MiniMax-H3/issues/95

**Evidence status:** MiniMax skills/guide define official formats; the MMX CLI and official model card document **their own** supported limits; ComfyUI guidance provides implementation-specific prompting advice. Chronological adherence, event-density failures and repeated `<Video 1>` interpretation/reuse are **practical observations or testable hypotheses**, not guaranteed model-wide behavior. For the expanded style/motion reference discussion, see `MiniMax_H3_prompting_deep_v4.md`.
