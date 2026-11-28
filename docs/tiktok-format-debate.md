# Debate: TikTok video editor for vertical and horizontal outputs

Date: 2026-11-28

## Question
How should an AI editor turn raw footage into TikTok-ready vertical and horizontal versions while keeping quality and model cost manageable?

## Agent viewpoints

### A — Vertical-first
Prioritize 9:16 for the first polished output. Reframe each shot around the speaker, product, or action; do not rely on a center crop from landscape footage. Keep crop controls reviewable so the user can correct shots where the subject moves or sits near an edge.

### B — Dual-format project
Represent 9:16 and 16:9 as separate compositions from the start. Share transcript, selects, story beats, and audio cues, but allow each format its own crop/keyframes, captions, title layout, safe-area spacing, and occasional shot substitutions. One crop cannot guarantee two good edits.

### C — Low-cost MVP
Analyze and cache source footage once. Use local transcription and sparse frame sampling, ask AI for a small number of concepts and timestamped selects, let the user review the storyboard, then render deterministically. Follow-up changes patch the edit plan instead of reanalyzing every clip.

## Synthesis and decision

**Design the project model for both formats; make 9:16 the quality bar for the first TikTok draft.** Offer a 16:9 alternate from the same story with its own crop and layout preview for approval. A ratio change alone is not a second edit: framing and graphics need to be checked per format.

TikTok's public advertising guidance recommends vertical 9:16 and lists horizontal 16:9 for some ad placements. These are advertising specifications, not a universal guarantee for every organic-post workflow. Validate the actual account upload flow before encoding exact dimensions, duration, or safe zones as product-wide constraints.

## Suggested edit-plan model

- Shared story: hook, transcript ranges, selects, order, target duration, audio cues.
- Separate composition for each aspect ratio: 9:16 and 16:9; consider 1:1 later.
- Per-shot framing: crop window, subject anchor, and optional keyframes.
- Per-format overlays: caption position, title layout, safe-area margins, background treatment.
- Review preview of each composition before render; allow format-specific shot swaps and crop edits.

## MVP steps

1. Ingest footage; cache metadata, transcript, and sparse scene/frame notes.
2. Propose 2–3 concepts with a hook, timestamped selects, sequence, and duration.
3. Build one shared story plan and propose 9:16 framing.
4. Let the user review the vertical storyboard and crop choices.
5. Render the vertical draft; check speech boundaries, missing media, black frames, audio, and dimensions.
6. Generate the 16:9 alternate only with separate framing/layout review. Never silently stretch or center-crop if it loses the subject.

## Token and compute budget

- Analyze each source once and cache by file hash and analysis settings.
- Prefer local transcription and sparse scene-change/contact-sheet sampling.
- Send AI a compact transcript/scene manifest and only selected thumbnails.
- Request extra visual analysis only for ambiguous or high-value moments.
- Keep render/crop operations deterministic; patch the structured edit plan during revisions.

## Sources

- TikTok ad preview/specifications: https://ads.tiktok.com/standalone-preview/home
- TikTok Ads Manager crop workflow (9:16, 1:1, 16:9): https://ads.tiktok.com/resources/help/article/how-to-edit-your-assets-in-the-tiktok-video-editor?lang=en-GB
- TikTok Series help lists vertical as recommended and horizontal as supported for Series videos: https://support.tiktok.com/en/business-and-creator/tiktok-series/create-and-manage-series

## Confidence and caveats

This recommendation synthesizes three agent viewpoints and public TikTok help pages. The agents did not run the referenced editing code or inspect account-specific organic upload limits. Review licenses before reusing code.
