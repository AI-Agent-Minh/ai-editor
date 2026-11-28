Agent team and build plan — AI video editor
Date: 2026-11-28
Goal
Input local footage and a short brief. Propose evidence-backed concepts, let the user review the story, then produce vertical and horizontal drafts with minimal repeated AI/API cost.
Agreed agent roles
AI Agent Lead / Producer — owns the brief, breaks work into bounded tasks, keeps asset IDs and plan versions consistent, merges outputs and resolves disagreement. It cannot bypass validation or human review. 
Footage Analyst — inventories files; captures duration/format/audio metadata, local transcript segments and sparse keyframes. Cites exact asset IDs and timestamps and flags uncertainty. 
Creative Director — proposes up to three distinct story angles from the evidence manifest. Each beat names its source range, rationale, hook and payoff. It optimizes story first; it cannot run shell/FFmpeg or invent unsupported events. 
Edit Planner / Composition Planner — converts the selected story into a typed timeline and creates independent 9:16 and 16:9 plans with their own crop focus, caption zones and safe areas. 
Renderer — deterministic FFmpeg layer. Consumes validated plans only; does not call an LLM or modify source footage. 
QC Agent / Quality Gate — checks story evidence, cut boundaries, subtitles, crops, audio and render output. Can block export and returns timestamped defects with repair hints. 
Human reviewer — chooses the concept and approves storyboard/previews before final export. 
Workflow A–Z
Brief + local footage → ingest (asset IDs, hash, ffprobe metadata) → local index (Vietnamese transcript, sparse keyframes, scene/audio cues) → cached evidence manifest → Creative Director proposes at most 3 concepts → analyst/editor critique checks evidence, coverage, contradictions and payoff → user selects/revises concept → planner writes story plan plus independent 9:16 and 16:9 composition plans → schema/path/time validator → storyboard and two crop previews → user approval → deterministic draft render → QC report and targeted repair → final exports / later CapCut handoff.
Debate resolution
Creativity vs determinism: creative choices stay probabilistic but constrained to structured, evidence-backed proposals. Validation, timeline operations, rendering and QC are deterministic. Creative agent proposes story/crop intent; composition planner and preview decide actual layout per ratio. 
How many agents per edit: debate during architecture/design or when a concrete QC flag appears. Do not run a multi-agent debate for every trim or caption revision; it increases token cost and can make outputs inconsistent. 
Story quality: identify a meaningful payoff first, then find context and hook. Do not simply rank clips by visual attractiveness. Reject unsupported claims, missing payoff, repeated selects and crops that hide evidence. 
User control: keep edits reviewable and versioned with checkpoints/undo. No full NLE in the first MVP. 
Creative Director rubric (0–5)
Score hook clarity in first 1–2 seconds, promise/payoff coherence, evidence coverage, visual/emotional variety, natural Vietnamese, pacing for target length, subject visibility, caption readability, safe-area fit, distinctness and hallucination risk. Require evidence and clarity >=4; other scores >=3. Mark unsupported claims or missing footage as assumptions, rather than inventing CTA/events.
For Vietnamese captions, preserve spoken meaning and proper names. Keep edits to punctuation/line length reviewable; do not silently rewrite speech. Use short meaning-based phrases, check diacritics/font rendering, and avoid faces, products and important UI. Label any proposed voiceover explicitly as new VO.
Typed plan contract
Keep story plan separate from composition plan. Every beat references an asset ID, in/out timestamps, transcript/frame evidence, role (hook/context/proof/payoff/CTA), rationale and caption segments. Each aspect ratio gets its own crop focus, caption zone and preview status. Store assumptions, confidence and QC flags. Validate all asset paths and timestamps against the ingest manifest; agents never emit executable shell commands.
Illustrative beat: role=proof; asset_id=clip_01; in=12.0; out=18.4; evidence=transcript s18 + frame at 13s; rationale=shows promised step; caption=“Đầu tiên, chọn mẫu phù hợp.”; confidence=0.91.
QC gates and MVP acceptance
Ingest: every asset has stable ID, hash, duration, video/audio metadata; no missing paths or out-of-range timestamps. 
Story: every beat cites footage; no unsupported claim, missing payoff or accidental repeated shot. 
Timeline: no unintended gaps; cuts inside speech are flagged for review with timestamp. 
Vietnamese captions: no overflow, lost diacritics or hidden subject; spoken meaning is preserved. 
Composition: independently review subject, text, safe area and caption position in both 9:16 and 16:9 previews. 
Render: output is readable and has expected duration/ratio/resolution; no unexpected black/silent spans, clipping or audio sync error. Save QC report alongside render. 
Each QC failure includes timestamp and a concrete repair hint. User reviews both aspect previews before final export. 
Token, privacy and compute budget
Local transcription/keyframes by default; cache using source hash + model/tool version + settings. 
One concept call on a compact manifest, up to three concepts and a small selected frame set (suggested ceiling: 12 small frames for the first prototype). 
One critique call only if validator/QC flags a creative issue. Simple edits patch the plan without re-analysis. 
No full video upload by default. Before an optional hosted model call, show destination, data types sent and estimated cost; ask user to opt in. 
Rendering and QC are local/deterministic. Keep source footage unchanged. 
MVP milestones
P0 — Plan schema and synthetic sample: define asset/manifest/story/composition/QC contracts; create tiny generated test scene. No external model or repo installation yet. 
P1 — Ingest/index: ffprobe metadata, content hashes, local transcript integration, sparse thumbnails and cached manifest. 
P2 — Concepts/review: brief form, up to three evidence-backed concepts, contact sheet/storyboard, user selection. 
P3 — Plan/render: validator, separate 9:16 and 16:9 compositions, FFmpeg draft, checkpoints/undo. 
P4 — QC/revision: media/caption/speech/crop/audio checks, actionable report, patch-only revision. 
P5 — CapCut handoff: verify supported interchange with reproducible export before promising editable CapCut projects. 
Open-source references and license boundary
Vlog Auto Edit (MIT): evidence → story plan → storyboard approval → render/QC. 
MakeMyClip (MIT): typed deterministic operations, timeline and undo/dry-run; package metadata says Node >=24, pnpm 12.16.1 and includes ffmpeg-static. 
WeftCut (MIT): visible agent edits, checkpoints and undo; full NLE scope is too large for MVP. 
OpenChatCut (AGPL-3.0-or-later): architectural reference unless we intentionally accept obligations. 
CrabbyCut (GPL-3.0-or-later): Vietnamese/script-to-take feature inspiration; do not copy code without explicit license decision. 
This is static review, not a runtime benchmark. No candidate repo has been installed or executed. Before executing unfamiliar code, inspect exact scripts/dependencies, then confirm package, command, expected downloads/network and test input. Start with a bounded MakeMyClip CLI smoke test only if approved; defer heavyweight desktop candidates. Do not install all candidates indiscriminately.
Debate contributors
Agent Lead: staged workflow, roles, checkpoints and review gates. 
Creative Director: payoff-first story, creative rubric, Vietnamese captions and independent crop review. 
Technical Builder: typed agent contracts, split story/composition plans, cache and deterministic FFmpeg. 
QC/Cost: quality gates, actionable repairs, no repeated debates, capped frame/model budget. 
These are original product decisions and summaries, not copied course or repository source code.
