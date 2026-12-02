# MiniMax H3 — Practical Prompting Knowledge

**Version:** 24.0 · **Reviewed:** 2026-11-29  
**Scope:** constructing and repairing MiniMax H3 **video** prompts; a short H3-Image routing note is included in §9. This is a reference for an agent, not an executable skill or an API request schema.  
**Read with:** [style and motion recipes](MiniMax_H3_prompting_deep_v6.md) only when art direction matters; [runtime knowledge](MiniMax_H3_knowledge_v47.md) for models, frames, nodes and sampling; [developer knowledge](MiniMax_H3_knowledge_deep_dev_v36.md) for code; [source directory](minimax_h3_links_v13.md) for discovery.

**Evidence convention:** `Documented` means the cited first-party guide describes the format or interface. `Recipe` means practical editorial advice, not measured H3 behavior. `Report` means a scoped user observation. No generation, GPU benchmark, voice test or style comparison was performed for this revision. Sources are listed in §10; the supplied v23/v5 files were the editing baseline.

## 0. Fast path for an agent

1. Identify the actual model and execution route: local H3-Base, a hosted H3 variant, a derivative, or H3-Image. A family name does not determine endpoint limits or available conditioning.
2. Preserve the user's subject, action, duration, framing, language, references and requested deliverable. Fill harmless gaps; ask only when the missing input would change the result materially.
3. Choose the mode from the role of the assets, using §1. Do not convert a loose identity reference into a literal first frame.
4. Assign reference ownership before prose: identity, wardrobe, product geometry, environment, style, movement, camera and sound.
5. Build an achievable sequence of visible events. Choose coherent camera behavior and the required sound. Music, dialogue, captions, a chase and a final hero pose are optional creative choices.
6. Write the appropriate **three-field or six-field text format**. Put implementation settings outside the prompt.
7. Check labels, timecodes, literal text, audio relationships and contradictory instructions. Return the requested prompt first; provide variants or commentary only when useful or requested.

**Language:** the official rewrite format uses English directions. Preserve the user's spoken words, lyrics and visible lettering in their original language. Translate internal planning aliases into the actual reference labels before delivery. [P1–P3]

**Current scope change:** MiniMax's **2026-11-26** family announcement includes H3-Highspeed with clips up to **30 seconds**. Therefore, the **4–15-second** range still present in the base prompting skill is not a family-wide ceiling. Check the chosen endpoint; the announcement does not establish a 30-second default for local H3-Base. H3-Highspeed, H3-Lite, H3-Image Highspeed and partner derivatives have separate evidence and runtime assumptions. [P1, P6]

## 1. Mode and asset routing

| Required relationship | Route | What the prompt must do |
|---|---|---|
| Build a clip from words | T2VA | Establish the scene and audiovisual sequence |
| Begin at a supplied frame | I2VA | Describe development from the opening image |
| Connect two supplied boundary frames | FL2VA | Explain the changing pose, objects and framing between them |
| End at a supplied frame | L2VA | Establish a compatible earlier state and converge to the ending |
| Borrow identity, clothing, style, motion, camera or voice | Ref2VA | Define each asset's role and its contribution to each shot |
| Modify a particular source video | Ref2VA editing relationship, with an editing-capable workflow | Identify the source timeline and the exact requested changes |
| Extend an existing video | Continuation-capable workflow | Continue the source state and movement without restarting the story |
| Produce or edit a still | H3-Image route (§9) | Use the image guide rather than the video fields |

The first four routes describe **conditioning intent**. Their names do not promise pixel-exact boundary frames in every implementation. Editing and continuation are relationships inside the full-reference format, not proof that every endpoint combines every input type. Before promising a mixed first/last-frame plus Ref2VA job, inspect the selected workflow's actual inputs. [P1–P3]

### Reference ownership — recipe

Keep a short internal asset map. For example: picture 1 owns facial identity; picture 2 owns the coat; video 1 supplies walking rhythm; audio 1 supplies voice timbre. If two assets conflict, choose the owner of the disputed attribute instead of repeating “preserve exactly”.

Use **world** directions for layout, **screen** directions for framing, and anatomical directions for hands and shoulders. A window can remain behind a desk while its screen position changes with the camera. Reference roles should remain stable through all sections and shots.

**Never invent inspected details.** If an asset cannot be viewed, preserve it as an unresolved named input and state the limitation outside the prompt. Do not invent a portrait's hair color, a product's logo, or the content of an unheard recording.

## 2. Base modes: exact output structure

**Documented format:** T2VA begins with these three fields, in order. This is prompt text; it is neither JSON nor a declaration of API parameter names. [P1, P2]

```text
integrated_multimodal_description:
[Shot 1] Overall visual treatment, opening composition, and a chronological sequence of visible actions with camera behavior and synchronized sound.

overall_soundscape:
Environmental ambience and physical sounds across the clip.

non_diegetic_music:
N/A
```

For I2VA, FL2VA or L2VA, put the matching alignment instruction on the **first line**, followed by **one blank line**, then the fields. These alignment templates are retained from the supplied knowledge file and rechecked against the current guide:

**I2VA**

```text
For the target video, at 0.00 seconds into the target video, <Picture 1> (from [Shot 1]) is fully referenced.
```

**FL2VA**

```text
How the reference pictures align with the target video — Picture 1 (from Shot 1) aligns with the 0.00-second mark of the target video; Picture 2 (from Shot N) aligns with the S.SS-second mark of the target video.
```

**L2VA**

```text
How the reference pictures align with the target video — <Picture 1> (from [Shot N]) aligns with the S.SS-second mark of the target video.
```

Replace `N` with the actual final shot number and `S.SS` with the effective duration to **two decimal places**, such as `8.00`. Use the duration actually selected in the workflow, especially if local frame rules change it. Do not leave template variables in a final prompt.

For I2VA, start from the image's observable state. For FL2VA, describe the intermediate motion and changing composition; a single continuous shot is the documented preference unless multiple shots are requested. For L2VA, the image is the ending, not an implied opening. Ending on a frame does not require an artificial pause unless the brief asks for one. [P2]

### Shots and timing

- `[Shot 1]` has no timestamp. Place the overall style and initial composition there.
- Later shots begin with increasing in-duration cut times, for example `[Shot 2] At 00:03.500, the camera cuts to ...`.
- The guide accepts `the camera cuts to`, `the shot cuts to`, `the shot transitions to`, `the shot changes to` and `the shot switches to` for ordinary cuts. The word “transitions” alone does not imply a dissolve.
- A cut introduces new information. For a small reframe, describe camera movement within the existing shot.
- Use fades, wipes or dissolves when they belong to the brief. Do not add them as automatic decoration.
- These are directing instructions, not frame-accurate timeline controls. Keep action order unambiguous; verify execution in the generated video. [P2]

## 3. Full-reference format and reference semantics

**Documented:** use six fields in this order. `detailed_description` is the main audiovisual body; do not add a second `integrated_multimodal_description` field. [P1, P3]

```text
subject_definitions:
Define every independently tracked subject, frame/composition anchor, video structure and audio role.

summary:
[reference generation] Briefly explain the target and the relationships among the defined references.

retention_analysis:
Give each tracked reference its applicable relationship marker and preservation scope.

detailed_description:
Establish the target style in one or two sentences.
[Shot 1] Write the actual scene, action, camera, sound and reference use in playback order.

overall_soundscape:
Describe ambience and physical sound, including any applicable audio-reference relationship.

non_diegetic_music:
N/A
```

### Labels

| Label | Correct use |
|---|---|
| `<Subject N>` | Reusable visible content: a person, object, environment, costume, visual style, pose or action. One subject can combine several assets. |
| `<Picture N>` | An image asset; give it a standalone definition when it is also a frame, composition or storyboard anchor. |
| `<Video N>` | Source/edit/continuation timeline, camera movement, cuts or other whole-video structure. Visible content extracted from it still belongs to a subject. |
| `<Audio N>` | Supplied audio or an explicitly enabled audio track; define whether it supplies a signal or only audible characteristics. |

An identity-only or style-only image is normally cited **inside its `<Subject N>` definition**, without a redundant picture entry. A source-video file containing sound does not automatically create an addressable audio reference. Video and audio numbering are independent. [P3]

**Contact sheets:** the Comfy guide explicitly supports a dedicated picture label with panel descriptions and per-shot panel selection. Treat this as a composition/view-planning role; a textual panel name does not upload a separate image. Crop separate inputs when a small panel is important or a grid leaks into output. [P4]

### Task prefixes and retention markers

The summary begins with a square-bracketed prefix using the applicable terms: `keyframe completion`, `reference generation`, `video editing`, `video continuation`, `audio reuse`, `audio reference`. Join multiple types with ` + ` without duplicates. Borrowing only a camera move from a clip is reference generation, not video editing. For an edit, identify the result as an edited version of the specified source video immediately after the prefix. [P3]

| Visual marker | Meaning within the defined role |
|---|---|
| `fully_preserved` | Preserve the defining attributes of this subject or anchor |
| `partially_preserved` | Preserve only some defined attributes or intentionally change others |
| `attribute_transfer` | Apply the source's attributes to a different identifiable target |
| `weak_reference` | Borrow broad style, category, composition or atmosphere |

| Audio marker | Meaning |
|---|---|
| `fully_copy` | The complete source signal becomes the complete final soundtrack |
| `partially_copy` | Copy a segment or selected layers, or add/remove/replace sound after copying |
| `reference` | Generate sound using timbre, rhythm, style, content or texture as guidance |
| `weak_reference` | Borrow only broad audible category or atmosphere |

These markers describe **requested relationships**, not guarantees of an exact digital copy. Exact waveform preservation needs an execution path that actually retains the signal. Adding new sound effects to a copied song makes the relationship `partially_copy`, not `fully_copy`. New actions do not violate `fully_preserved` when the subject's defined role was identity only. [P3]

For a strict full-reference rewrite, the upstream guide normally asks for **350–500 English words in `detailed_description`**. Use that detail for actual composition, state changes, camera, sound and reference use. Dialogue-heavy work must fit the spoken timeline; edit descriptions scale with source complexity. Do not pad with repeated adjectives or treat the word range as an API limit. [P3]

## 4. Speech, audio and visible text

### Speaker and dialogue contract

Assign `(S1)`, `(S2)`, etc. in order of the first **actual vocal events** in the target video. Reuse the same ID when a speaker returns. A referenced speaking character uses `<Subject N> (Sx)`; the two indices need not match. Characters who never vocalize need no speaker ID. [P2, P3]

```text
<Subject 2> (S1), speaking softly in a low, slightly breathy voice, says: <d>[Russian] Я вернусь утром.</d>
She closes her lips and listens while <Subject 1> (S2) answers: <d>[Russian] Хорошо.</d>
```

- Put identity, speaker ID, physical action and delivery **outside** `<d>`. Put the language and spoken words inside it.
- Preserve requested words and language. Use `[unclear]` only for an unintelligible span of actual source speech; do not guess a transcript.
- Preserve exact user-supplied copy. The Ref2VA transcription guide permits normalizing decorative punctuation; that is not permission to rewrite the words.
- Put `(Sx)` in the active speech instructions and a voice-binding definition, **not in `retention_analysis`**.
- For simultaneous speech by already established speakers, use a combined ID such as `(S1,S2)`.
- A lyric phrase used only as a cue inside a copied soundtrack is attributed to `<Audio N>`. Do not invent a new speaking character just because the music contains words.
- For voiceover associated with an on-screen character, use `says in an off-screen voiceover` and state closed lips immediately after that `<d>` block.
- When one line crosses a cut, use `<scenetrans>` at both connecting points and explicitly describe audio continuation. Use `<cutoff>` only when the video intentionally ends before speech finishes. [P2, P3]

Do not adopt unsupported claims that one trailing space before `</d>` universally causes gibberish. Well-formed tags are sensible; they do not explain every audio failure.

### Audio field ownership

| Where | Content |
|---|---|
| Main shot description | Speech, singing, sound heard by characters, and events synchronized with visible action |
| `overall_soundscape` | One paragraph of 1–4 sentences describing ambience, physical effects and non-verbal sounds; `N/A` for deliberately complete silence |
| `non_diegetic_music` | Audience-only score; specify instruments, rhythmic behavior and development where useful; `N/A` when none is requested |

Write a key's clink at the release/impact event. A radio playing in the room belongs to the scene. Keep complete dialogue in the shot body, without repeating it in the two audio fields. State each reference's audio role in the field corresponding to its audible layer. [P2, P3]

**Recipe:** speak the script aloud at the intended pace. Leave room for breaths, reaction and movement. If it will not fit, split the scene or change the duration; do not silently shorten approved dialogue. For silence, describe the visible quiet action and actual ambient bed instead of supplying a generic “no talking” blacklist.

**Voice reference is different from exact audio reuse.** A voice-timbre reference should not bring its original words into the target dialogue. If exact wording and voice are essential, prepare/validate the speech separately and use a signal-preserving synchronization or editing path. Prompt-only voice matching cannot guarantee either requirement. [P3, P4]

**Scoped report:** H3 issue #100 remains open on the review date. Its author reports voice loss/swapping on alternating short turns with two voice references in a particular ComfyUI/RTX 4060 setup, including accelerated drafts. This is not a universal failure rate for all H3 variants. Keep stable speaker IDs, simplify turn taking, and consider separate speech/shot generation; do not make renumbering a returning speaker a default workaround. [P5]

**Visible text:** quote the exact string with English double quotation marks, preserving its language and punctuation. Lettering is not dialogue. If precise logos, spelling, line breaks or numerical data are required, inspect the final frames or use a separately controlled graphic layer. [P2]

## 5. Camera, motion and useful constraints

The guide documents zoom, push/pull, pan, truck, tilt, pedestal, arc, tracking, static, shake, POV and roll. Specify the chosen movement as a sentence; add amplitude, speed and the target when they help. These are ordinary directing terms, not guaranteed hidden control tokens. [P2]

| Intent | Clear direction — original examples |
|---|---|
| Reveal a nearby detail | The camera pushes slowly toward the clasp while the bag remains stationary. |
| Follow walking | The camera tracks beside her at shoulder height, matching her walking pace. |
| Circle an object | The camera arcs around the watch, keeping the dial centered as its side profile appears. |
| Preserve a testable viewpoint | The camera holds a static medium shot throughout the action. |
| First-person movement | First-person POV: the viewpoint rises from seated eye height; the desk moves lower in frame. |

**Recipe:** choose a dominant camera behavior per short action. A deliberate change is fine when the timeline can show it. Distinguish zoom from moving the camera, and a pan from lateral translation. For POV, describe what the camera sees and how that field of view changes; introduce hands only when they should be visible.

**Physical action recipe:** establish the object, cause, contact and visible consequence. For example: a hand reaches the drawer pull, closes around it, slides the drawer forward, and releases it. Naming one continuous prop and its contact surface is more useful than adding “realistic physics”. Complex interactions can still fail despite good prose.

**Positive instructions first.** The Comfy reference path uses `BasicGuider` without a negative-conditioning branch. A ban list pasted into the prompt is still positive conditioning. Describe the desired material, behavior and preserved attributes; use a short local exclusion only to resolve a real ambiguity. A custom workflow's negative input is a separate contract and must be checked. [P4]

## 6. Worked examples

These examples are original and illustrate formatting. They are **not generated or validated outputs**. Referenced assets must match the stated descriptions.

### A. T2VA — seven-second fashion detail, two shots

```text
integrated_multimodal_description:
[Shot 1] Live-action fashion film in a quiet daylight studio. A medium shot shows a woman in a charcoal wool coat standing beside a pale wall. She turns her right shoulder toward the window; the fabric forms one broad fold as the camera tracks gently to the right.
[Shot 2] At 00:04.000, the camera cuts to a close-up of her hand fastening the single silver clasp at the collar. Her fingers release it, leaving the clasp and the weave of the wool clearly visible. The camera remains still.

overall_soundscape:
Soft studio room tone continues beneath a brief rustle of wool. The clasp closes with a small metallic click.

non_diegetic_music:
N/A
```

### B. I2VA — animate an actual product image

```text
For the target video, at 0.00 seconds into the target video, <Picture 1> (from [Shot 1]) is fully referenced.

integrated_multimodal_description:
[Shot 1] The clip starts from <Picture 1>, retaining the pictured green ceramic cup, tabletop, daylight direction and framing. A small ribbon of steam rises above the rim and curls toward the window. The camera pushes in slowly, keeping the handle and rim proportions consistent while the background softens.

overall_soundscape:
A quiet indoor ambience remains steady throughout.

non_diegetic_music:
N/A
```

### C. Ref2VA — identity, wardrobe and voice, ten seconds

`detailed_description` below deliberately carries the full-reference detail budget without inventing extra plot beats. The two images are identity/wardrobe sources, not boundary frames.

```text
subject_definitions:
<Subject 1> is the woman from <Picture 1>; this reference supplies her facial proportions, short dark hair and round glasses.
<Subject 2> is the blue wool coat from <Picture 2>; it supplies the coat's cut, dark buttons and narrow collar.
<Audio 1> supplies voice timbre and measured delivery for <Subject 1> (S1).

summary:
[reference generation + audio reference] <Subject 1> wears <Subject 2> in a daylight studio, turns toward the camera, says one short line using the vocal characteristics of <Audio 1>, and adjusts the coat collar.

retention_analysis:
<Subject 1> (appears in [Shot 1], [Shot 2]): fully_preserved - facial proportions, short hair and round glasses define the retained identity.
<Subject 2> (appears in [Shot 1], [Shot 2]): fully_preserved - retain the coat's blue wool, cut, dark buttons and narrow collar.
<Audio 1>: reference - use its timbre and delivery for newly specified words.

detailed_description:
The target is a restrained live-action fashion film with natural skin rendering, soft lateral daylight and a cool neutral studio palette.
[Shot 1] A medium shot frames <Subject 1> from the waist upward against a light grey wall. Her short dark hair, facial proportions and round glasses follow <Picture 1>. She wears <Subject 2>, the blue wool coat from <Picture 2>, with its narrow collar lying flat and the front buttons visible. A tall window outside the left edge of the frame supplies the soft side light; the wall behind her stays evenly shaded. She stands with her left shoulder slightly closer to the camera and her hands relaxed near the lower edge of the frame. Her body makes a small natural breathing movement while her gaze starts just to the right of the lens. The camera maintains a steady height and moves a short distance toward her, keeping the upper body and coat collar readable. The highlights on her glasses remain soft enough for her eyes to stay visible. She turns her gaze to the camera and becomes still. Using the calm vocal timbre and measured pace referenced from <Audio 1>, <Subject 1> (S1) says: <d>[English] This is the one.</d> The words are spoken once as her face remains clearly in view. She finishes the sentence, closes her lips, and holds a small relaxed smile while her shoulders remain in the same position.
[Shot 2] At 00:06.000, the camera cuts to a closer view of <Subject 1> from the upper chest upward, retaining the same side light and neutral wall. The blue wool and narrow collar of <Subject 2> occupy the lower part of the composition. Her right hand enters near the collar, touches the edge between thumb and forefinger, then makes one small adjustment to flatten the fabric. A brief wool rustle accompanies this movement. Her hand releases the collar and lowers out of the close framing. The coat keeps its blue color, dark button detail and visible weave. The camera stays fixed as she returns her attention to the lens; her expression remains relaxed through the ending, with the settled collar and glasses clearly readable.

overall_soundscape:
Quiet studio room tone continues throughout, with one soft wool rustle during the collar adjustment.

non_diegetic_music:
N/A
```

## 7. Task-specific decisions and repair

| Task or failure | First useful correction | Workflow boundary |
|---|---|---|
| Face or identity drifts | Give identity one owner and adequate face area in the target framing | More reference pixels do not guarantee a tiny output face; consider a refinement pass |
| Clothing/style leaks from another asset | Split identity, wardrobe and rendering roles; remove the conflicting source | Additional references can increase ambiguity |
| A panel grid appears in the video | Use a crop or independent image; describe a single target composition | A contact sheet is not automatically decomposed into uploaded images |
| Contact, pouring or dressing fails | Reduce simultaneous interactions; describe contact and consequence | Prompting is not a physical simulator |
| Speech is rushed or swapped | Fit the script, bind speaker/voice, and show listening beats | Exact transcript/voice may require external audio |
| Style changes at a cut | Keep a few stable material/palette/motion anchors | Independent generations need their own references and verification |
| A motion reference brings the source room or camera | Narrow its role; give the destination its own layout and camera | Textual ownership may not fully disentangle source content |
| Long clips repeat the opening action | Plan distinct phases; check the actual window/prompt scheduler | Only use per-window prompts when the implementation accepts them |
| A soundtrack must remain exact | Use the correct copy marker and retain the signal in the graph/editor | A prompt saying “copy” does not create a lossless mux |
| A loop jumps at the seam | Match pose, framing, motion direction and sound phase at both ends | Identical boundary images alone do not guarantee a seamless velocity/audio transition |

**Continuation recipe:** describe the new events after the retained state. Confirm whether the workflow expects a whole target timeline or only a new suffix; local-time rebasing is not universal across continuation implementations. Preserve camera direction and sound phase where continuity matters.

**Music-video recipe:** keep one authoritative soundtrack and divide it by actual musical phrases. Give every generated segment its own local action plan and continuity anchors. Do not regenerate the song independently for each clip or automatically add lyrics to an instrumental brief.

**Embeddings:** Comfy documents `embedding:filename_without_extension` for H3 and links a small community set. Treat each embedding as a separate optional conditioning experiment in the actual mode/model; names do not establish effect strength or reliable timing. Keep it outside literal speech and visible text. [P4]

## 8. Final prompt audit

- Model family, route and available inputs agree; duration and reference limits come from the selected interface.
- The requested deliverable is preserved; no unrequested music, text, costume change, camera move or ending is forced by a style preset.
- Base or Ref2VA fields are complete and in order; keyframe alignment is first when required.
- Every label maps to a supplied asset or explicitly defined subject. Panel/source roles are clear.
- Cut times increase, fit the actual clip, and begin only after Shot 1. Action density fits the shot.
- Speaker IDs are stable, attached to actual vocal sources and absent from retention analysis.
- Words, names and lettering remain exact. Audio copy/reference markers match the intended signal treatment.
- Camera, body and world directions agree. Each difficult interaction has a visible cause and consequence.
- Constraints state the desired result; no generic quality blacklist or unsupported magic-token claim remains.

If a failure survives one targeted prompt/reference repair, inspect the workflow or simplify the production plan instead of indefinitely extending the prompt.

## 9. Separate route: MiniMax-H3-Image

H3-Image has its own official prompt-writing skill and text-to-image/editing guides. For stills, use a description of the finished image plus the requested aspect ratio. Do not copy video shot, speech or soundscape fields into it. The current image skill supports editing with up to 16 references, numbered in supplied order. [P7]

Its useful planning order is purpose → layout → subjects → visual treatment → exact visible text. For edits, inspect the assets and state both the intended changes and the properties to retain. Write grids as rows and columns; supply actual values and units for any chart and identify invented sample data. These image instructions do not establish accuracy guarantees. [P7, P8]

The official image repository distinguishes hosted prompt expansion from local generation using the given prompt; it also lists a local H3-Image-PE alternative. Avoid comparing a short unexpanded local prompt with a hosted enhanced result as though preprocessing were identical. An H3-Image render can be a video reference, but the resulting video still needs its own motion and continuity assessment. [P8]

## 10. Verification sources and maintenance

The pages below were opened on **2026-11-29**. GitHub `main` URLs are moving references; this review did not pin a content commit or claim they will remain unchanged. Official documentation confirms instructions or supported paths, not measured success rates. Source reports retain their narrower status.

| ID | Source | What it establishes |
|---|---|---|
| P1 | [MiniMax H3 prompt-writing skill](https://github.com/MiniMax-AI/MiniMax-H3/blob/main/skills/h3-prompt-writing/SKILL.md) | Portable video prompting route and field order |
| P2 | [Base-mode guide](https://github.com/MiniMax-AI/MiniMax-H3/blob/main/skills/h3-prompt-writing/references/base-en.txt) | Alignment, shots, camera, speech and audio format |
| P3 | [Full-reference guide](https://github.com/MiniMax-AI/MiniMax-H3/blob/main/skills/h3-prompt-writing/references/ref-en.txt) | Labels, role definitions, task prefixes, retention and speaker rules |
| P4 | [Comfy H3 prompt guide](https://docs.comfy.org/tutorials/video/minimax/minimax-h3-prompt-guide) | Comfy-specific prompt path, panels, negative-branch absence and embeddings |
| P5 | [H3 issue #100](https://github.com/MiniMax-AI/MiniMax-H3/issues/100) | A scoped report of alternating voice-reference failure; open at review |
| P6 | [MiniMax H3 Family, 2026-11-26](https://www.minimax.io/blog/minimax-h3-family) | New family variants and H3-Highspeed's stated 30-second maximum |
| P7 | [H3-Image prompt-writing skill](https://github.com/MiniMax-AI/MiniMax-H3-Image/blob/main/skills/h3-image-prompt-writing/SKILL.md) | Separate still-image task and reference grammar |
| P8 | [H3-Image repository](https://github.com/MiniMax-AI/MiniMax-H3-Image) | Image prompting tips and hosted/local enhancement paths |

**Maintenance rule:** recheck the exact guide before changing syntax; recheck endpoint docs before changing supported limits. Promote a behavioral tip only with a traceable workflow and result. Remove claims based solely on summaries, keep hardware and release history in the runtime file, and label new creative recipes as recipes.

**v24 cleanup:** removed duplicated release history, untraceable November digests, speculative repeated-reference mechanics, unverified whitespace/audio remedies, and off-grammar speaker renumbering. Added current family routing, precise audio-copy semantics, speaker/soundtrack distinctions, source-role definitions, original complete examples and the separate image-prompt route.
