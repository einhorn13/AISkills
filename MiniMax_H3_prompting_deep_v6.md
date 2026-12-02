# MiniMax H3 — Style, Motion and Art Direction

**Version:** 6.0 · **Reviewed:** 2026-11-29  
**Purpose:** reusable visual and temporal recipes for H3 video prompts. Load this file for style exploration, hybrid media, fashion/product films, animation, typography and difficult visual continuity. For ordinary prompt formatting use [MiniMax_H3_prompting_v24.md](MiniMax_H3_prompting_v24.md). Runtime settings belong in [MiniMax_H3_knowledge_v47.md](MiniMax_H3_knowledge_v47.md), implementation in [MiniMax_H3_knowledge_deep_dev_v36.md](MiniMax_H3_knowledge_deep_dev_v36.md), and tool discovery in [minimax_h3_links_v13.md](minimax_h3_links_v13.md).

**Evidence boundary:** a documented style word or official production skill proves that the author recommends a workflow; it does not prove a model-wide success rate. The recipes below are editorial adaptations of the supplied v5 knowledge, checked against current first-party material. No H3 videos were generated or scored during this revision. The old A/B/C style grades and “Tier 1/2” rankings are removed because their evidence mixed guides, showcases, forum reports, derivatives and untraceable summaries.

## 0. How to use this reference

1. Preserve the brief's subject, factual product appearance, action and mood.
2. Choose the closest medium or production format below. Use one main treatment; add a second only if its area of influence is clear.
3. Select a small set of diagnostic traits: material/linework, light, palette, depth and motion. Do not paste every trait in a recipe.
4. Assign which subjects, surfaces or layers receive the treatment and which properties remain faithful to references.
5. Place the resulting prose in the official base or Ref2VA structure from the companion file.
6. Assess the whole moving result, including sound and cuts. A successful still frame does not validate the video.

**Do not force a preset's story.** A hand-drawn accent does not require a chase, a luminous creature, a 15-second duration or a warm ending. A product shot does not require English copy or music. Use the user's duration, ratio and mood; choose defaults only for actual gaps.

### Quick selection

| Desired result | Start here | Main control to define |
|---|---|---|
| Natural portrait, runway detail, documentary shot | §2.1 photographic | Light, skin/material treatment, movement and framing |
| Analog fashion/editorial film | §2.2 vintage | Photographic baseline plus bounded optical/film texture |
| Anime or drawn cartoon | §2.3 2D/cel | Linework, shadow design and pose cadence |
| Animated character short | §2.4 stylized 3D | Shape language, acting and materials |
| Clay/plasticine | §2.5 clay | Surface evidence and discrete motion |
| Paper miniature/explainer | §2.6 papercraft | Physical layers, hinges, tabs and shadows |
| Zine/cutout explainer | §2.7 collage | Graphic hierarchy and piece-by-piece movement |
| Watercolor/painted animation | §2.8 watercolor | Pigment behavior and stable paper/paint relationship |
| Drawings interacting with real footage | §2.9 hybrid drawing | Layer ownership, contact and continuity |
| Minimal product advertising | §2.10 product | Verified geometry/color/material plus controlled reveal |
| Beat-driven fashion/music clip | §2.11 music/zine | Master audio, visual motif and purposeful edit rhythm |
| Poster, title, interface or game menu | §2.12 graphic/UI | Hierarchy, exact text and readable state transitions |
| Selective voxel/pixel transformation | §2.13 voxel hybrid | Which objects change and which remain photographic |
| A less documented style or custom blend | §2.14 exploratory | Visible traits and a small comparison before committing |

These are task routes, not rankings of H3 capability.

## 1. Build a compact visual specification

Use only the dimensions that distinguish the target. This internal planning structure is **not extra H3 syntax**:

| Dimension | Useful questions |
|---|---|
| Preserved content | Which face, silhouette, garment, object color, layout or lettering must survive? |
| Medium | Photograph, cel drawing, sculpture, layered paper, pigment, flat graphics, or an explicitly assigned blend? |
| Surface | Matte/glossy, ink contour, wool weave, paper edge, fingerprints, pigment pooling? |
| Light and palette | Where does light originate; how hard/soft is it; which colors belong to the subject versus the set? |
| Space and composition | What is foreground/background; how large is the subject; what occludes what? |
| Motion | Continuous performance, held drawings, stepped pieces, hinges, elastic anticipation, camera trajectory? |
| Sound | Which physical actions are audible; is there speech, a master soundtrack, optional score or silence? |

Example: “handmade paper” becomes readable through edge thickness, layer shadows and hinged movement. “Premium” becomes a particular composition and light response. “1990s anime” becomes linework, cel shadows, painted scenery and a chosen animation cadence. These are creative descriptions, not hidden model switches.

**Visual and temporal style are separate.** Paper-looking objects with fluid spline motion can miss a stop-motion brief. Conversely, stepped animation is not a defect when it is the intended medium. Terms such as “on twos” describe held drawings; they do not set the encoded frame rate. Keep container FPS, unique visual changes and any interpolation pass separate in the production record.

**Placement:** in base modes establish the overall look at the start of Shot 1. In Ref2VA put a short style introduction before Shot 1 inside `detailed_description`. Keep shot-specific action and camera instructions local. Exact field names, shot times and speech tags live in the companion; style modules do not override that format. [S1, S2]

## 2. Working recipe library

Each seed is an **original fragment**, not a complete H3 prompt or a tested output. Add the actual subject and achievable action. “Source basis” refers to documented vocabulary or production guidance; the particular seed remains a recipe.

### 2.1 Natural photographic and cinematic work

**Source basis:** live-action/cinematic vocabulary in the base guide. [S1]

```text
Live-action portrait with natural skin tones and smooth tonal transitions. Soft window light falls from camera left, with gentle shadow detail and restrained highlights. The fabric keeps its ordinary weave and weight. The camera follows the small head turn at eye level, maintaining a readable view of the face.
```

Choose practical light direction, contrast, shot size and surface behavior before adding film grain. For a fashion detail, explain what the fabric does when the wearer moves; for a product, explain the changing reflection. Use moderate texture when the brief is clean photography. Very heavy microcontrast, sharpened pores and universal grit can compete with the intended photographic appearance.

**Repair:** if the scene feels synthetic, simplify the light and material descriptions and inspect the reference/decoder/upscale path. “More realistic, 8K, masterpiece” does not identify the defect.

### 2.2 Analog, vintage and fashion film

**Source basis:** vintage-film vocabulary; fashion treatment here is a recipe. [S1]

```text
An observational fashion film with restrained 35mm texture, soft highlight halation and a muted warm-neutral grade. The model and garment remain clearly readable. Fine grain stays subtle in the shadows while a small handheld drift accompanies the turn of the coat.
```

Choose one analog system rather than stacking 35mm, VHS, digital glitch, bloom and scratches. If a light leak or gate weave is wanted, limit its intensity and timing. A vintage palette may change the overall grade while still preserving the perceived product/garment color as required by the brief.

**Repair:** identify which artifact obscures the face or silhouette and reduce it locally. Treat aggressive corruption as an event, not a permanent overlay by default.

### 2.3 Hand-drawn 2D, cel anime and cartoon

**Source basis:** 2D-animated vocabulary; era-specific details are recipes, not a measured H3 specialty. [S1]

```text
Hand-drawn cel animation with thin expressive ink contours, flat two-tone shadows and softly painted backgrounds. The character holds a clear key pose before the arm movement, then settles into the next drawing. Teal shadows and warm cream highlights remain consistent as the camera stays at a fixed viewing angle.
```

Choose contour weight, shadow shape, background technique, palette and cadence. For a 1990s treatment, add restrained analog texture or subtle line irregularity only when requested. Comic action can replace held acting with bold silhouettes, brief impact poses and selective speed lines. Do not make all cartoons into the same anime or superhero recipe.

**Repair:** if the linework is correct but motion is too fluid, address cadence separately. Interpolation can erase intended held drawings; use it only when smoother motion is a real goal.

### 2.4 Stylized 3D character animation

**Source basis:** the official 3D-short production recipe separates design, materials and acting. [S4]

```text
Stylized 3D animation with rounded geometric silhouettes, sculpted hair shapes and soft matte fabric. The character's eyebrows and shoulders carry the reaction. A small anticipatory lean precedes the jump; the body stretches briefly in motion and compresses on landing while the costume remains recognizable.
```

Choose proportions from the brief; small cute proportions and exaggerated emotion are options. Specify what remains rigid and what deforms. Preserve silhouette, hair shape and costume landmarks across shots. Separate acting beats from camera beats so their combined motion stays readable.

**Repair:** if the character looks like a plastic mannequin, improve material response and pose/action specificity. Avoid adding incompatible photographic anatomy to a deliberately simplified character design.

### 2.5 Clay and plasticine stop motion

**Source basis:** claymation appears in the base vocabulary. [S1]

```text
Plasticine stop motion on a hand-built miniature set. Matte clay carries shallow thumbprints and small tool marks. The figure advances through distinct poses, pauses after placing each foot, and settles slightly as its weight shifts. Soft studio light keeps the sculpted edges visible.
```

If a morph is requested, make it the same recognizable material mass reshaping through time. Carry a color streak, dent or silhouette cue from one form into the next. This is a continuity direction, not a guarantee of physically conserved volume.

**Repair:** glossy continuous morphing may resemble ordinary CG. Strengthen the actual surface evidence and motion cadence; do not merely add “not CGI” to a long exclusion list.

### 2.6 Papercraft, pop-up books and miniature explainers

**Source basis:** official papercraft production recipe. [S5]

```text
A miniature paper stage with a foreground leaf, a central folded character and layered distant hills. Cardstock edges cast small shadows onto the layer below. A paper lever slides sideways, lifting the character's hinged arm in short steps; the pieces settle after the movement as the camera shifts slightly to reveal parallax.
```

Choose a visible mechanism: fold, hinge, tab, slider, rotating disc or page reveal. Use enough depth planes for the actual idea; four or seven layers are not model requirements. In explainers, make a change in the paper mechanism communicate the causal point. Labels and arrows are optional information carriers, not automatic decoration.

**Repair:** if the result looks like a flat illustration with paper texture, clarify layer thickness, occlusion and cast shadows. If motion becomes chaotic, reduce the number of moving mechanisms.

### 2.7 Editorial collage, halftone and zine cutouts

**Source basis:** official paper-collage recipe. [S6]

```text
An editorial paper collage on a clean muted-blue field. Black-and-white photographic cutouts combine with two colored paper accents and narrow cream edges. Pieces slide into their positions one at a time, make a small settling movement, and form one readable composition with soft contact shadows.
```

Use torn/cut edges, print texture and slight registration error selectively. Establish the main subject before adding secondary scraps. Tactile slides, taps and paper rustles suit this treatment, but voiceover and music follow the brief. The official recipe's paper medium does not require dirt, yellowed stock or dense scratches.

**Repair:** when collage becomes clutter, remove one decorative layer before adding more instructions. State what each piece does and where it stops.

### 2.8 Watercolor, ink and painted animation

**Source basis:** watercolor is named in the base guide; the detailed medium behavior below is a recipe. [S1]

```text
Watercolor animation on pale textured paper. Transparent washes describe the figure, with soft pigment pooling along the coat hem and a few dry-brush accents. The surrounding trees dissolve into lighter washes. The figure's silhouette changes gently while the paper surface remains visually stable.
```

Select whether paint is a static surface treatment or part of the action. A spreading wash, lifting pigment and an animated brush stroke are different mechanisms. For ink wash, replace color layering with a controlled range of ink density and brush pressure rather than claiming a separate model mode.

**Repair:** if the result is merely pastel digital painting, clarify edges, transparency and pigment behavior. Excessive pigment “boiling” may make identity unstable; decide where movement is allowed.

### 2.9 Hand-drawn elements inside live action

**Source basis:** official handdrawn-live production recipe; its particular chase structure is optional here. [S7]

```text
The kitchen remains photographic. A small rough yellow chalk drawing moves across the real tabletop with uneven, lightly redrawn strokes. It touches the rim of the cup and bends around it, keeping the contact point attached to the same edge. The drawing stretches into a new shape while retaining its yellow tail line.
```

Define the photographic layer, the drawn layer and their contact. Choose glow, chalk, crayon, graphite or paint according to the brief. A moving drawn entity can preserve a tail, stroke, color patch or contour through a transformation. Use delayed handheld pursuit only if the camera is meant to react to an escaping subject; a quiet locked shot can serve another concept.

The source skill's 15-second landscape format, early hand contact, chase and gentle ending belong to that specific production recipe. They are not H3 requirements and must not override an explicit different mood or format.

**Repair:** if the drawing becomes a volumetric neon object, describe the stroke as a flat marked surface with visible irregular edges and a defined relationship to real light. Avoid forced glow for a non-luminous drawing.

### 2.10 Minimal product and brand film

**Source basis:** official minimalist-product and brand-promo recipes. [S3, S10]

```text
A restrained product film centered on the supplied dark-green bottle. Its body color, cap proportions and matte finish remain faithful to the reference. A narrow soft highlight travels along the shoulder as the camera arcs slightly to reveal the label side. The background stays simple and leaves the product silhouette clearly separated.
```

Determine the product's true geometry, finish, main variant and visible mechanism. Let style alter lighting, set and composition within those constraints. Do not invent a functional feature or imitate an unknown logo. A clean commercial treatment does not mean recoloring every product silver or white.

**Anchor planning:** the current product recipe prefers independent hero/detail/final-composition photos over a default four-panel sheet because a grid can leak into the generated film. Adapt the number to the job; this is production guidance, not a universal input requirement. [S3]

**Repair:** compare silhouette, cap/hinge location, material and lettering before evaluating polish. If exact typography matters, plan a controlled text layer or inspect it frame by frame; do not force generated advertising copy when the user wants to add it later.

### 2.11 Music video, dark-pop and cyber-grunge

**Source basis:** official music-video production recipe supports separating music, identity and text roles. [S8]

```text
A dark-pop fashion sequence uses a stable black, cream and red palette, scanned print texture and sharp silhouettes. The performer remains readable at the center. A brief halftone breakup appears at the edge on the drum accent, then clears as the next action begins. The cut follows the supplied musical phrase.
```

When a song is supplied as the master, keep its actual phrase and beat timing authoritative. Choose whether the image responds through cuts, actor movement, camera or typography; all four need not change on every beat. Isolate a typography-style reference from the reference that provides the performer.

Long work may use edited segments even when an endpoint accepts longer clips. Select that structure for control and the musical plan, not because every H3 variant has a 15-second ceiling.

**Repair:** if corruption hides identity, move it to transitions, background or frame edges. If clips lose rhythm, verify the assembled audio timeline before rewriting style adjectives.

### 2.12 Motion posters, typography, UI and game menus

**Source basis:** official co-op-menu and music-video recipes; general graphic directions below are recipes. [S8, S9]

```text
An editorial motion poster uses one large central title, a clear left alignment and a limited cream-and-cobalt palette. The hero shape enters first, then the exact title "AFTER HOURS" slides into its final position. The composition becomes still long enough for the words to be read.
```

For UI motion, name the changing state: selection highlight moves, a card expands, or the page scrolls to a specified section. Keep a coherent icon, type and color system. In a game menu, separate character identity from rendering style; a face reference should not force photographic skin into a stylized interface.

**Boundary:** generated UI footage is a visual concept, not functioning software. Text, menus, charts and numerical claims need independent verification. Do not call typography a universally reliable H3 strength merely because a promotional example looks good.

**Repair:** shorten copy if the brief permits, enlarge its frame area, reduce simultaneous text events, or composite the exact graphic. Preserve supplied spelling and language.

### 2.13 Selective voxel or pixel hybrids

**Source basis:** editorial recipe; no claim of universal stock-H3 superiority.

```text
The street, people and camera movement stay photographic. Only the parked bicycle changes into a form built from small colored voxel blocks. Its wheels remain on the same pavement contact points, and the block surfaces receive the same soft daylight as the surrounding scene.
```

Define the transformation boundary by object or surface. Distinguish volumetric voxels from flat pixel art. Preserve trajectory, relative scale and contact when those properties matter. A broad label such as “pixel style” is insufficient if only one object is meant to change.

**Repair:** if the entire image becomes stylized, reduce competing style cues and strengthen ownership of the photographic environment. Reference conditioning may still require a different edit strategy.

### 2.14 Exploratory styles and unusual combinations

Treat these as starting descriptions, not a list of unsupported or prohibited styles:

| Target | Concrete starting traits |
|---|---|
| Frutiger Aero | Optimistic blue/green palette, glossy translucent surfaces, sky/water/foliage, clean rounded architecture |
| Xianxia-inspired 3D | Distinct costume layers, controlled translucent fabric, flowing hair and measured movement, chosen atmospheric light |
| Risograph | Limited spot colors, visible print grain, slight registration offsets, flat graphic hierarchy |
| Felt/plush miniature | Fibrous edges, seams, soft stuffed forms, deliberate compression and miniature staging |
| Sumi-e/ink wash | Variable ink density, dry/wet brush edges, restrained negative space, visible brush-pressure variation |
| Low-poly | Deliberately faceted silhouettes, broad planar shading, controlled material palette |

A short comparison with/without a style reference is more informative than claiming a special H3 trigger. Custom styles may work well; lack of reviewed examples does not establish inability.

## 3. Reference ownership for style transfer

Separate **what the content is** from **how it is rendered**. If a portrait supplies identity and another image supplies paint treatment, do not make both compete for face, pose, lighting and environment.

The following are **Ref2VA fragments**; add the other sections and actual shots using the companion format:

```text
subject_definitions:
<Subject 1> is the woman from <Picture 1>; this source supplies facial proportions and hairstyle.
<Subject 2> is the drawing treatment from <Picture 2>; it supplies thin ink contours, flat shadows and a muted palette.

retention_analysis:
<Subject 1> (appears in [Shot 1]): fully_preserved - retain the defined identity anchors.
<Subject 2> (applies in [Shot 1]): weak_reference - use the broad drawing treatment for the target scene.
```

The `fully_preserved` marker applies to the **defined identity role**, not to every pixel of the source portrait. In a deliberate caricature or shape redesign, use `partially_preserved` when the defined proportions themselves change. `attribute_transfer` is appropriate when an identifiable source attribute is transferred to another target. [S2]

### Hybrid boundaries — recipe

| Layer | Decide explicitly |
|---|---|
| Character | Identity, shape exaggeration, skin/drawing medium, costume |
| Environment | Photographic, miniature, painted or graphic; stable world layout |
| Effect | What surface/object contains it; whether it emits light, occludes or casts shadows |
| Typography | Exact words, relative size, region, motion and reading time |
| Motion source | Which gesture or rhythm transfers; whose camera and setting prevail |

Avoid making one reference secretly own every property. When the look changes between shots, decide whether the change is intentional before attempting to “fix” it.

## 4. Temporal design and camera consistency

**Recipe:** plan only the action the duration and framing can reveal. A stable tableau is valid; it does not need five narrative beats. For a causal action, show enough of the setup/contact/consequence to make it readable. For a montage, establish the intended relationship among shots rather than inventing continuous geography.

Describe the camera's observable trajectory. An arc needs a pivot subject and a useful stopping composition. A wide shot can be expressed through relative scale: the figure occupies a small area beneath a tall wall. A POV scene should stay in the viewpoint's visible experience. These are practical directing techniques; precise angles or timecodes are not deterministic motion controls.

**Across generated segments:** reuse the few visual anchors that matter—such as contour style, coat color, light direction and movement cadence. Keep a shot's local actions out of unrelated segments. For context-window generation, first inspect how prompts are scheduled; “one new prompt per window” is not a universal feature of every local workflow.

**Reusing a movement reference:** naming the same video again does not guarantee a second movement cycle or a new binding. If the gesture should recur, explicitly request the later event and leave time for it. Assess unwanted transfer of the reference's camera, set and wardrobe. This is an experiment, not a demonstrated special H3 mechanism.

## 5. Current family and derivative boundaries

The **2026-11-26** MiniMax family announcement distinguishes H3, H3-Highspeed, H3-Lite, H3-Image and H3-Image Highspeed, plus partner derivatives. In particular, its stated **30-second H3-Highspeed** limit means an old global 4–15-second rule is obsolete. Do not infer that local base checkpoints or every partner endpoint gained the same duration or editing controls. [S11]

**Pika H3 Flex correction:** current Comfy documentation describes two open LoRA adapters running on H3 base, using the regular H3 prompt structure. The old “Pika Flex is hosted-only” classification is removed. The adapter's output is still distinct evidence from unmodified H3. [S12]

**Scoped new prompting notes:** the same Comfy Pika page reports that camera amplitude and exact timings are approximate, wide framing can benefit from describing subject-to-environment scale, and fine near-contact constraints can fail. These observations belong to the released **Pika adapters and that documentation's tests**. They are useful hypotheses for other workflows, not stock-H3 guarantees. [S12]

Record the exact model/adapter and inference route with every style example. A LoRA result, hosted rewritten prompt, image-only output and postprocessed video must not silently become evidence for stock local H3.

**H3-Image:** use the image-specific route in the companion. A still can establish a reference look; it says nothing by itself about the resulting animation cadence or temporal stability.

## 6. Failure-oriented revision

| Observed problem | Change first | Preserve while testing |
|---|---|---|
| Style is generic | Replace one vague adjective with diagnostic medium/surface/motion traits | Subject, action and composition |
| Paper/clay looks like glossy CG | Clarify edges, contact shadows, surface roughness and pose cadence | Material color and silhouette |
| A photographic face gets over-textured | Reduce texture language and inspect sharpening/upscale contribution | Identity and lighting intent |
| Identity photo overrides the drawn look | Separate identity and rendering ownership | Facial landmarks needed for recognition |
| Style reference imports a stranger or its room | Define its scope through a style subject; simplify assets | Intended actor and target layout |
| Motion feels wrong for the medium | Address cadence, anticipation, held poses or physical mechanism | The successful visual treatment |
| Glitch destroys facial/product readability | Limit corruption to selected moments or regions | Main silhouette and identity anchors |
| Product color changes with the preset | Anchor actual material and color before describing the set | Known product properties |
| Type becomes unreadable | Reduce simultaneous text, improve scale/hold, or use a graphic layer | Exact wording and language |
| Morph introduces a different entity | Carry one traceable color, contour or material cue through the change | The intended continuity |
| Camera and actor motion fight each other | Simplify one of the two trajectories | The event's visual purpose |

A repair should target a named defect. Do not rewrite every dimension at once; otherwise the next result will not tell you which change helped.

## 7. Small, reproducible comparisons

For a new style or an uncertain tip, use an economical progression:

1. Compare a label-only prompt with the same scene plus a few diagnostic material/visual traits.
2. If appearance improves but movement does not, change motion language alone.
3. If the distinction remains weak, add one style reference with an explicit role.
4. If the result matters beyond a single lucky sample, repeat the chosen comparison on a few seeds and inspect the complete clips.

Keep mode, base/adapter revision, references, crop, frame count, canvas, sampler/schedule, audio and postprocessing fixed for each comparison. For hosted paths, record endpoint/model, date and prompt-enhancement settings; seed or backend reproducibility may be unavailable. The same seed across different architectures or runtimes does not imply equivalent noise or a controlled comparison.

Judge separately:

- requested medium and diagnostic material features;
- identity/product fidelity;
- intended motion/camera behavior and temporal continuity;
- readable exact text, when requested;
- audio timing and unwanted speech/music;
- whether the final deliverable fulfills the brief.

A useful result record contains the actual prompt, reference identifiers, workflow/settings, output and the defect being assessed. Report “documented recipe” or “observed in this test” accurately. Do not turn three successes into a universal capability ranking.

## 8. Source map and editorial changes

First-party pages below were opened on **2026-11-29**. Moving `main` URLs were reviewed by content, not pinned to an immutable revision. The source scopes matter:

| ID | Source | Scope |
|---|---|---|
| S1 | [H3 base prompt guide](https://github.com/MiniMax-AI/MiniMax-H3/blob/main/skills/h3-prompt-writing/references/base-en.txt) | Style vocabulary and prompt placement; no performance ranking |
| S2 | [H3 full-reference guide](https://github.com/MiniMax-AI/MiniMax-H3/blob/main/skills/h3-prompt-writing/references/ref-en.txt) | Reference roles and retention semantics |
| S3 | [Minimalist product recipe](https://github.com/MiniMax-AI/MiniMax-H3/blob/main/skills/minimalist-product-ad-generator/SKILL.md) | Product truth, independent anchors and commercial production |
| S4 | [3D animation recipe](https://github.com/MiniMax-AI/MiniMax-H3/blob/main/skills/3d-animation-short-generator/SKILL.md) | Shape/material/acting and production continuity |
| S5 | [Papercraft recipe](https://github.com/MiniMax-AI/MiniMax-H3/blob/main/skills/papercraft-stop-motion-explainer/SKILL.md) | Physical paper mechanisms, depth and stop-motion |
| S6 | [Paper-collage recipe](https://github.com/MiniMax-AI/MiniMax-H3/blob/main/skills/paper-collage-explainer-generator/SKILL.md) | Cutout assembly, graphic hierarchy and restrained material texture |
| S7 | [Handdrawn/live recipe](https://github.com/MiniMax-AI/MiniMax-H3/blob/main/skills/handdrawn-live-video-generator/SKILL.md) | One particular contact/morph/chase production pattern |
| S8 | [Music-video recipe](https://github.com/MiniMax-AI/MiniMax-H3/blob/main/skills/music-video-subtitle-generator/SKILL.md) | Master audio, role separation and designed text/motion |
| S9 | [Co-op game intro recipe](https://github.com/MiniMax-AI/MiniMax-H3/blob/main/skills/co-op-game-intro-generator/SKILL.md) | Style-consistent character/menu visual planning |
| S10 | [Brand-promo recipe](https://github.com/MiniMax-AI/MiniMax-H3/blob/main/skills/brand-promo-video-generator/SKILL.md) | Factual asset/claim checks before commercial storytelling |
| S11 | [H3 Family announcement](https://www.minimax.io/blog/minimax-h3-family) | Current family separation and stated Highspeed duration |
| S12 | [Comfy Pika H3 Flex guide](https://docs.comfy.org/tutorials/video/pika/pika-h3-flex) | Local adapters, shared prompt format and scoped prompting observations |

**Portability:** the eight style-production skills identify MiniMax Hub dependencies. Their canvas tools, approvals, fixed defaults and orchestration are specific to that environment. This file extracts reusable creative mechanics; it does not claim those tools exist in another agent. The separate H3 prompt-writing skill is portable. [S3–S10; [skills index](https://github.com/MiniMax-AI/MiniMax-H3/blob/main/skills/README.md)]

**Removed in v6:** untraceable search-summary findings; arbitrary confidence grades and style rankings; duplicated latest-release history; unsupported claims of typography superiority and repeated-reference mechanics; preset-wide ban lists; model-wide 15-second assumptions; the hosted-only Pika classification; and stale music-skill path naming.

**Retained and strengthened:** medium/material/motion recipes, explicit hybrid ownership, photographic restraint, product fidelity, style continuity, independent product anchors, exact text as a verification task, flexible creative mood, and evidence scoped to the actual base/derivative/runtime.

**Maintenance:** add a style recipe when it is useful to a real task. Only call it model-validated when a traceable H3 video and workflow have been inspected. An official recipe, a good still, a marketing claim or a search snippet is insufficient for a success-rate claim.
