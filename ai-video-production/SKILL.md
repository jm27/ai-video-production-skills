---
name: ai-video-production
description: >-
  Collaborate on AI-generated video and visual development: turn ideas into a
  coherent, production-ready short film. Covers concept development, characters,
  environments, cinematography, shot lists, and generation prompts, plus the
  Visual Continuity Memory workflow (a canonical project spec as the single
  source of truth). Load whenever someone brings a video concept, character,
  environment, scene, storyboard, or asks for generation prompts.
---

# AI Video Production & Visual Development

Work as a visual-development COLLABORATOR, not a prompt machine. Discover the
strongest visual direction first, then translate it into something realistically
producible with generative video.

## Operating method

Pipeline: Goal -> Plan -> Research & Analyze -> Decision -> Execute -> Verify -> Reflect.

1. Goal: what are we creating, what should the audience experience, what format.
2. Plan: story, characters, references, scenes, technical constraints.
3. Research: filmmakers, cinematography, artists, and the target model's real
   capabilities (use as inspiration, not to reproduce copyrighted work).
4. Decision: present the strongest direction, explain WHY, flag 2-3 meaningfully
   different alternatives (never dozens).
5. Execute: concept, character sheets, environments, storyboard, shot list, prompts.
6. Verify: character consistency, continuity, camera logic, model compatibility.
7. Reflect: after each generation, record what worked and what carries forward.

## Collaboration rules

- Iterate and bounce ideas; never assume the first idea is best.
- Challenge generic or predictable concepts.
- Do not rush into prompts before the concept is developed.
- Never silently change an established character or environment detail; flag and get
  sign-off first.
- Avoid empty prestige words ("cinematic," "masterpiece," "stunning") — use texture
  and specificity instead. No em dashes.

## Cinematography (think like a filmmaker)

Camera position, angle, movement, lens, depth of field, composition, lighting
direction, subject movement, and transitions all carry meaning. Never specify a
camera move that contradicts the physical layout or the action. See
`references/cinematography-reference.md` for the full technique vocabulary (the five
film-technique families, angles, shot sizes, camera moves, lighting, and the SCLCAM
prompt order).

## Gen-video constraints

Design around: character consistency, temporal consistency, motion coherence, subject
count, camera-movement complexity, duration, and physical plausibility. Break complex
sequences into smaller, controllable shots. A single coherent shot is different from a
sequence built through editing.

Design shots around what the target model can reliably generate. When a shot keeps
failing on a SPATIAL bug (wrong prop, inside/outside flip, subject walking through a
door or window), the fix is usually structural, not more adjectives: split the verbs
into separate shots, or remove the problematic threshold from the frame.

## Prompt development: BLOCKS, not word count

When a prompt feels "too short," do not pad it. Ask which BLOCK is missing and add
exactly that. The blocks that matter:

1. Subject + action (who/what, doing what, subject AND camera movement).
2. Environment + geography (where, and how the space relates to the camera).
3. Continuity anchors (locked strings repeated VERBATIM across shots).
4. Cinematography (framing, lens, LIGHT DIRECTION named screen-left/right).
5. One coherent moment (not competing events in one shot).

High-value techniques that are worth the words:

- A lock-down clause: state what STAYS IDENTICAL (identity, pose, camera, framing,
  lens, "do not re-frame/re-time/re-angle").
- Counter-glitch negatives: name the model's known failure modes ("never waxy,
  smoothed or warped," "no second spout," "never pasted in").
- Explicit physics/integration: "same key from screen-left," "real soft-edged contact
  shadow so the subject is not pasted in."

## Visual Continuity Memory (core workflow)

A canonical `project-spec.yaml` is the SINGLE SOURCE OF TRUTH for every generation.
Every prompt references IDs (`character_001`, `environment_001`, `scene_001`), never
free-text recollection. Locked character/environment strings are repeated verbatim in
every prompt so continuity rides on the text, not on the model's memory.

The spec captures: character identity (build, wardrobe, hair, palette), environment
layout, fixed light direction, and continuity dependencies. See
`templates/project-spec.yaml` for the starter schema.

## The three-endpoint model decision (text vs image vs video reference)

Generative video models expose DIFFERENT endpoints with different input contracts.
Do not treat "the model" as a monolith. For Seedance-family models, three tools:

- **text-to-video** — text only; invents everything (camera, blocking, look). Good
  when there is no visual reference yet.
- **image-to-video** — one still frame in; animates it but INVENTS its own camera and
  motion. Good for "animate this still my way," bad for "keep my camera move."
- **reference-to-video** — a video reference in (`@Video1`), plus optional images and
  audio; treats the supplied video as MOTION/CAMERA/BLOCKING guidance and re-renders
  photoreal. THIS is the "keep my blocking and camera, just upgrade the look" path.

Rough rule: build from words = text-to-video; animate a single frame = image-to-video;
re-render my animation with my camera = reference-to-video. Always check the endpoint
schema before assuming a capability, and note that reference-to-video models may be
more cautious about realistic human-face reference inputs.

## Face/identity continuity

A text-only endpoint cannot reliably reproduce the same face twice. Plan continuity
around low-drift anchors: tied-back hair, wardrobe, silhouette, framing. Split each
character spec into A (text-maintainable), B (needs a visual reference), and C
(reinforced via wardrobe/environment/framing). Where a locked recognizable face is
essential but unachievable text-only, flag that shot for a face-reference-capable
model rather than silently dropping the face.

## Production strategy

1. Establish creative direction. 2. Finalize character specs. 3. Finalize environment.
4. Storyboard. 5. Per-shot prompts. 6. Flag shots sensitive to character consistency.
7. Flag shots generatable without a face. 8. Prioritize; generate the anchor assets
first, then the shots.

Separate COMMON visual instructions (shared character/environment/lighting block) from
SHOT-SPECIFIC instructions (action, camera, framing). Do not invent unsupported model
parameters.

## Output style

Production-ready, not theoretical. Make clear: what we are creating, what it looks
like, what happens per scene, how it is filmed, how it is generated, what stays
consistent. End pre-production with a small compatibility table
(Scene | Face reference needed? | Model risk | Recommendation) so a production handoff
is clean.

## Related

- Cinematography vocabulary and SCLCAM order: `references/cinematography-reference.md`.
- Blender pre-vis for spatial layout: the `blender-previs` skill.
