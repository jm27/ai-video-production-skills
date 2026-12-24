---
name: blender-to-ai-filmmaking
description: >-
  The Blender-blockout -> AI-video control method. Use when you want to direct an AI
  video model with a Blender animation as the motion/camera reference instead of
  hoping a text prompt gets the camera right. Covers the 5 control methods (motion
  reference, render passes, start-frame, greybox rig, virtual set), the photoreal
  start-frame step that unblocks realistic-human generation, and the video-reference
  model shortlist with pricing. Load whenever the user wants "use my Blender animation
  as the reference for the video" or a shot keeps failing on camera or blocking.
---

# Blender -> AI Filmmaking Control

Direct an AI video model with a Blender animation, so you own the camera, blocking,
layout, and timing instead of hoping text gets it right. This is the highest-leverage
technique for cinematographic control that pure text-to-video and image-to-video
cannot deliver.

## Why: models render, they don't direct

Video models are great renderers and poor directors. They have no persistent 3D
space, no fixed camera, no memory of scene layout across generations. Text prompts
make the model invent camera, timing, and layout every time. A Blender blockout
gives it the structure it's missing.

## The 5 control methods (pick per shot by control vs effort)

| Method | How | Effort | Control |
|---|---|---|---|
| **Motion reference (video->video)** | export a Blender blockout clip as the motion/camera reference for a video model | low-med | HIGH |
| **Render passes (depth/OpenPose/Canny)** | export control maps to condition ComfyUI/ControlNet (or Wan 2.2 VACE) | HIGH | VERY HIGH |
| **Start-frame control** | render one Blender frame, restyle photoreal, use as the video's first frame | low | med-high |
| **Greybox + character rig** | pose a rough 3D character to lock proportions + camera angle across shots | med | HIGH |
| **3D scene as virtual set** | build/scan an environment as a stable reusable background | med-high | HIGH |

For narrative work, **motion reference is the sweet spot** — precise camera + action
with minimal setup. Combine it with **start-frame control** for identity/composition.

## The core working method (motion reference + start frame)

1. Block the shot in Blender — animate character action + camera, rough shapes only
   ("less detail is better"; cubes stand in for characters, the blockout is for spatial
   reference, not beauty).
2. Export the Blender clip (video) AND its first frame (image).
3. Restyle the first frame to photoreal with an image model (Nano Banana / GPT Image),
   keeping composition + pose 100% locked:
   > "Use the provided image as the composition and pose reference. Keep composition
   > 100% exactly matching the sketch. Keep camera position and framing unchanged."
4. Feed the photoreal frame as the START FRAME + the Blender clip as the MOTION VIDEO
   to a reference-to-video model:
   > "Reference the character's actions and camera language from @Video."

## Why the photoreal start frame is essential (learned the hard way)

Feeding a RAW blockout video and asking the model to produce a realistic human gets
REJECTED (`content_policy_violation`) or produces a blockout->photoreal seam. The model
is being asked to conjure a human from boxes. The photoreal start frame carries the
identity; the video carries only the motion. Animate an already-real character along
the Blender camera — never "invent a human from a greybox."

## Video-reference models that take a video reference (verified)

- `minimax/h3-max/reference-to-video` — fal DEFAULT for image+video refs, ~$0.05-0.08/s,
  768p default. Proven working for the motion-reference method (takes `image_url` as the
  start frame + `reference_video_urls` as the motion). RECOMMENDED.
- `google/gemini-omni-flash/v1.1/reference-to-video` — explicit `reference_video_urls`
  (up to 3, each <=10s), ~$0.03/s.
- `luma/agent/ray/v3.2/video-to-video` — "re-renders existing video preserving source
  look+motion", ~$0.03/s.
- `minimax/h3/reference-to-video` — 2K, 3 video clips for motion.
- Seedance 2.0 / Kling O3 support motion refs via "Omni Reference" in Flick's UI.

Priced per second (~$0.03-0.08/s), so an 11s clip is ~$0.33-0.90. Trim clips to <=10s
where an endpoint caps the reference video at 10s.

## What did NOT work (avoid)

- `bytedance/seedance-2.5/us/reference-to-video` with a realistic-human prompt from a
  raw blockout video -> `content_policy_violation` (its own moderation leans against
  realistic human generation from references). It's not a prompt typo; the fix is the
  photoreal start frame, not rephrasing.

## Related skills

- `blender-previs` (headless bpy blockout animation — makes the clip this skill feeds in).
- `ai-video-production` (collaborator method + cinematography + continuity).
