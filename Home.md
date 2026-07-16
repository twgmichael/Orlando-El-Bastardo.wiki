> Mirrored from [`docs/README.md`](https://github.com/twgmichael/Orlando-El-Bastardo/blob/main/docs/README.md) @ `dc7cc4b` — the repo is canonical. Edit there, not here; hand edits are overwritten by the next sync.
> Metadata: `reference` / `active` / canonical for `documentation_index` / created `2026-07-13T19:47:43-04:00` / updated `2026-07-16T10:13:39-04:00`

# Orlando El Bastardo — Documentation

3D animation orchestration pipeline. Human-authored content is compiled into
validated scene specifications and exporter-ready files for Blender, Godot, and
USD workflows. A local LLM translates approved source content into structured
pipeline data — it does not generate pixels, fabricate imagery, or write story.

## Documents

Public wiki publishing is controlled by front matter in each markdown file:
`wiki: true`, `wiki_group`, `wiki_page`, and `wiki_order`. `docs/local/**`
remains local-only and is always excluded from the wiki sync.

- [Architecture](Architecture) — stack, processing pipeline, key principles
- [Schema](Schema) — canonical objects, SceneSpec/ShotSpec/cue design, intent boundary
- [Resources](Resources) — software, hardware, asset sources, licensing policy
- [Bar Scene](Bar-Scene) — first integration target: assets, marks, animations, cameras
- [Decisions](Decisions) — locked decisions from the research phase
- [OPEN-QUESTIONS.md](https://github.com/twgmichael/Orlando-El-Bastardo/blob/main/docs/OPEN-QUESTIONS.md) — unresolved design questions
- [JourneyBlaster](JourneyBlaster) — JB100 / JB5K ship design record

## World-building

- [Spacescape](Spacescape) — deep-space environment: starfield, sun, planet; discovery, options, decision, implementation spec
- [Flight Animation](Flight-Animation) — flight animation patterns: hero-in-rolling-ship tracking, two-phase choreography, sweep-hold-track camera

## Non-goals

- No generative video
- No pixel manipulation to hallucinate scenes
- LLM is not the primary writer of story content
- LLM does not author final production files without validation
