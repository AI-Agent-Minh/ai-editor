# Open-source AI video editor research

Research date: 2026-11-28
Goal: build a local-first product that takes raw footage, proposes editing ideas, creates a reviewable draft, and later supports a CapCut handoff.

This is a README-level architecture review, not a code audit or benchmark. The projects are references for patterns; do not copy implementation code until each license and dependency is reviewed.

## Projects reviewed

### 1. Vlog Auto Edit / AI Video Editing Skill
- Repository: https://github.com/znyupup/ai-video-editing-skill
- Best match for the desired input: a folder of raw footage and a natural-language style request.
- Workflow: analyze transcript, sampled frames, and loudness; plan narrative; show a browser storyboard for approval; render with FFmpeg.
- Useful ideas: explicit analysis → edit-plan → human-review → render stages; editable story structure; contact-sheet preview; strict/normal/loose trimming modes.
- Tradeoff: vision API calls may be costly. Start with representative frames and compact descriptions; ask for more vision analysis only for ambiguous moments.

### 2. MakeMyClip Editor
- Repository: https://github.com/MakeMyClip/editor
- Best reference for deterministic editing driven by an agent.
- README describes local FFmpeg tools exposed through CLI/MCP and a browser timeline. Edits use a non-destructive composition with undo/redo, operation log, cut checks, subtitles, reframing, and NLE export.
- Useful ideas: explicit timeline document; validated edit operations; dry-run and cut-check steps; deterministic rendering; checkpoints and undo.
- Tradeoff: it is an editing toolkit, not a creative agent that discovers a story from arbitrary footage. We need our own analysis and concept-ranking layer.

### 3. WeftCut
- Repository: https://github.com/WeftCut/WeftCut
- Best reference for letting an agent control a human-editable NLE.
- README describes an editor exposing tools through a localhost MCP server. Agent changes land in the user's project; sessions, checkpoints, undo history, and change review make edits auditable.
- Useful ideas: narrow typed tool surface; visible live changes; checkpoints before batches; preserve user review/control.
- Tradeoff: building a full NLE is large scope. Start with a simple timeline/JSON edit plan and draft rendering.

### 4. OpenChatCut
- Repository: https://github.com/0xsline/OpenChatCut
- Reference for a local-first, agent-native editor with editable projects, a full timeline, and media pool.
- README presents Codex/Claude Code/built-in agent access to a real project with preview, effects, transitions, and multitrack audio.
- Useful idea: preserve editability and make agent actions visible in a familiar editing workflow.
- Tradeoff: broad desktop editor scope and active development; review architecture and license before adopting anything.

### 5. CrabbyCut
- Repository: https://github.com/tamphamdesigner92-tb/CrabbyCut
- Reference for local transcription, script-to-take matching, timeline editing, auto-reframe, subtitles, audio cleanup, and FFmpeg export. README documents Vietnamese support and macOS source usage on Apple Silicon.
- Useful ideas: install optional AI components only when needed; select best takes by transcript matching; separate AI features from basic editing/export.
- Tradeoff: broad desktop-editor scope and GPL-3.0-or-later per README. Study concepts; do not port code without a deliberate license decision.

## Recommended architecture

Footage folder → ffprobe metadata → low-cost indexing (transcription + sparse frame/contact-sheet sampling) → compact evidence manifest (timestamps, transcript, scene labels, audio notes) → AI proposes 2–3 concepts and a structured timeline → user reviews/revises in browser → deterministic FFmpeg draft render → quality checks (missing media, gaps, speech cuts, aspect ratio) → final export or CapCut handoff.

## Token and compute budget

- Do not send the whole video to a language model on every revision.
- Analyze each source once; cache a compact manifest keyed by file hash and settings.
- Transcribe locally where practical; preserve word/segment timestamps.
- Sample frames sparsely or at scene changes; escalate vision analysis only for unclear spans.
- Send only the manifest and relevant thumbnails for each creative decision.
- Store edit plans as JSON and patch them during follow-up revisions.
- Keep rendering deterministic and independent of model calls.

## MVP sequence

1. Ingest a local folder; create a manifest and thumbnails/contact sheet.
2. Index media metadata, transcript, and sparse scene notes.
3. Propose 2–3 short-form concepts with hook, sequence, duration, and timestamped selects.
4. Let the user approve or revise the plan.
5. Render a draft with framing, captions, and audio mix.
6. Check cut boundaries, missing files, blank frames, and clipping.
7. Investigate CapCut project interchange after the core pipeline works.

## Recommendation

Start with the analysis-to-edit-plan workflow inspired by Vlog Auto Edit, combined with MakeMyClip's deterministic tools and undoable timeline. Keep media local by default. Do not begin by building a complete NLE or cloning another project. Validate on a small sample of the user's footage before adding API/cloud rendering.

## Follow-up checks

- Verify current project and dependency licenses before adapting code.
- Inspect implementation and release activity before relying on README claims.
- Compare local transcription quality/speed on Vietnamese footage.
- Benchmark sparse frame sampling against denser vision calls.
- Test mixed phone footage (variable frame rate, portrait/landscape, HDR, missing audio).
- Verify CapCut interchange support from official/reproducible sources before promising editable projects.
