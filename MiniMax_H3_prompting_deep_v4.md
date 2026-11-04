# MiniMax H3 — Prompting Deep Style Knowledge

**Version:** 4.0  
**Checked:** November 1, 2026  
**Purpose:** evidence-ranked style knowledge for MiniMax H3 prompt construction. This file answers **which visual/style families are actually documented or publicly reproduced on H3, what wording appears to matter, and what failure modes are style-specific**.  
**Companion:** `MiniMax_H3_prompting_v22.md` remains the authoritative compact prompt-format/routing guide, including keyframe alignment, audio structure, temporal density and interface-specific limits. This file expands style, temporal behavior and video-reference caveats; it does not replace the base H3 schema.

## 0. Evidence vocabulary

Use these labels when making claims:

- **official-guide** — explicitly named or instructed in MiniMax's H3 prompt-writing guide.
- **official-skill** — a production recipe shipped in `MiniMax-AI/MiniMax-H3/skills/`.
- **official-showcase** — a published MiniMax H3 example/use case with a visible result; exact prompts may be mirrored by curated community repositories.
- **community-reproduced** — public H3 prompt/workflow plus visible result, or repeated independent reproduction.
- **community-report** — useful observation without a controlled A/B.
- **hypothesis** — plausible style advice not independently established on H3.

Confidence shorthand:

- **A** — strong H3-specific evidence; safe default when requested.
- **B** — useful H3-specific evidence, but narrower or mostly community-derived.
- **C** — exploratory; do not recommend as a model-specific strength without an A/B.

### Critical interpretation

H3 does **not** expose a known closed whitelist of style trigger tokens. The official prompt guide names common style expressions, but the model is trained to follow **natural-language audiovisual descriptions**. Treat style names as semantic anchors, not magic tokens.

The strongest style prompt is usually:

```text
style/medium
+ material/rendering traits
+ lighting/palette
+ composition/depth/lens language
+ motion/animation cadence
+ optional era/post-process texture
```

Use only the dimensions that actually define the target look. Three to six orthogonal traits are usually stronger than ten near-synonyms.

---

# 1. Official baseline style vocabulary

The official H3 base prompt guide explicitly lists these common styles:

```text
Cinematic
live-action
2D-animated
3D CG
claymation
watercolor
vintage film
```

This is the highest-confidence **base vocabulary**. It is not a promise that each word has equal strength, nor that these are the only supported styles.

Official placement rule:

```text
[Shot 1] [overall style], [initial composition] ...
```

For full Ref2VA, establish the target style once in one or two English sentences before `[Shot 1]`, then describe the shots concretely. Do not repeat a long style stack in every shot unless the style changes.

---

# 2. H3 style matrix

| Style family | H3 evidence | Confidence | What tends to make the style visible | Main caveat |
|---|---|---:|---|---|
| **Live-action / cinematic** | official-guide + official examples + MiniMax launch use cases | **A** | photographic lighting, physical materials, shot size, lens/depth cues, controlled camera, natural motion | `cinematic` alone is too generic |
| **35mm / vintage / analog film** | official-guide + official fashion/brand examples | **A** | film grain, halation, restrained grade, gate weave/jitter, light leaks only when appropriate | too many VHS/glitch effects can hide identity |
| **2D animated / cartoon** | official-guide + community H3 cartoons | **A-** | linework, flat/cel shading, painted backgrounds, simplified shapes, animation cadence | broad label; needs a specific drawing/animation grammar |
| **1990s hand-drawn cel anime** | official-style examples/mirrors + strong Reddit reproduction/tutorial | **A-** | traditional cel animation, painted backgrounds, visible linework, cel shading, analog texture, lower-frame-rate animation language | H3 may produce 12-fps-like duplicate cadence even in a 24-fps file |
| **Stylized 3D / feature animation** | official-guide + official `3d-animation-short-generator` skill | **A** | sculpted shape language, readable silhouettes, material detail, SSS, expressive acting, squash/stretch, clear animation timing | avoid mixing photoreal anatomy with cartoon proportions |
| **Chinese-inspired 3D / xianxia** | published H3 showcase prompt/output mirror | **B+** | layered costume materials, cinematic volumetric light, solemn palette, close-up face strategy, flowing cloth/hair | specialized recipe; not a universal 3D default |
| **Claymation / plasticine stop motion** | official-guide + public H3 clay examples | **A-** | fingerprints, tool marks, sculpted sets, material deformation, slightly stepped motion | `clay` alone can collapse into smooth plastic-looking CG |
| **Papercraft stop motion / layered diorama** | official H3 style skill | **A** | visible paper fibers/cut edges/thickness, real layer shadows, macro miniature photography, multi-plane parallax, stepped hinged motion | must state physical paper mechanics; otherwise looks like flat illustration or smooth CG |
| **Paper collage / halftone / zine cutout** | official H3 style skill + official cyber-grunge language | **A** | cut-paper layers, torn edges, halftone, print misregistration, photocopy texture, tactile SFX, limited palette | dense collage can overwhelm subject hierarchy |
| **Watercolor** | official-guide | **B+** | paper grain, pigment bleed, edge pooling, translucent washes, wet-on-wet transitions | fewer strong public H3 A/B examples than animation/film families |
| **Hand-drawn luminous animation + live action** | official H3 skill + published H3 example + community reproduction | **A** | real photographic space, rough glowing/crayon/chalk strokes, physical contact, continuous morph, handheld camera lag | polished CG language weakens the intended hand-made overlay |
| **Cyber-grunge / dark-pop / late-90s zine fashion MV** | published H3 showcase + official MV skill | **A** | scanned magazine texture, grain, halftone, rough print edges, scan offsets, VHS/CCTV interruptions, hard cuts, beat-reactive typography | keep glitches bounded so face/identity stays readable |
| **Premium minimalist / Apple-like product film** | official H3 product-ad skill; H3 is its default video model | **A** | negative space, controlled rim/edge highlights, faithful product material/color, slow precise product motion, short copy, clean background | `Apple-style` must not recolor the product or invent fake tech UI |
| **Brand film / commercial product cinematography** | MiniMax launch positioning + official skills/examples | **A** | verified product identity, hero geometry, controlled highlights, purposeful beat structure, stable palette, concise typography | protect product shape/color before adding style |
| **Motion poster / editorial typography** | official MiniMax use case + published H3 examples + community H3 tests | **A** | clear hierarchy, large display text, strong grid, limited palette, type-on/slide/scale events, stable final hold | short display text is much safer than microtext/data-heavy layouts |
| **UI/UX / interactive product page / game menu** | official MiniMax use cases + published H3 examples + official co-op skill | **A-** | high-contrast hierarchy, negative space, coherent icon/material language, explicit scroll/hover/menu interactions | generated text/data can still be wrong; treat exact UI copy as a fidelity risk |
| **Live-action + voxel / 3D pixel-art hybrid** | published H3 reference/editing example | **B+** | explicitly preserve live-action environment while transforming selected objects only; voxel blocks + physically consistent shadows/light | stronger with reference/editing than as an unconstrained T2V style |
| **Comic-book / superhero cartoon** | public H3 creator examples | **B** | bold clean outlines, crisp silhouettes, vivid limited palette, speed lines, impact frames, readable exaggerated action | less official evidence than cel anime/3D/paper styles |
| **Frutiger Aero** | community-reproduced H3 prompt/output | **B** | glossy optimistic tech, bright sky/water/foliage, organic futuristic architecture, clean glass-like surfaces | one clear public reproduction is not a universal H3 specialty |

### Practical ranking

For a style-sensitive job with no external style reference, prefer:

```text
Tier 1:
live-action/cinematic
analog/vintage film
stylized 3D
claymation
papercraft
paper collage
hand-drawn/live-action fusion
cyber-grunge MV
premium product film
motion-poster / typography / UI

Tier 2:
90s cel anime
watercolor
voxel/pixel hybrid
comic-book cartoon
Frutiger Aero
specialized xianxia 3D
```

`Tier 2` does **not** mean weak. It means the public evidence is narrower, more mode-dependent, or has a known style-specific caveat.

---

# 3. Style recipes that transfer well to H3 prompts

These are **original compact recipes derived from the evidence**, not copied official prompts.

## 3.1 Photoreal cinematic

Use:

```text
Live-action, cinematic.
Natural skin and physically plausible materials.
Controlled practical/key lighting with realistic falloff.
Shallow or moderate depth of field appropriate to the shot.
Natural body mechanics and restrained camera movement.
Fine filmic texture rather than synthetic sharpness.
```

Good strengthening terms:

```text
natural lighting
practical light sources
soft highlight roll-off
subtle atmospheric depth
realistic motion blur
restrained color grade
fine 35mm grain
```

Avoid generic stacks such as:

```text
cinematic, epic, masterpiece, ultra realistic, 8k, award-winning
```

Those words consume prompt priority without defining the actual image.

## 3.2 Vintage / 35mm / analog fashion film

Useful grammar:

```text
35mm analog fashion film,
fine grain and soft highlight halation,
restrained color,
subtle gate weave,
occasional light leak,
slight handheld or observational camera behavior.
```

For more aggressive cyber-grunge:

```text
scanned late-1990s / early-2000s magazine texture,
photocopy grain,
halftone dots,
rough print edges,
small scan offsets,
brief VHS/CCTV interruptions,
hard cuts triggered by musical impacts.
```

Rule: glitches should be **events**, not a permanent full-frame destruction layer.

## 3.3 1990s hand-drawn cel anime

Strong community wording pattern:

```text
authentic 1990s hand-drawn anime,
traditional cel animation,
painted backgrounds,
visible ink linework,
flat cel shading,
slight brush texture,
subtle analog film feel,
limited-animation cadence with clear key poses.
```

For motion:

```text
strong readable key poses
held drawings between accents
speed lines only during impacts
painted background remains stable
character linework stays consistent
```

Do **not** assume that adding `smooth 24 fps` will force true unique-frame 24-fps animation. A Hugging Face report finds anime outputs can behave like ~12-fps material duplicated into a 24-fps file.

If smoothness matters more than anime cadence, A/B:
1. direct anime generation;
2. a more realistic motion pass followed by style transfer;
3. post VFI/interpolation.

## 3.4 Stylized feature-quality 3D

Official H3 skill language strongly favors **shape + material + acting**, not just `Pixar-like`.

Use:

```text
stylized high-end 3D animation,
large readable silhouettes and simplified geometric proportions,
sculpted hair/fur clumps with fine edge detail,
warm subsurface skin response,
soft tactile materials,
expressive brows/eyes/mouth,
clear line of action,
anticipation, squash and stretch,
fast but readable animation timing.
```

Separate:
- **character design style**;
- **material response**;
- **acting style**;
- **motion timing**.

This is much more reliable than only saying `3D cartoon`.

## 3.5 Claymation / plasticine

Use physical evidence of the medium:

```text
claymation / plasticine stop motion,
visible fingerprints and tool marks,
hand-sculpted miniature set,
slightly uneven clay surfaces,
soft studio light on matte clay,
small stepped changes between poses,
subtle settling and deformation after impacts.
```

For transformations:

```text
the same lump of clay continuously reshapes;
material volume is conserved;
fingerprint/tool texture remains visible through the morph.
```

Failure diagnostic:

```text
smooth glossy surfaces + perfectly fluid CG motion
= style drift toward ordinary 3D
```

## 3.6 Papercraft stop motion

High-value H3-specific descriptors from the official skill:

```text
handmade papercraft stop motion,
miniature layered diorama,
visible cardstock thickness,
paper fibers, folds, seams and cut/torn edges,
real drop shadows between layers,
foreground / midground / background planes,
macro miniature photography,
2.5D parallax,
stepped hinged-joint motion,
paper pieces settle after each movement.
```

Add physical mechanisms when appropriate:

```text
pull tabs
sliders
rotating paper discs
folds opening
paper hinges
layered occlusion
```

Negative contrast:

```text
not smooth plastic CG
not merely a paper texture mapped onto 3D objects
```

## 3.7 Paper collage / zine / halftone

Use:

```text
tactile paper collage,
cut and torn paper layers,
photocopy grain,
halftone dots,
rough ink edges,
slight print misregistration,
limited graphic palette,
foreground pieces physically occlude background layers,
stepped stop-motion repositioning.
```

For editorial/cyber-grunge:

```text
scanned indie-magazine texture
asymmetric collage
rough type blocks
hard cuts
beat-reactive layout changes
```

Preserve a clear subject hierarchy; H3 can follow dense design instructions, but visual overload increases drift.

## 3.8 Watercolor

The official guide names `watercolor`, but better definition is:

```text
watercolor animation,
visible cold-press paper grain,
translucent layered washes,
soft pigment bleeding at wet edges,
darker pigment pooling along contours,
occasional dry-brush texture,
background forms dissolve into pale washes,
motion changes the painted shape without becoming glossy CG.
```

If the result becomes generic pastel illustration, strengthen **medium physics** rather than adding more mood adjectives.

## 3.9 Hand-drawn luminous animation in live action

Use two distinct layers:

```text
real live-action environment with imperfect phone-camera behavior
+
flat rough hand-drawn luminous creature/effect
```

Then define interaction:

```text
rough glowing crayon/chalk strokes
visible wobbling line texture
the drawn form physically contacts a real hand/object
contact point remains spatially locked
the drawn entity morphs continuously rather than being replaced
camera reacts slightly late while following it
```

This style works because the prompt explains **which layer stays photographic** and **which layer is drawn**.

## 3.10 Premium minimalist product film

Official product skill indicates H3 is particularly useful for clean premium close-ups, negative space and product-film camera language.

Use:

```text
premium minimalist product film,
clean negative-space composition,
faithful product body color and material,
controlled edge/rim highlights,
simple non-reflective background,
precise slow product rotation or mechanism action,
one hero angle at a time,
restrained typography,
stable product closing frame.
```

Useful variants:

```text
white-tech
dark rim light
brand-color field
light lifestyle scene
```

Critical constraint:

```text
preserve the real product body color, accent color, material tint and finish
```

Do not let `Apple-like` silently mean `make the object white/silver`.

## 3.11 Motion poster / typography / editorial design

H3 has unusually strong public evidence for posters, title sequences, product pages, typography and graphic layouts.

Use:

```text
editorial motion poster,
clear grid and hierarchy,
large readable display typography,
limited palette,
one dominant hero object,
type-on / slide / scale events described in playback order,
negative space around copy,
stable final hold.
```

Text reliability rules:

```text
prefer short display copy
one main text event at a time
avoid tiny paragraphs and dense legal copy
quote exact text that must appear
hold the final layout long enough to read
```

Community pseudo-image tests report good layout/palette/icon/typography understanding, but also spelling mistakes, fake microtext and inaccurate chart data. Treat exact data visualization as a verification task, not a model guarantee.

## 3.12 UI/UX / product landing page

Useful recipe:

```text
premium interactive product-page motion design,
oversized readable typography,
clear hierarchy and negative space,
one coherent material/palette system,
explicit scroll direction,
explicit hover/scale/color-inversion interaction,
product remains the visual focus,
UI movement follows a logical navigation sequence.
```

For game UI, keep icon/material/type languages mutually consistent. The official co-op skill explicitly treats selected style as controlling rendering medium, body proportion, facial stylization, costume/material treatment, lighting response, animation style, typography and icon language.

## 3.13 Live action + voxel/pixel hybrid

This works best as **localized style transformation**:

```text
preserve the environment and people as photoreal live action;
transform only [selected objects] into 3D pixel-art / voxel-block forms;
preserve their original trajectories and contact;
voxel objects still cast and receive physically consistent scene light and shadows.
```

Do not say only `make it Minecraft style` if the intended result is a hybrid. Explicitly state what **must remain live action**.

## 3.14 Frutiger Aero

Community-reproduced starting grammar:

```text
Frutiger Aero aesthetic,
optimistic early-2000s futurism,
bright blue/green environmental palette,
glossy clean surfaces,
lush foliage and water,
organic futuristic architecture,
soft luminous daylight,
friendly transparent/glass-like interface accents.
```

Evidence is real but limited; use as a B-tier starting point and A/B against a more explicit description without the label.

---

# 4. Style prompting rules that matter more than the style name

## 4.1 Name the medium, then describe its physics

Weak:

```text
claymation
```

Better:

```text
claymation with fingerprints, tool marks, hand-sculpted miniatures and stepped stop-motion movement
```

Weak:

```text
watercolor
```

Better:

```text
watercolor on visible paper grain with pigment bleed, translucent washes and edge pooling
```

Weak:

```text
anime
```

Better:

```text
1990s hand-drawn cel anime with painted backgrounds, ink linework, cel shading and limited-animation key poses
```

The repeated pattern is:

```text
style label -> visible material evidence -> motion evidence
```

## 4.2 Visual style and motion style are separate

A visually correct style can still move incorrectly.

Examples:

```text
papercraft + smooth spline-like CG motion     -> visually paper, temporally wrong
anime + hyper-fluid mocap                     -> drawing style may hold, animation language may not
claymation + perfectly continuous deformation -> becomes CGI clay
vintage film + sterile gimbal motion          -> image looks analog, camera does not
```

When motion is part of the style, prompt it explicitly.

## 4.3 Style lock should be global; shot instructions should be local

For multi-shot work:

```text
Global: one style / palette / material / rendering language.
Shot 1: local composition/action/camera.
Shot 2: new action/viewpoint; inherit global style unless changed.
```

Do not paste the same 80-word style paragraph into every shot. Repetition competes with action and timing. **Practical temporal tendency:** H3 often maps the order of described beats to playback order, but this is not a guarantee of precise timing or complete execution. In a short clip, too many independent beats can be skipped, hurried or blended; a longer clip with too little development can repeat motions or drift. **Plan the number, difficulty and dependencies of events before optimizing word count.** These are qualitative heuristics, not a hard words-per-second formula.

A routine shot change should be a direct `cut`; request `fade`, `wipe` or `cross-dissolve` only when the user actually wants that editing effect. For FL2VA, intermediate poses, object states and camera/composition changes should **progressively converge** on the designated final frame, not jump between unrelated static descriptions. See `MiniMax_H3_prompting_v22.md` §§0.3–0.5, 2.1–2.3 and 4.1 for timing, voiceover placement, sound fields, first-line spacing and `S.SS` keyframe-alignment duration.

For audiovisual style consistency, write `overall_soundscape` as **one 1–4-sentence paragraph** of ambience and physical sound; describe audience-only `non_diegetic_music` using instruments, tempo, rhythm, dynamics and ending rather than mood words alone. Place the on-screen closed-lips instruction **immediately after** a matching voiceover `<d>` block (the service syntax lives in the companion).

For full Ref2VA, keep the global style in one or two sentences before `[Shot 1]`; inside each shot, spend detail budget on the current composition, subject position/appearance, environment and lighting, action/state changes, camera, sound, and the exact point where a reference takes effect. Full Ref2VA is the **official detail exception** to the usual economy advice; do not collapse a complex reference plan merely to make it shorter.

## 4.4 Reference roles must not leak

If a reference provides only identity:

```text
<Picture 1> provides facial identity and hairstyle only; do not inherit its photographic style or background.
```

If another reference provides style:

```text
<Picture 2> provides rendering style, palette and surface treatment only; do not transfer its person/objects.
```

For full Ref2VA, bind those jobs through `<Subject N>` / retention language instead of assuming file order is semantic.

## 4.5 Hybrid styles need ownership boundaries

Good:

```text
room = photoreal live action
creature = rough glowing hand drawing
trees/cars = voxel blocks
people/buildings = photoreal
typography = flat editorial graphic layer
```

Bad:

```text
mix live action, anime, voxel, collage and cinematic
```

The latter gives the model no ownership map.

## 4.6 Positive-first constraints; negatives are the last resort

**Default grammar is positive.** Describe the desired state, material, ownership, motion, camera behavior, and physical consequence directly. A positive instruction gives H3 a target to render; a long exclusion list mostly describes what *not* to render.

Prefer:

```text
her gaze remains fixed on the camera
matte clay with visible fingerprints and stepped stop-motion movement
the product keeps its original black anodized finish
the background remains photoreal while only the cars become voxel blocks
```

over:

```text
do not look away
no CGI
do not recolor the product
do not stylize the background
```

Use a negative contrast only when the positive target still leaves a **specific plausible confusion**, or after a repeated observed failure. Keep it short, local and paired with the desired alternative:

```text
stepped stop-motion, not smooth CG
paper fibers and cut edges, not plastic 3D
hand-drawn cel shading, not photoreal skin rendering
```

Avoid generic blacklists such as:

```text
no blur, no artifacts, no AI look, no bad anatomy, no low quality, no noise...
```

Practical escalation order:

```text
1. state the desired observable result positively
2. add the physical/material/motion mechanism
3. narrow reference ownership or preservation language
4. only then add one precise negative contrast if the ambiguity remains
```

This is a prompting heuristic rather than a documented MiniMax syntax rule; it is consistent with the official guide's emphasis on concrete visible/audible details and with the stronger H3 style recipes in this KB.

---


## 4.7 First-person POV: keep one viewpoint grammar

H3 documents `POV` as camera vocabulary, but strong first-person results depend on the prose staying consistently inside that viewpoint. The useful operational rule is: **describe the camera experience, not the hidden protagonist.**

Prefer:

```text
First-person POV from natural eye height.
The gaze turns toward the doorway.
The viewpoint rises smoothly; the table slides lower in frame.
A slight head-bob accompanies two forward steps.
```

over:

```text
The character stands up.
The pilot looks at the doorway.
The man walks forward.
```

The second form implicitly creates an external observer and increases the chance of third-person reframing.

A robust FPV motion description has three layers:

```text
viewpoint anchor
-> camera/gaze trajectory
-> visible compositional consequence
```

Example:

```text
First-person POV at seated eye height.
The viewpoint dips slightly forward, then rises to standing eye height.
As it rises, the dashboard moves lower in frame and more of the windshield becomes visible.
The gaze then turns right toward the glowing console with subtle natural head-bob.
```

Do not add `body`, `face`, `full character`, or similar concepts unless they must appear. If first-person hands are necessary, introduce only the visible foreground action: `both hands enter the lower foreground and grip the wheel`.

Negatives are particularly weak for viewpoint control because `do not show the character`, `no face`, or `never show the body` still inject those concepts into the prompt. Use a positive substitute:

```text
The entire shot remains a continuous first-person viewpoint at natural eye height.
The camera looks forward through the canopy.
Only the controls, windshield and exterior environment occupy the field of view.
```

Diagnostic: read each sentence as if it were a shot-list instruction. If an external camera would be required to observe the described protagonist action, the sentence breaks FPV grammar and should be rewritten through camera/viewpoint/gaze plus its visible result.

---

# 5. Known style-specific failure modes

## 5.1 Anime cadence can be lower than the container FPS

A current Hugging Face discussion reports FL2VA anime outputs that often behave like ~12-fps animation inside a 24-fps video, including repeated frame pairs or variable-feeling cadence. Prompting `smooth motion`, `fluid`, or `high framerate` did not reliably solve it for the reporter.

Engineering interpretation:

```text
24-fps container != guaranteed 24 unique animation drawings/poses per second
```

Do not diagnose this solely as a ComfyUI encoding bug. Treat it as a style/corpus/model behavior until proven otherwise.

## 5.2 Strong style references can drag unwanted content

Ref2VA is powerful enough that a style/storyboard image may also drag its depicted person, composition or objects. Narrow the role:

```text
use this image for style/palette/layout only
do not transfer its person/identity
```

When exact character replacement is critical, use a dedicated identity subject reference rather than asking one storyboard image to be both composition and "ignore the pictured actor."

## 5.3 Glitch aesthetics can destroy identity

For cyber-grunge/VHS:

Prefer:

```text
glitch appears briefly on transitions, background signage and frame edges
```

over:

```text
continuous full-frame glitch, heavy chromatic breakup, constant scan corruption
```

Faces, logos and product silhouettes need protected readability.

## 5.4 Typography is a strength, not an accuracy guarantee

Evidence supports unusually good H3 behavior for:
- title cards;
- posters;
- product pages;
- big labels;
- typography hierarchy;
- motion graphics.

Still fragile:
- long sentences;
- tiny text;
- dense tables;
- exact chart values;
- repeated multi-line copy;
- legal/product specification text.

Use H3 for **visual typography**, then verify exact textual/data content.

## 5.5 Product-film style can override product truth

The official minimalist-product skill explicitly guards against a common failure: premium white-tech styling can recolor the product toward generic white/silver.

Always lock:

```text
product body color
accent color
material tint
finish
proportions
logo only if supplied/verified
```

Let style alter **background/light/composition**, not identity-bearing product properties.

## 5.6 Material styles collapse when only the noun is given

Common collapse directions:

```text
papercraft -> generic flat illustration
claymation -> glossy 3D
watercolor -> soft pastel digital painting
collage -> random graphic clutter
hand-drawn/live -> neon CGI effect
```

Fix by adding **material evidence + depth evidence + motion evidence**.

## 5.7 Video-reference bleed and repeated motion (hypothesis / C)

A motion or style cue in `<Video 1>` can be entangled with its original subject motion, camera path, environment, appearance or editing cadence. Possible unwanted outcomes include **source-fragment copying, repeated source gestures, blended actions, camera carryover and background/attribute leakage**. This is a *diagnostic risk list*, not a measured failure-frequency ranking. Narrow the source role and specify the destination shot's own camera, subjects, palette and environment. A repeated textual citation may strengthen or alter conditioning, but does not by itself guarantee a second playback of the same event. See §6.5 and the companion's §5.2.

---

# 6. Style-reference patterns

## 6.1 Identity reference + independent style reference

```text
<Subject 1> identity comes from <Picture 1>: preserve face, hairstyle and clothing silhouette.
<Picture 2> is a weak_reference for visual style only: use its cel-animation linework, painted-background treatment and palette; do not transfer its person, pose or setting.

detailed_description:
The target is authentic 1990s hand-drawn cel anime with painted backgrounds, visible ink linework, cel shading and subtle analog texture.
[Shot 1] ...
```

## 6.2 Product reference + premium-film style

```text
<Picture 1> fully preserves the product body shape, exact color, material and logo.
The target style is a premium minimalist product film: clean negative space, controlled edge highlights, restrained motion and a stable closing frame.
Do not recolor the product to match the background style.
```

## 6.3 Live-action plate + stylized selective transformation

```text
Preserve the camera path, people, buildings, lighting and shadows from <Video 1>.
Transform only the trees and vehicles into 3D voxel-block objects.
Their trajectories, contact and scene shadows remain physically consistent with the original live-action plate.
```

## 6.4 Style transfer without composition takeover

```text
Use <Picture 2> only for rendering medium, color palette, surface texture and animation style.
The target composition, camera position and subject placement are defined by the target shot, not by <Picture 2>.
```

## 6.5 Repeated video-reference motion as a style motif (hypothesis / C)

A **short gesture** from a video reference may be useful as a repeated movement signature in a longer clip or segmented generation. Separate two test cases:

- **Textual re-citation:** `<Video 1>` is mentioned in another shot to identify the source of its movement vocabulary. This does *not* explicitly ask for a second copy of its movement.
- **Explicit replay request:** direct a later event to perform the same identifiable gesture again. This is an actual new action in the target timeline; it still may fail or be blended with the first one.

```text
subject_definitions:
<Subject 1> is the target dancer from <Picture 1>. <Video 1> supplies only the two-beat shoulder turn, not its person, camera or room.

# illustrative detailed_description excerpt; not standalone schema
[Shot 1] <Subject 1> performs the two-beat shoulder turn from <Video 1> against the target studio background. The camera stays static.
[Shot 2] She performs a different, simple step and finishes facing the camera.
[Shot 3] After a brief hold, <Subject 1> repeats the same two-beat shoulder turn from <Video 1> once more, with the same target studio and static camera.
```

The excerpt is **illustrative**, not a standalone valid six-field Ref2VA prompt. A/B test the first citation alone, re-citation alone, and explicit second use while holding the reference asset, seed and timeline constant. Count actual motion repetitions; check whether unwanted camera/environment/motion from the source transferred as well. **No official guarantee exists that extra `<Video 1>` mentions produce extra motion-reference links.** Refer to `MiniMax_H3_prompting_v22.md` §0.5 for hosted reference count/duration limits; repeated *text* mentions do not increase uploaded asset count.

---

# 7. Compact style seed library

These are **starter fragments**, not complete H3 prompts.

| Desired look | Useful H3-oriented seed |
|---|---|
| cinematic drama | `Live-action, cinematic, natural practical lighting, restrained grade, shallow depth of field, subtle film grain.` |
| clean commercial | `Premium commercial cinematography, controlled highlights, faithful materials, negative space, precise camera motion.` |
| 35mm fashion | `35mm analog fashion film, fine grain, soft halation, restrained colors, slight gate weave, observational camera.` |
| vintage documentary | `Vintage film documentary look, natural exposure, faded restrained palette, fine grain, imperfect handheld framing.` |
| 2D cartoon | `2D-animated, clean linework, simplified shapes, flat color blocks, readable poses, painted background.` |
| 90s anime | `Authentic 1990s hand-drawn cel anime, painted backgrounds, ink linework, cel shading, analog texture, limited-animation key poses.` |
| stylized 3D | `High-end stylized 3D animation, sculpted shapes, tactile materials, readable silhouettes, expressive facial acting, squash and stretch.` |
| xianxia 3D | `Chinese-inspired cinematic 3D xianxia, layered translucent fabrics, elegant flowing motion, volumetric atmosphere, solemn palette.` |
| claymation | `Claymation stop motion, visible fingerprints and tool marks, hand-sculpted miniatures, matte clay, slightly stepped movement.` |
| papercraft | `Handmade papercraft stop motion, layered paper diorama, visible fibers and cut edges, physical shadows, 2.5D parallax, stepped motion.` |
| paper collage | `Tactile paper collage, torn layers, halftone dots, photocopy grain, rough ink edges, print misregistration, stepped cutout movement.` |
| watercolor | `Watercolor animation on visible paper grain, translucent washes, pigment bleed, edge pooling, soft dry-brush accents.` |
| hand-drawn/live | `Live-action phone-camera space with rough glowing hand-drawn animation, wobbling crayon strokes, physical contact and delayed handheld follow.` |
| cyber-grunge MV | `Dark-pop cyber-grunge fashion film, scanned zine texture, grain, halftone, rough print edges, brief VHS/CCTV glitches, hard beat cuts.` |
| minimalist product | `Premium minimalist product film, clean negative space, faithful product color/material, controlled rim highlights, slow precise product motion.` |
| motion poster | `Editorial motion poster, strong grid, large readable type, limited palette, one hero object, timed type-on/slide events, stable final hold.` |
| UI/UX demo | `Premium interactive UI motion design, clear hierarchy, oversized readable typography, explicit scroll/hover behavior, coherent palette and icon language.` |
| voxel hybrid | `Photoreal live-action environment with only selected objects transformed into 3D voxel blocks, preserving trajectories, light and shadows.` |
| comic action | `Modern superhero cartoon animation, bold clean outlines, crisp silhouettes, vivid colors, speed lines, impact frames, exaggerated readable action.` |
| Frutiger Aero | `Frutiger Aero, optimistic early-2000s futurism, glossy clean surfaces, vivid sky/water/foliage, organic architecture, soft luminous daylight.` |

---

# 8. What should *not* enter the "verified style" table yet

Do not upgrade a style to A/B merely because:
- a generic Stable Diffusion style list contains it;
- a Krea moodboard node can inject the phrase;
- a LoRA exists for it;
- one prompt generator offers it in a dropdown;
- an unrelated Hailuo/Seedance model responds to it;
- a single image looks compatible without a published H3 result.

Examples that remain **unverified as H3-specific strengths unless new evidence appears**:

```text
Art Deco
Sumi-e / ink wash
Risograph
Vaporwave
Brutalism / neo-brutalism
glassmorphism as a full-video style
impressionism
surrealism
low-poly
origami
plush/felt
sand animation
```

H3 may generate these successfully; the point is that the current evidence does not justify claiming they are **known H3 strengths**.

---

# 9. Research / A-B protocol for adding a new style

To promote a new style into this KB:

```text
A = label only
B = label + 3 concrete material/rendering traits
C = B + explicit motion/cadence language
D = C + style reference image (Ref2VA), with identity/content roles isolated
```

Keep fixed:

```text
checkpoint/task family
seed
canvas
frames
sampler/scheduler/steps
references
camera/action
audio instruction
```

Score separately:

```text
style recognizability
subject/identity fidelity
material fidelity
motion-style fidelity
camera adherence
temporal consistency
text/logo fidelity if present
native audio quality
```

A visually strong still frame is not sufficient. A video style is only useful if its **motion language survives**.

---

# 10. Source map

## Primary official sources

**O1 — Official H3 prompt-writing base guide**  
https://github.com/MiniMax-AI/MiniMax-H3/blob/main/skills/h3-prompt-writing/references/base-en.txt  
https://huggingface.co/MiniMaxAI/MiniMax-H3/blob/main/docs/VIDEO_PROMPT_WRITING_GUIDE_base_en.md

Supports:
- official common style list;
- style placement at the beginning of Shot 1;
- prompt structure and camera/style integration.

**O2 — Official H3 prompt-writing skill / skills index**  
https://github.com/MiniMax-AI/MiniMax-H3/tree/main/skills/h3-prompt-writing  
https://github.com/MiniMax-AI/MiniMax-H3/blob/main/skills/README.md

Supports:
- one prompt-writing skill + eight style-specific production skills;
- production-style workflows are actively maintained and are not hard style tokens.

**O3 — Official style-specific skills**  
https://github.com/MiniMax-AI/MiniMax-H3/blob/main/skills/minimalist-product-ad-generator/SKILL.md  
https://github.com/MiniMax-AI/MiniMax-H3/blob/main/skills/3d-animation-short-generator/SKILL.md  
https://github.com/MiniMax-AI/MiniMax-H3/blob/main/skills/papercraft-stop-motion-explainer/SKILL.md  
https://github.com/MiniMax-AI/MiniMax-H3/blob/main/skills/paper-collage-explainer-generator/SKILL.md  
https://github.com/MiniMax-AI/MiniMax-H3/blob/main/skills/handdrawn-live-video-generator/SKILL.md  
https://github.com/MiniMax-AI/MiniMax-H3/blob/main/skills/mv-subtitle-skill-confirmed/SKILL.md  
https://github.com/MiniMax-AI/MiniMax-H3/blob/main/skills/co-op-game-intro-generator/SKILL.md  
https://github.com/MiniMax-AI/MiniMax-H3/blob/main/skills/brand-promo-video-generator/SKILL.md

Especially useful for:
- stylized 3D;
- papercraft;
- paper collage;
- hand-drawn/live-action fusion;
- dark-pop/cyber-grunge MV;
- minimalist product film;
- UI/game/brand motion design.

**O4 — MiniMax H3 official launch / open-source pages**  
https://www.minimax.io/blog/minimax-h3  
https://www.minimax.io/news/minimax-h3-open-source  
https://design.minimax.io/h3

Supports:
- H3 as natural-language, multimodal, general-purpose generation;
- official use cases including film opening titles, product websites, animated posters, advertising/e-commerce;
- prompt structure/context processing as a first-class part of the H3 workflow.

**O5 — Official H3 model card and MMX CLI input limits**  
https://huggingface.co/MiniMaxAI/MiniMax-H3/blob/main/README.md  
https://github.com/MiniMax-AI/cli/blob/main/skill/h3-video/SKILL.md  
https://github.com/MiniMax-AI/cli/blob/main/skill/h3-video/references/h3-video.md

Supports:
- official output/reference-duration and reference-count bounds;
- CLI **7,000-character** input cap;
- why those hosted/CLI bounds must be kept separate from actual local inference/ComfyUI constraints.

It does **not** establish that repeated textual mentions of `<Video 1>` have a predictable independent-binding effect; that remains a hypothesis.

## Curated public prompt/output evidence

**E1 — Awesome MiniMax H3 Prompts (ecomimagelab)**  
https://github.com/ecomimagelab/awesome-minimax-h3-prompts

This repository explicitly separates:
- official examples;
- community-tested prompts;
- unverified guide templates.

Use it as a **secondary provenance/index**, not as a replacement for MiniMax documentation. Useful indexed examples include:
- cyber-grunge fashion/MV;
- motion poster;
- product landing-page UI;
- live-action + voxel transformation;
- hand-drawn live-action;
- Frutiger Aero;
- cinematic/fashion examples.

## Community / forum evidence

**C1 — 90s anime H3 prompt + workflow (Reddit / ComfyUI)**  
https://www.reddit.com/r/comfyui/comments/1vxi9r6/skater_girl_90s_style_anime_using_minimax_h3/

Strong community evidence for:
- `1990s hand-drawn anime`;
- traditional cel animation;
- painted backgrounds;
- visible linework/cel shading;
- analog texture.

**C2 — Local anime H3 tutorial / repeated workflow (Reddit / ComfyUI)**  
https://www.reddit.com/r/comfyui/comments/1w4qvnz/tutorial_create_ai_anime_videos_locally_with/

Supports practical multi-reference anime use and explicit lower-frame-rate animation styling.

**C3 — Anime cadence issue (Hugging Face discussion #74)**  
https://huggingface.co/MiniMaxAI/MiniMax-H3/discussions/74

Supports the caveat that anime outputs can exhibit repeated-frame / ~12-fps-like cadence even when stored at 24 fps.

**C4 — H3 typography / graphic-design community test (Reddit / ComfyUI)**  
https://www.reddit.com/r/comfyui/comments/1vfqdbx/behold_minimaxh3_image_generation/

Supports:
- strong art-direction following for posters, magazine layouts, dashboards, infographics and typography;
- caveats for spelling, fake microtext and inaccurate chart data.

**C5 — Frutiger Aero public H3 prompt/output index**  
https://github.com/ecomimagelab/awesome-minimax-h3-prompts

Community-tested, narrower evidence; keep at B confidence.

**C6 — Claymation community evidence / style LoRA discussion**  
https://www.reddit.com/r/StableDiffusion/comments/1vnbnxn/minimax_h3_lora_claymation_transformation_last/

Useful for clay material/morph vocabulary, but a style LoRA is **not** evidence that the base model has identical behavior. Base-model claymation confidence primarily comes from the official style list plus public H3 clay examples.

## Secondary implementation/prompt interpretation

https://github.com/shinshin86/comfy-agent/blob/main/docs/minimax-h3-prompting.md  
https://github.com/lololerigolo60/Minimax-H3-prompt-studio

Useful for cross-checking how community tools encode the official style list and production-language pattern. Do not elevate their heuristics above MiniMax's own prompt guide.

---

# 11. Update rule

When new MiniMax skills, official showcase prompts, Hugging Face discussions, or reproducible ComfyUI posts appear:

1. keep the official seven base style expressions unchanged unless MiniMax changes the guide;
2. add a new style family only with H3-specific evidence;
3. label whether the evidence is base model, Ref2VA, keyframe mode, a LoRA, or post-processing;
4. do not transfer LoRA-specific behavior to stock H3;
5. record known motion/cadence failures, not only good-looking frames;
6. prefer concise style recipes over large copied prompt libraries;
7. distinguish documented interface limits from local workflow constraints and label repeat-reference motion theories as **hypotheses** until controlled H3 A/B evidence is available.
