> Mirrored from [`docs/README.md`](https://github.com/twgmichael/Orlando-El-Bastardo/blob/main/docs/README.md) @ `7e4c200` — the repo is canonical. Edit there, not here; hand edits are overwritten by the next sync.
> Metadata: `reference` / `active` / canonical for `documentation_index` / created `2026-07-13T19:47:43-04:00` / updated `2026-07-16T19:16:39-04:00`

# Orlando El Bastardo — Documentation

Orlando El Bastardo is a deterministic 3D animation studio pipeline with a
working conversational build loop: creative prompt, structured scene plan,
validated job, worker render, visible review artifact, and traceable production
output. Human-authored story remains the source. Local LLMs translate intent
into constrained pipeline data; they do not generate pixels, fabricate imagery,
or write final production files without validation.

## Documentation Map

This Home page lists current, active public documentation. Historical,
superseded, and cleanup-target documents may remain in the repository, but they
are not front-door reading unless they still serve the active production state.

## Core References

- [Architecture](Architecture) — stack, processing pipeline, and key principles
- [Schema](Schema) — production schema, conversational scene-plan layers, and intent boundary
- [Bar Scene](Bar-Scene) — first integration target: assets, marks, animations, cameras
- [Rigging](Rigging) — character skeleton, animation naming, and retargeting standard
- [Provenance](Provenance) — asset sources, licensing, and ownership register
- [Resources](Resources) — software, hardware, asset sources, and licensing policy
- [Security](Security) — privacy, ignored outputs, and public-repo safety posture
- [Decisions](Decisions) — locked project decisions

## Active Standards And Plans

- [Asset Location Orientation Standard](Asset-Location-Orientation-Standard) — OEB local axis standard for assets and locations
- [Documentation Taxonomy And Metadata](Documentation-Taxonomy-And-Metadata) — front matter taxonomy, lifecycle states, and wiki routing metadata
- [Wiki Sync Plan](Wiki-Sync-Plan) — generated wiki publishing flow and lifecycle pruning rules
- [Studio Chat Endpoint Plan](Studio-Chat-Endpoint-Plan) — environment-neutral conversational prompt-to-job endpoint plan
- [Scene Graph Primitive Builder Plan](Scene-Graph-Primitive-Builder-Plan) — structured scene-plan and primitive-builder contract
- [Asset Registry Plan](Asset-Registry-Plan) — lean registry for conversation grounding and pipeline lookup
- [Conversation To Build Loop](Conversation-To-Build-Loop) — prompt-to-render loop verified across local/staging configuration
- [Studio Harness Vision](Studio-Harness-Vision) — studio harness product and operations vision
- [planning/HARNESS-RENDER-QUALITY-LANGUAGE.md](https://github.com/twgmichael/Orlando-El-Bastardo/blob/main/docs/planning/HARNESS-RENDER-QUALITY-LANGUAGE.md) — canonical draft/preview/final render quality language
- [Worker Agent Plan](Worker-Agent-Plan-Development) — worker agent architecture, environment selection, and remaining install work
- [Agent Bus Plan](Agent-Bus-Plan) — planned production issue bus
- [Publishing Plan](Publishing-Plan) — public publishing and render upload flow

## Tracking

- [Roadmap](Roadmap) — active roadmap and current priorities
- [Journal Log](Journal-Log) — completed work and evidence ledger

## World-building

- [Spacescape](Spacescape) — deep-space environment: starfield, sun, planet; discovery, options, decision, implementation spec
- [Flight Animation](Flight-Animation) — flight animation patterns: hero-in-rolling-ship tracking, two-phase choreography, sweep-hold-track camera
- [JourneyBlaster](JourneyBlaster) — JB100 / JB5K ship design record

## Publishing Rules

Public wiki publishing is controlled by front matter in each markdown file:
`wiki: true`, `wiki_group`, `wiki_page`, and `wiki_order`. Lifecycle status is
part of routing: `active`, `archived`, and `superseded` pages can publish when
explicitly routed; `remove_next_cleanup` is a tombstone and is pruned from the
wiki on sync. `docs/local/**` remains local-only and is always excluded.

## Non-goals

- No generative video
- No pixel manipulation to hallucinate scenes
- LLM is not the primary writer of story content
- LLM does not author final production files without validation
