# AI Video Production Skills

A small set of reusable skills for directing generative-video and pre-vis work:

- **ai-video-production** — concept development, cinematography, prompt construction,
  continuity, and the three-endpoint model decision (text vs image vs video reference).
  Plus `references/cinematography-reference.md` (film-technique vocabulary + SCLCAM
  prompt order) and `templates/project-spec.yaml` (the continuity source of truth).
- **blender-previs** — build headless Blender blockout animations to lock layout,
  camera, and light direction before generating video.
- **blender-to-ai-filmmaking** — the full Blender-blockout -> AI-video control method:
  the 5 control methods (motion reference, render passes, start-frame, greybox rig,
  virtual set), the photoreal start-frame step that unblocks realistic-human generation,
  and the video-reference model shortlist with pricing.

These are general-purpose skills. They assume a "collaborator, not prompt machine"
stance: develop the strongest visual direction before writing prompts, challenge
generic concepts, and treat spatial failures as a prompt-structure problem rather than
a "add more adjectives" problem.

## License

MIT.
