> Mirrored from [`docs/README.md`](https://github.com/twgmichael/Orlando-El-Bastardo/blob/main/docs/README.md) @ `1eb1b40` — the repo is canonical. Edit there, not here; hand edits are overwritten by the next sync.

# Orlando El Bastardo — Documentation

3D animation orchestration pipeline. Human-authored content is compiled into
validated scene specifications and exporter-ready files for Blender, Godot, and
USD workflows. A local LLM translates approved source content into structured
pipeline data — it does not generate pixels, fabricate imagery, or write story.

## Documents

- [Architecture](Architecture) — stack, processing pipeline, key principles
- [Schema](Schema) — canonical objects, SceneSpec/ShotSpec/cue design, intent boundary
- [Resources](Resources) — software, hardware, asset sources, licensing policy
- [Bar Scene](Bar-Scene) — first integration target: assets, marks, animations, cameras
- [Decisions](Decisions) — locked decisions from the research phase
- [Open Questions](Open-Questions) — unresolved design questions
- [vehicles/JOURNEYBLASTER.md](JourneyBlaster) — JB100 / JB5K ship design record

## World-building

- [world-building/SPACESCAPE.md](Spacescape) — deep-space environment: starfield, sun, planet; discovery, options, decision, implementation spec
- [world-building/FLIGHT-ANIMATION.md](Flight-Animation) — flight animation patterns: hero-in-rolling-ship tracking, two-phase choreography, sweep-hold-track camera

## Non-goals

- No generative video
- No pixel manipulation to hallucinate scenes
- LLM is not the primary writer of story content
- LLM does not author final production files without validation
