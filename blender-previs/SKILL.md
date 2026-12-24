---
name: blender-previs
description: >-
  Build headless Blender (bpy) blockout pre-vis animations to lock layout, camera,
  and light direction before generating AI video. Use when you want a 3D walkthrough
  or reference animation to feed a video model, or when building a Blender scene from
  a CLI agent without the Blender GUI. Covers the proven bpy idioms, lighting,
  blockout character rigging, door-hinge animation, camera aiming, and the
  render-to-mp4 pipeline.
---

# Blender Pre-Vis (headless bpy)

Build Blender pre-vis reference animations deterministically from a CLI agent. The
output is a `.blend` plus an `.mp4` that locks LAYOUT, CAMERA, and LIGHT DIRECTION.
That layout is then either transcribed into a text prompt, or (better) fed directly
to a video model via its image-to-video or reference-to-video endpoint.

## When to use

- Building a scene blockout / walkthrough as a reference for AI-video generation.
- Any Blender work run headless (no GUI, no MCP socket), with checked-in,
  reproducible `.py` scene scripts.

## Why headless bpy (not an MCP addon)

Headless bpy (`blender --background --python script.py`) is deterministic and
version-controllable: each scene is a checked-in `.py` file. A Blender MCP server
needs a running GUI plus a socket, which is overkill for reproducible reference
renders. Use MCP only if you later need live sculpting in the Blender UI.

## Environment (Windows notes that generalize)

- Locate Blender first: reference it as `BLENDER="/path/to/blender/blender.exe"` and
  check with `blender.exe --version`.
- The git-bash/MSYS shell mangles `/tmp/...` paths. Write helper scripts to a real
  project path, never `/tmp/`.
- `ffmpeg` is used for the frame-sequence-to-mp4 encode.

## Proven bpy idioms (do NOT hand-roll alternatives)

1. **Aiming (camera + lights):** use `direction.to_track_quat("-Z", "Y")`, never
   `atan2` (a hand-rolled atan2 look-at produces a frozen camera / "gray screen").

   ```python
   from mathutils import Vector
   def point_at(obj, target):
       direction = Vector(target) - obj.location
       obj.rotation_euler = direction.to_track_quat("-Z", "Y").to_euler()
   ```

2. **Keyframe animation:** pre-compute keyframes with `obj.keyframe_insert(data_path=...)`
   and let Blender interpolate. Use dense keyframes (`range(start, end, 3)`) with
   LINEAR interpolation. Do NOT drive every frame with a `frame_change_pre` handler,
   and do NOT key the camera rotation independently of its position.

3. **Coherent blockout character (no armature):** one Empty `root`, child limbs whose
   origins sit at the JOINTS (not the object center), swing via `rotation_euler`.

   ```python
   def add_limb(name, hip, length, radius, mat, parent):
       bpy.ops.mesh.primitive_cylinder_add(radius=radius, depth=length,
           location=(hip.x, hip.y, hip.z - length/2))       # center BELOW the joint
       o = bpy.context.object; o.name = name
       o.data.materials.append(mat)
       bpy.context.scene.cursor.location = hip
       bpy.ops.object.origin_set(type="ORIGIN_CURSOR", center="MEDIAN")  # origin -> joint
       o.parent = parent
       return o
   ```

   Skipping `origin_set` makes limbs orbit their center ("boxes not tied together").

4. **Door / pivoting object:** move the object's OWN origin to the hinge edge, then
   rotate the object directly. Do NOT parent to a floating Empty and set
   `matrix_parent_inverse` (that produced a door floating off its hinge).

   ```python
   bpy.context.scene.cursor.location = hinge
   bpy.context.view_layer.objects.active = door
   bpy.ops.object.origin_set(type="ORIGIN_CURSOR", center="MEDIAN")
   # then keyframe door.rotation_euler.z directly (0 -> open -> 0)
   ```

5. **Materials:** `mat.use_nodes = True`, set Principled BSDF inputs (Base Color,
   Metallic, Roughness, Emission), and set `mat.diffuse_color` for viewport fallback.

6. **Lighting (visible, not black):** a sun KEY aimed with `point_at`, an AREA fill,
   and a world Background with real strength (0.7-1.1). Omitting these renders near-black.

## Blocking lessons (camera + character motion)

- **"Walk in WITH the character" follow camera:** keyframe camera POSITION (~every 12
  frames) trailing at a constant ~2m standoff, and set ROTATION each keyframe via
  `to_track_quat` aiming at the head. Do not let the camera overlap the subject.

- **"Camera stays at the door, faces forward, captures the whole scene":** if the
  direction is a fixed establishing shot, key the camera to YAW LOCKED (constant yaw)
  with only a forward dolly. Verify yaw stays constant; a "sharp turn" is a bug.

- **"Stop in front of the prop, do not operate it":** land the character a short step
  BEFORE a prop (stop position = prop position + offset), not ON it. Avoids an invented
  contact action and avoids pressing the subject against a wall the camera cannot frame.

- **Gate the walk cycle:** swing arms/legs ONLY during walking windows; key limbs to
  neutral (rotation 0) during pauses so the figure reads as standing, not walking in
  place.

- **The breath beat:** a held moment reads alive with a subtle torso-scale keyframe
  (1 -> 1.02/1.04 -> 1) over the pause.

- **Place props where a real room would have them** (a light switch near the entrance,
  not at the far wall edge). Real placement solves the framing problem for free.

## Verify headless (without a vision tool)

You cannot see the render, so verify numerically:

- **Brightness:** PIL/numpy mean pixel. 80-120 visible, <30 black, >200 blown out.
- **Framing — the geometric check (trust this, NOT color counts):** project the head's
  world position into the camera local axes and check the angle. Counting
  character-colored pixels is an UNRELIABLE proxy: it collapses when the subject turns
  their back or lights brighten, even when they are dead-center.

  ```python
  mw = cam_eval.matrix_world
  fwd = (mw.to_quaternion() @ Vector((0,0,-1))).normalized()
  right = (mw.to_quaternion() @ Vector((1,0,0))).normalized()
  up = (mw.to_quaternion() @ Vector((0,1,0))).normalized()
  to_head = head_world - mw.translation
  depth = to_head.dot(fwd)                                   # >0 = in front
  angH = math.atan2(abs(to_head.dot(right)), depth)          # <~35deg = on screen
  angV = math.atan2(abs(to_head.dot(up)), depth)
  ```

  A head at depth 2-5m with angH/angV under ~15deg through the whole clip = framing
  is correct.
- **Camera motion:** dump `obj.matrix_world.translation` across frames to confirm a
  frozen/stuck camera or an accidental yaw turn.

## Pitfalls (all hit and fixed)

- `render.samples` is gone in Blender 5.x; Cycles samples live on
  `bpy.context.scene.cycles.samples`. Prefer `BLENDER_EEVEE` for fast pre-vis.
- A "gray screen" = camera not aimed at the scene; use `point_at` and verify the
  forward vector.
- A "weird transition" in the mp4 = camera keyframed too sparsely, or a broken pivot.
- Character "no shape / boxes not tied together" = limb origins not at joints.
- `frame_change_pre` does not reliably re-aim per frame; use pre-computed keyframes.

## Render-to-mp4

```python
# per frame: scene.frame_set(f); scene.render.filepath = png; bpy.ops.render.render(write_still=True)
# then:
subprocess.run(["ffmpeg","-y","-framerate",str(fps),"-i","f%04d.png",
    "-c:v","libx264","-preset","fast","-crf","20","-pix_fmt","yuv420p","out.mp4"], check=True)
```

Deliver the `.blend` as the primary artifact (open in Blender to scrub/orbit) plus the
`.mp4` for a quick watch. The mp4 is just encoded frames; if something looks wrong, it
is in the scene, not the encode.

## The spatial-anchor loop

After the Blender still/animation locks the layout, either (a) transcribe those
constants verbatim into a text prompt (door/counter/switch positions, key-light
direction, camera height/lens), or (b) feed the animation directly to the video
model's reference-to-video endpoint. This is what eliminates wrong-prop /
walk-through-a-door / inside-outside spatial failures.
