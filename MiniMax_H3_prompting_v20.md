# MiniMax H3 — Prompting Knowledge

**Version:** 20.0
**Checked:** September 16, 2026
**Purpose:** compact AI-facing rules for writing/revising H3 prompts. Inference, loaders, VRAM, schedulers and acceleration belong in `MiniMax_H3_knowledge_v31.md`.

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

## 0.2 References

Assign explicit roles: e.g. `Picture 1 = face/hairstyle`, `Video 1 = walking rhythm + camera timing`, `Audio 1 = voice timbre only`. A reference may supply multiple related attributes, but state them.

## 0.3 Timing, density and long clips

- Prefer chronological prose to micro-timing.
- Match the described timeline to the requested output duration; the current official prompt-writing skill frames ordinary generation around **4–15 s** clips.
- Timing matters → exact timecode (`At 00:04.000 ...`). Timing does not matter → no number.
- Avoid `about 2 s`, `roughly halfway`, etc.
- Action density: `4–6 s` ≈ one main action; `7–10 s` ≈ 1–2 stages; `11–15 s` ≈ 2–4 simple stages.
- ~30 s is technically possible but locally less reliable: more drift, repetition and weakened late prompt adherence. Prefer short semantic chunks + continuation/re-anchor.
- Community music-video practice suggests ~7 s as a useful reroll A/B, **not** an H3 optimum; re-anchor wardrobe/accessories across independent clips.

## 0.4 Prompt economy, positive-first constraints and negatives

For T2VA/I2VA/FL2VA/L2VA, default to **short + specific + chronological + consistent**. Prefer concrete observable visual/audio instructions over abstract praise or mood filler. Reinforce a repeatedly missed effect only with mutually compatible descriptions of the same target (motion → physical consequence → visible result).

**Positive-first rule:** say what should happen, what should remain visible, and what physical/visual mechanism should be present. Rewrite exclusions into a positive target whenever possible. Example: prefer `her gaze remains fixed on the camera` to `do not look away`; prefer `matte clay with visible fingerprints and stepped stop-motion` to a broad `no CGI`.

Use negative wording only as a **last-resort disambiguator** when (a) two plausible interpretations compete, (b) a failure has been observed repeatedly, or (c) preserving a critical reference property requires an explicit exclusion. Keep it to one short local contrast when possible: `stepped stop-motion, not smooth CG`. Never use generic negative blacklists.

**Ref2VA exception:** the official full-reference guide wants `detailed_description` detailed and explicit, not aggressively compressed. For generation tasks it is normally **350–500 English words**; dialogue-heavy content should fit the spoken timeline instead of chasing a word count, and editing descriptions scale with source complexity. Each shot should explicitly cover the current composition, subject appearance/position, environment/lighting, action/state change, camera, current sound, and where referenced content takes effect.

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

# 2. Audio, dialogue and visible text

H3 generates video and audio jointly. Separate:
1. diegetic speech/actions;
2. overall ambience/physical sound;
3. non-diegetic music.

Specify source, texture, loudness, onset/fade, synchronization and stereo position when useful. If no score is wanted:

```text
non_diegetic_music:
N/A
```

Use stable speaker IDs `(S1)`, `(S2)`; use `(S1,S2)` when already-numbered speakers vocalize together. Dialogue format:

```text
The woman with a calm, low voice (S1) says: <d>[Russian] Я вернусь до рассвета.</d>
```

Inside `<d>` keep only language tag + the spoken words. Preserve requested wording and language. For unintelligible source-audio spans in Ref2VA, use `[unclear]` instead of guessing.

**Official service syntax:**
- voiceover: use the exact phrase `says in an off-screen voiceover`, then explicitly state that the corresponding on-screen character's lips remain completely closed;
- speech/dialogue crossing a cut: use `<scenetrans>` at the connecting points **and** state that the audio continues across the cut;
- speech truncated by the video ending: use `<cutoff>`.

Keep speaker IDs stable across all actual vocal events. These tags/phrases are closer to format-level H3 syntax than ordinary descriptive prose and should not be casually paraphrased away.

**Voice-reference limitation:** `<Audio N>: reference` is valid syntax, but community evidence shows timbre-only transfer can replay source content or fail; synchronized audio reuse/lip-sync is more reliable. Multi-speaker voice identity can bleed even when visual subject binding is correct. Treat speaker labels as instructions, not guarantees.

Visible text must be quoted exactly and kept in its requested language; distinguish text that must appear from descriptive prose.

# 3. Preserve constraints

Preserve only diagnostic traits: face shape, hairstyle, signature garment/jewelry; exact product proportions/logo/material; room geometry/window positions/camera angle. Long inventories dilute priority.

# 4. Base schemas

## 4.1 T2VA / I2VA / FL2VA / L2VA

```text
integrated_multimodal_description:
[Shot 1] [style/format]. [initial composition + stable traits].
[chronological action]. [camera behavior]. [final state if needed].

[Shot 2] At 00:SS.mmm, the camera cuts to ...   # only when a timed cut is needed

overall_soundscape:
[ambient + synchronized physical sound]

non_diegetic_music:
[music direction or N/A]
```

Mode anchors — preserve the official alignment instruction form when producing a strict H3 rewrite:
- **I2VA first line:** `For the target video, at 0.00 seconds into the target video, <Picture 1> (from [Shot 1]) is fully referenced.` Then develop forward from that exact first frame.
- **FL2VA first line:** `How the reference pictures align with the target video — Picture 1 (from Shot 1) aligns with the 0.00-second mark of the target video; Picture 2 (from Shot N) aligns with the S.SS-second mark of the target video.` Use the actual final shot index and effective duration; describe a continuous path and land on Picture 2. FL2VA generally favors one shot unless multiple shots are explicitly requested.
- **L2VA first line:** `How the reference pictures align with the target video — <Picture 1> (from [Shot N]) aligns with the S.SS-second mark of the target video.` Infer a plausible earlier state and converge continuously to the exact last frame.

For later shots, `[Shot 1]` has no timestamp; subsequent shots use increasing `At MM:SS.mmm` cut times. A cut should introduce new subject/space/state/viewpoint/time information; otherwise prefer camera motion.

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

# 5. Task-specific rules

## 5.1 Identity / small faces

Bind identity to `<Subject N>` and a specific picture; preserve only key facial/hair/costume traits. Reference resolution helps only until reference representation is adequate: if the face is tiny in the **target frame**, fix framing/screen area or use a separate refinement workflow rather than endlessly increasing reference size.

## 5.2 Motion transfer

Use video refs for the exact requested attributes (`walking rhythm`, `hand motion`, `camera timing`) and explicitly reject unwanted source environment/style when necessary. Fast short events should be stated in text because semantic video understanding is sparsely sampled relative to dense VAE motion conditioning.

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

# 6. Failure filter / self-check

Before returning a prompt verify: correct mode; explicit ref roles; English instructions; literal dialogue/text preserved; chronological action; explicit coordinate frame when direction matters; reasonable action density; exact timecodes only when needed; coherent camera; explicit audio; minimal preserve/negative constraints; continuation without reset; no duplicated or contradictory instructions.

# 7. Optional H3 prompt embeddings

ComfyUI `v0.34.0+` supports normal `embedding:minimaxh3_*` syntax. Loading is confirmed; stable per-embedding semantics/strength/timing/interactions are not documented. Treat embeddings as optional A/B conditioning, never as replacements for observable scene/action/camera/audio instructions, and never place them inside literal `<d>...</d>` or visible text.

**Mode caveat:** an open ComfyUI user-support report finds `minimaxh3_bullet_time` and some other packaged embeddings visibly effective with reference conditioning but apparently ignored in pure T2V at fixed seed/settings. This is not yet a proven bug or contract; A/B embeddings in the **actual target mode** rather than assuming equal strength across T2VA and Ref2VA/I2VA.

# 8. Verification sources

Official style-specific H3 skills are **production recipes**, not additional model syntax. Use them as evidence for style construction, continuity and shot-planning heuristics; keep `h3-prompt-writing` as the authoritative prompt-format source.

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
