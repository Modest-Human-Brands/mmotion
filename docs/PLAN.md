# MMotion: prompt-driven motion videos

## Goal

Make **any kind of short motion video** (explainer, product launch, social ad, tutorial, data story,
kinetic quote, testimonial, announcement…) from a brief or a source video, in a chosen **look**,
**art style**, **language** and **brand**, then keep changing it **by prompt or by reference**
instead of starting over. Every expensive step waits for the user's approval of the cheaper one
before it. The result exports as a flat video **and** as an editable project for other editors.
Everything runs in the browser against a local OpenAI-compatible server
(`http://127.0.0.1:8981`); nothing is uploaded.

## Where we are (cycles 1 – 2.5, built)

| Cycle                             | Delivered                                                                                                                                                                       | Proven on the reference video                                                     |
| --------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| 1 · MVP loop                      | Composition + typed edit ops, agents, cached TTS, studio with history, MP4 export                                                                                               | 4 voiced scenes in 39 s; scoped edits; 18 s export in 22 s                        |
| 2 · Story video                   | Chapters, beats synced to word timings, 12 visual elements, Soft Explainer template, illustration queue                                                                         | 20 scenes / 4 chapters / consistent cast / 150 s MP4 with narration               |
| 2.5 · Consistency & staged review | Cast sheets from references (`h3-image`), video intake, "make like a reference", voice cloning, Source → Story → Cast → Storyboard → Studio checkpoints, preemptive model queue | Video → outline + cast crops in 2.5 min; sheets keep outfits; storyboard in 3 min |

What 2.5 exposed, and this plan answers:

1. **One model for every job is wrong.** `h3-image` is great at identity but took ~3 min a picture,
   failed on a teddy bear and broke when loaded beside the writer. Each model has strengths; the
   app should pick per task.
2. **Resource limits are real.** 16 GB VRAM holds one big model at a time. A broken model stayed
   resident and starved the next. The app must schedule models turn by turn and route around
   unhealthy ones.
3. **The look is too narrow.** Four templates, one illustration style, one story shape
   (explainer), sample content specific to one video, English only.
4. **Text boxes are the wrong input.** A big script textarea hides structure; narration is not
   editable as narration; progress is a status line.
5. **Flat MP4 is a dead end** for teams that finish in Premiere, After Effects, Resolve or CapCut.

## Decisions (user, 2026-11-18)

- **Commercial use is asked for every video** (Source step, required) and the router decides per
  video: commercial projects never use non-commercial models.
- **Rive is postponed** (moved to cycle 7); the rest of cycle 5 stays.
- **Languages**: English by default, then Bengali and Hindi, then others.
- **Editors**: no preference; verify Premiere, Resolve and After Effects first (widest reach),
  then Final Cut and CapCut.
- **Start with cycle 3.**

Measured on this server (round trip: speech model → `whisper-large-v3` transcript):
`voxcpm2` Hindi ≈ exact, Bengali intelligible with small errors (not in its official list, so
flagged "beta"); `fish-audio-s2-pro` reported "model artifact is missing" at first, so routing
must treat models that disappear like models that fail. After the server fixes (2026-11-18),
fish runs on CUDA and handles Bengali better, so it narrates Bengali for non-commercial videos.

## Product model v3

Four independent choices dress one story structure:

| Axis          | What it controls                                                                            | Examples                                                                                                                                                                   |
| ------------- | ------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Kind**      | Story shape: arc, scene roles, pacing, length, default elements                             | Explainer, product launch, social ad (hook in 2 s), tutorial / how-to, data story, kinetic quote / lyric, testimonial, event / announcement, recap / slideshow, logo sting |
| **Look**      | Design system: chrome layout, palette mode, type, motion language, transitions, backgrounds | Soft, Minimal tech, Bold editorial, Gradient, Corporate clean, Playful, Cinematic, Retro                                                                                   |
| **Art style** | How generated pictures are drawn (and how sheets are re-rendered)                           | ~40 styles in families (below)                                                                                                                                             |
| **Brand**     | Tokens: logo, colours, fonts, name, voice                                                   | as today                                                                                                                                                                   |

The home screen shows **kinds** with generic sample content written for each kind (a product
launch about "Acme Bottle", a tutorial about "brewing pour-over"), rendered in the chosen look and
style, never content from one user's video.

### Art style library

Each style is data: `{ id, name, family, promptLine, avoid, background: 'white' | 'transparent' |
'full-bleed', bestModels[], suits[kinds], thumbnail }`. Families and examples:

- **Flat & vector**: flat vector, corporate Memphis, isometric, line art + spot colour, geometric
  minimal, sticker / die-cut, icon-style.
- **Illustration**: children's storybook, gouache, watercolour, coloured pencil, charcoal sketch,
  ink & wash, risograph print, paper cut-out / collage, chalkboard, whiteboard doodle, blueprint.
- **Comics & anime**: anime (cel-shaded), manga ink with screentone, chibi / kawaii, western comic
  with halftone, graphic novel, webtoon.
- **Fine art (public-domain masters)**: post-impressionist (Van Gogh), impressionist (Monet),
  ukiyo-e woodblock (Hokusai), art nouveau (Mucha), pop art, cubist, Bauhaus / Swiss poster.
- **Retro & digital**: pixel art (8- / 16-bit), low-poly, vaporwave, synthwave / neon, Y2K,
  70s retro, mid-century modern, glitch.
- **3D & craft**: claymation, 3D cartoon render, toy / vinyl figure, felt & fabric, papercraft,
  diorama.
- **Photographic**: cinematic photo, studio product photo, lifestyle photo, documentary.

Names of living artists and studios are not used; styles are described ("hand-painted anime film
backgrounds", not a studio name). Public-domain masters are fine. Thumbnails are generated once per
style with the fast model and cached; a style can be set per project, per chapter (e.g. a flashback)
or per scene. Changing style re-renders sheets from their references, so identity carries over.

## Model router (auto, research-backed)

The user no longer picks models. A **catalog** (static, in the repo, with sources) describes each
model's strengths, limits, languages, licence and cost; the server's `/v1/models` adds live facts
(`vram_mb_estimate`, `load_ms_estimate`, `resident`, `max_image_references`, status). A **router**
picks a model per task from the job's needs; Settings shows "Auto" with the reason ("qwen-image
turbo: draft thumbnail, fast"), and any task can be pinned to a model.

### Catalog (from model cards and reviews; to be confirmed by measuring on this server)

| Model                             | Strengths                                                                                                                                                                                                                                                                 | Limits                                                                                                                                   | Route to it for                                                                                                        |
| --------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| `h3-image`                        | Instruction editing with multiple references; identity preservation; photoreal detail, complex multi-subject scenes ([Segmind](https://www.segmind.com/models/minimax-h3-image-edit), [WaveSpeed](https://wavespeed.ai/docs/docs-api/wavespeed-ai/minimax-h3-image-edit)) | ~15 GB; ~90–100 s per edit with 1–2 references (after the server fix); **copies the references' drawing style whatever the prompt says** | Scenes from sheets already in the right style; sheets that keep the reference's look; photoreal styles                 |
| `qwen-image-2.1-turbo`            | Fast distilled generation; strong text rendering and layout ([Alibaba Cloud](https://alibabacloud.com/blog/qwen-image-2-1-compact-efficient-and-unified-image-creation_603586))                                                                                           | No references in this build; possibly non-commercial licence                                                                             | Drafts, style thumbnails, storyboard previews, text-in-image, objects without references                               |
| `qwen-image-2.1-uncensored`       | Native RGBA transparency; edits with ≤2 references; fewer false refusals; **redraws a reference in another art style and keeps identity** (~50 s at 768 px, ~95 s at 1024 px)                                                                                             | One reference works better than two for a style change (two in the old style pull it back)                                               | Sheets drawn from references in the video's art style; scenes in another style than their sheets; transparent cut-outs |
| `qwen-image-edit-2511`            | Better character consistency, multi-person merges, edits that keep the rest ([model card](https://huggingface.co/Qwen/Qwen-Image-Edit-2511), [The Decoder](https://the-decoder.com/qwen-updates-image-editing-model-with-better-character-consistency/))                  | **Not usable on this server**: needs Qwen2.5-VL-7B companion weights (tensor mismatch)                                                   | Small edits ("add glasses", "smile") once fixed; second choice after h3                                                |
| `moss-image-sft`                  | Small (~5 GB), anime and stylised illustration, layout-aware ([ComfyUI wiki](https://comfyui-wiki.com/en/models/moss-image/moss-image-sft))                                                                                                                               | Text-to-image only; works since the server fix (~55 s including load, clean anime)                                                       | Anime / illustration styles without references; drawing while a large LLM stays loaded                                 |
| `gemma-4-12b-it`                  | Structured JSON, fast without thinking; images and video frames; 35+ languages ([model card](https://huggingface.co/google/gemma-4-12B-it))                                                                                                                               | ~14 GB                                                                                                                                   | Story, direction, edits; video analysis; boxes for crops                                                               |
| `minicpm-o-4.5`                   | Video understanding up to 10 fps, strong OCR, omni ([model card](https://huggingface.co/openbmb/MiniCPM-o-4_5))                                                                                                                                                           | Unmeasured here                                                                                                                          | Screen recordings and text-heavy video (tutorials, UI)                                                                 |
| `huihui-qwen3.8-27b` (reasoning)  | Better long-range planning                                                                                                                                                                                                                                                | Slow                                                                                                                                     | Optional "think harder" story pass for long scripts                                                                    |
| `qwen3.5-0.8b`, `cactus-needle-3` | Tiny, instant                                                                                                                                                                                                                                                             | Weak                                                                                                                                     | Classify intent, choose kind/style from a brief, routing hints                                                         |
| `grounding-dino` + `sam2.1`       | Exact boxes and masks; tracks through video                                                                                                                                                                                                                               | Two extra models                                                                                                                         | Clean cut-outs from video; per-part masks for puppets                                                                  |
| `birefnet-matting`                | High-quality alpha matte                                                                                                                                                                                                                                                  | —                                                                                                                                        | Transparent sheets and props                                                                                           |
| `depth-anything-v2`               | Depth maps                                                                                                                                                                                                                                                                | —                                                                                                                                        | 2.5D parallax on still pictures                                                                                        |
| `dinov2-giant`                    | Image embeddings                                                                                                                                                                                                                                                          | —                                                                                                                                        | Drift check: sheet vs scene crop similarity                                                                            |
| `aesthetic-score-mlp`             | Image quality score                                                                                                                                                                                                                                                       | —                                                                                                                                        | Best-of-N selection                                                                                                    |
| `voxcpm2`                         | 30 languages + 9 Chinese dialects, 48 kHz, voice design by description, Apache-2.0 ([VoxCPM](https://huggingface.co/openbmb/VoxCPM2))                                                                                                                                     | This build: default voice only, no cloning                                                                                               | Default narrator in its languages; commercial projects                                                                 |
| `fish-audio-s2-pro`               | ~80 languages, cloning from 10–30 s, inline emotion tags `[whisper]`, multi-speaker ([novita](https://blogs.novita.ai/fish-audio-s2-pro-quick-start/), [HackerNoon](https://hackernoon.com/lite/fish-audios-s2-pro-brings-emotion-tags-to-text-to-speech))                | Slow here (~60 s per line); **non-commercial licence**                                                                                   | Cloned voices, expressive reads, dialogue                                                                              |
| `omnivoice`                       | 600+ languages, zero-shot ([paper](https://arxiv.org/abs/2604.00688))                                                                                                                                                                                                     | Not verified on this server                                                                                                              | Languages the others lack, once the server enables it                                                                  |
| `parakeet-tdt-0.6b-v3`            | Native word timestamps, fast, 25 European languages ([NVIDIA](https://build.nvidia.com/nvidia/parakeet-tdt-0_6b/modelcard))                                                                                                                                               | 25 languages                                                                                                                             | Word timing for those languages                                                                                        |
| `whisper-large-v3`                | 99 languages                                                                                                                                                                                                                                                              | Word timing less exact                                                                                                                   | Transcribing source video; timing for other languages                                                                  |
| `acestep-v1.5-turbo`              | Instrumental or lyric music, 10 s – 10 min ([fal](https://fal.ai/models/fal-ai/ace-step-1.5/llms.txt))                                                                                                                                                                    | —                                                                                                                                        | Music bed                                                                                                              |
| `wan2.2-ti2v-5b`                  | Image-to-video 720p, light, Apache-2.0 ([comparison](https://www.gradually.ai/en/ai-video-model-comparison/wan-2.2-ti2v-5b-vs-ltx-2.5/))                                                                                                                                  | Minutes per 5 s clip                                                                                                                     | Optional "bring this picture to life" shots                                                                            |
| `ltx-2.3`                         | Native synced audio, higher resolution                                                                                                                                                                                                                                    | Heavy; community licence                                                                                                                 | B-roll with sound when VRAM allows                                                                                     |

### Routing rules (first version)

- **Picture with cast members that have sheets** → `h3-image`; fallback `qwen-image-2.1-uncensored`
  (2 refs), then text-only on the style's best model.
- **Sheet from references in the video's art style, or a scene in another style than its sheets**
  (job `restyle`) → `qwen-image-2.1-uncensored` with one reference; `h3-image` only as a last
  resort, because it keeps the reference's own drawing style.
- **Picture without references** → style's best model (`moss-image-sft` for anime/illustration,
  `qwen-image-2.1-turbo` for flat/vector/text, `h3-image` for photoreal).
- **Draft / thumbnail / style preview** → `qwen-image-2.1-turbo` always.
- **Transparent asset** → `qwen-image-2.1-uncensored` RGBA, else any model + `birefnet`.
- **Narration** → by language and need: clone → `fish-audio-s2-pro` (warn on commercial use);
  else `voxcpm2` if it covers the language, else `fish`, else `omnivoice`.
- **Word timing** → `parakeet` for its 25 languages, else `whisper`.
- **Video intake** → `gemma` by default; `minicpm-o` when the video is text/UI heavy.
- **Commercial-use switch** in the project excludes non-commercial models.
- **Health**: a model that fails twice with a server error is marked unhealthy for the session and
  skipped; its jobs re-route.

## Scheduler: turn by turn under a VRAM budget

- Budget = GPU memory (from settings, default 16 GB) minus headroom. A job declares its model; the
  scheduler knows each model's `vram_mb_estimate` and residency.
- **Affinity batching**: queued jobs are grouped by model, and the current model's jobs run before
  switching (all narration lines, then all word timings, then all pictures for one model). Fewer
  loads beat strict order.
- **Priorities**: foreground (the user is waiting) > visible stage > background; a foreground job
  preempts a background one between requests (done in 2.5), never mid-load.
- **Unload**: when the next model does not fit beside the resident one, ask the server to unload it
  if it exposes a way; otherwise wait for its own eviction and treat "failed during weight
  preparation" as a cue to back off, mark unhealthy and re-route. (Server-side request: an unload
  endpoint and actual VRAM figures in `/v1/models`.)
- ETA per job from measured durations (load + run) feeds the progress view.

## Languages

- A project **language** (and optional second language for subtitles). Offered languages are those
  the routed narration + timing models cover; the brief can be in any language.
- From a source video, "keep wording" stays in the source language; choosing another language
  translates the outline (writer) before the Story step.
- Captions and on-screen text follow the language; fonts with the right script are chosen per
  language (e.g. Noto families for Bengali, Devanagari, CJK).

## Story builder (replaces the script textarea)

- **Brief** card: kind, goal, audience, tone, length (15 s / 30 s / 60 s / 2 min), language,
  call to action. Each field is a chip or short input, not prose.
- **Content**: three ways in, all landing as blocks:
  - _Blocks_: add scene blocks (headline, narration, visual idea, optional step number);
    drag to reorder; split / merge; per-block "improve" by prompt.
  - _Paste_: paste anything; it is split into blocks (no model needed for numbered lists and
    paragraphs; the writer for prose).
  - _From a video_: as in 2.5, landing as blocks with the cast and voice sample.
- **Narration editor** (Story and Studio): each scene's spoken text is its own field with
  word count and estimated seconds; pronunciation hints (`[Soul Solutions: soul so-loo-shuns]`),
  pauses, emotion tags where the voice model supports them; captions can differ from spoken text.
  After recording, a line shows its waveform and word timings; editing it re-records only that line.

## Rive in the pipeline

What Rive adds: rigged, state-machine animation (characters that talk, blink, gesture and react;
UI and icon animation; transitions; kinetic type) that is impractical to code per element and cheap
to render.

Facts that shape the design:

- `.riv` files are authored in the Rive editor; runtimes load files and create artboard instances
  but do not author new files ([Apple runtime](https://rive.app/docs/runtimes/apple/artboards.md),
  [scripting](https://rive.app/docs/scripting/getting-started.md)). So we **ship a library of rigs**
  and drive them with data, rather than generating `.riv`.
- **Data binding** sets text, colours, numbers and images on a view model at runtime
  ([web data binding](https://rive.app/docs/runtimes/web/data-binding)); state-machine inputs
  trigger states.
- The **low-level web API** lets us run our own loop (advance state machine → advance artboard →
  render) ([low-level API](https://rive.app/docs/runtimes/web/low-level-api-usage.md)); animations are
  deterministic at a fixed step ([rendering loop](https://rive.app/docs/runtimes/cpp/rendering-loop)),
  so preview scrubbing and export can seek by advancing from the scene start in fixed steps.

Plan:

1. **`rive` element kind**: `{ rig, inputs, bindings }`, rendered on a canvas inside the stage,
   seeked by time; beats can fire state-machine triggers ("on 'turned up' → trigger raise").
2. **Rig library v1** (authored once, licensed for use): talking-head narrator with mouth shapes,
   blink, gestures and emotion states; lower third; animated checklist; counter / stat; icon
   pop-ins; three transitions; kinetic-type layouts; logo sting with bound logo image.
3. **Lip-flap** from narration word timings (mouth open/closed per word, visemes later).
4. **Brand binding**: rig view models take brand colours, fonts and text automatically.
5. **Later**: generated-character puppets: split a sheet into parts (sam2 masks) and bind them to
   a generic bone rig, for characters that move instead of still pictures.

## Export

| Output                               | Format                                                                                                                                                                                                                                                                                         | Opens in                                                                                                                                                                                                                                           |
| ------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Flat video                           | MP4 (H.264 + AAC), WebM (VP9 + Opus)                                                                                                                                                                                                                                                           | Everything                                                                                                                                                                                                                                         |
| Layered media                        | Per-scene, per-layer renders: background, visual, text/chrome, captions as **PNG sequences with alpha** (browsers cannot encode ProRes; [Mediabunny codecs](https://mediabunny.dev/guide/supported-formats-and-codecs)); narration per line + mix as WAV; music stem; logo and pictures as PNG | Any editor                                                                                                                                                                                                                                         |
| Timeline (open)                      | **OpenTimelineIO** `.otio`                                                                                                                                                                                                                                                                     | Premiere Pro 25.6+, DaVinci Resolve ([Adobe](https://community.adobe.com/t5/premiere-pro-beta-discussions/now-in-beta-otio-import-and-export/m-p/14985932), [OTIO](https://opentimelineio.readthedocs.io/en/latest/tutorials/feature-matrix.html)) |
| Timeline (documented vendor formats) | **FCPXML** (Final Cut Pro, Resolve), **FCP7 XML / xmeml** (Premiere, older tools), **CMX3600 EDL** (universal fallback)                                                                                                                                                                        | Final Cut, Premiere, Resolve, many others                                                                                                                                                                                                          |
| After Effects                        | Generated **ExtendScript (.jsx)** that builds a comp per scene with layers, keyframes and **live text layers** (AE removed XML import; [Larry Jordan](https://larryjordan.com/articles/move-projects-between-final-cut-pro-x-and-adobe-premiere-pro-cc))                                       | After Effects                                                                                                                                                                                                                                      |
| CapCut                               | No documented import format; EDL import is reported as experimental ([Cutsio](https://cutsio.com/blog/how-to-export-loom-to-capcut-with-jump-cut)). Ship EDL + media + SRT, verify by hand                                                                                                     | CapCut desktop (best effort)                                                                                                                                                                                                                       |
| Captions                             | SRT and WebVTT (line and word level)                                                                                                                                                                                                                                                           | Everything                                                                                                                                                                                                                                         |
| Animation data                       | Lottie JSON for code-drawn elements (later)                                                                                                                                                                                                                                                    | Web, AE via plugins                                                                                                                                                                                                                                |

The export bundle is a zip: `media/`, `audio/`, `captions/`, `timeline.otio`, `timeline.fcpxml`,
`timeline.xml`, `timeline.edl`, `after-effects.jsx`, `README.txt`. Each target gets a manual
verification checklist (import, relink, timing, text editability).

## Engaging progress ("making of")

Generation is a show, not a status line:

- **Stage board**: the six stages as a track; the active one shows live work, done ones show
  thumbnails.
- **Story writing**: scene cards drop in as each batch returns, headline first, then narration.
- **Pictures**: placeholders sketch themselves (prompt typed in, outline shimmer); a fast draft
  (turbo) shows first, the final fades in over it.
- **Narration**: each line's waveform draws as it records; words light up as timings arrive.
- **Machine room**: which model is loaded, VRAM bar, the queue grouped by model, ETA.
- The user can keep editing earlier stages while later ones render.

## Architecture v3

```
Brief / blocks / source video ─▶ Story (writer)        ─┐ checkpoints:
            Kind · Look · Style · Language · Brand        │ each approved before
Cast (refs → sheets, style-aware) · Voice                 │ the next starts
Storyboard (direction) ─▶ Composition v3                 ─┘
        │
        ▼
Job graph (pictures, narration, timings, music, cut-outs, Rive bindings)
        │  router: task → model (catalog + live server facts + health + licence + language)
        ▼  scheduler: VRAM budget, model affinity, priorities, preemption, unload, ETA
Local model server
        │
        ▼
Renderer f(time): look × elements (code, generated, Rive) × brand × style
        ▼
Studio (prompt / reference edits, narration editor) ─▶ Export: MP4 · layered bundle · OTIO · FCPXML · xmeml · EDL · AE jsx · SRT
```

Composition v3 adds: `kind`, `lookId` (was `templateId`), `style` (project, chapter and scene
overrides), `language`, `captions` per scene (when different from narration), `rive` elements, and
per-job model provenance. Old projects migrate (`templateId` → `lookId`, default kind
`explainer`, style from the template's illustration line).

## Cycles

Each cycle ends with an end-to-end run on the reference video **and** one generic brief of a
different kind.

### Cycle 3 · Router, scheduler, languages (foundation) · built

1. Model catalog (repo JSON with sources) + live merge from `/v1/models`; router with rules above;
   Settings → "Auto" with reasons and per-task pins; commercial-use switch.
2. Scheduler: VRAM budget, model-affinity batching, health marking, unload hook, ETA.
3. Project language: routing by language, translation of outlines, script-aware fonts.
4. Narration editor: per-line text, hints, emotion tags, re-record one line, waveform + words.
   **Done when** the reference run completes end to end on the 16 GB server without manual reloads,
   and a Bengali or Hindi brief produces narrated, captioned output with correct fonts.

**Status**: built and run end to end on a Bengali brief (a five-step tea tutorial; no model
chosen by hand):

- Built: model catalog + router (task, language, licence, health, pins; "Auto" panel with reasons
  and warnings); queue with model affinity and timing stats; failures classified as _unwell_
  (engine restarting: retry the same model after 15 / 30 / 60 s), _gone_ (skip at once) or _other_
  (two in a row skip the model); skipped models kept for the browser session and shown in the
  panel; writing, pictures, sheets and narration all fall back the same way; the model list loads
  at start-up; commercial-use question per video; project language (English, Bengali, Hindi)
  through writing, video translation, fuzzy word matching (vowel signs kept) and Noto script
  fonts; narration editor (edit a line, new take, play, waveform, heard words, delivery tags);
  direction batches sized for the script and split when an answer overflows.
- Run: story in Bengali in 51 s; a prompt edit fixed step numbers; Mita's sheet routed to
  `qwen-image-2.1-turbo` (21 s); direction in batches of 3; pictures: `h3-image` and
  `qwen-image-2.1-uncensored` returned no results for reference edits and `qwen-image-edit-2511`
  would not load, so after retries and skips all 5 pictures came from turbo (~13 s each), Mita
  still consistent from her description and seed; Bengali narration (voxcpm2, beta) + Whisper
  timings for 6 lines in ~30 s, all lines recorded before timing; a new take re-recorded exactly
  one line. 31 s video with Bengali headlines, captions and narration.
- Found: reference editing is unreliable on this server today (all three edit models failed);
  voxcpm2's Bengali is understandable but slurs some words (the heard-words view shows where);
  aborting a request in the browser does not stop it on the server, which then blocks the GPU.
- Not done: the English reference run (needs working reference editing to be meaningful); a full
  Hindi run (the Hindi round trip through voxcpm2 + Whisper was near exact); VRAM-budget
  scheduling beyond one-at-a-time (the server exposes estimates but no live usage or unload).

### Cycle 4 · Kinds, looks, art styles, story builder · built

1. Split template → kind + look; 8 kinds with arcs, generic sample content and length presets;
   6–8 looks.
2. Art style library (~40) with generated, cached thumbnails; per project / chapter / scene;
   sheets re-render on style change.
3. Story builder: brief chips + blocks (add, reorder, split, merge, paste-to-blocks), video intake
   into blocks.
4. Generalized home: kind × look gallery with neutral samples.
   **Done when** a 15 s social ad, a 60 s tutorial and the reference explainer each come out right in
   three different styles (e.g. pixel art, watercolour, anime) without code changes.

**Status**: built; all three runs came out right with no model chosen by hand (the reference
explainer after the server fixes and a routing fix for style changes, below).

- Built: 8 kinds (`core/kinds.ts`: arc, pacing, lengths, format, default look and style,
  preferred elements, a neutral sample story); 8 looks (4 kept, plus Corporate clean, Playful,
  Cinematic, Retro; the composition keeps `templateId` for the look); 51 art styles in 7
  families (`core/styles.ts`: prompt, avoid, background, best models, swatch), named in the
  opening words of every picture prompt; style per video / chapter / scene (`setStyle` op, a
  style panel in Cast, Storyboard and Studio; only affected pictures redraw); sheets remember the
  style they were drawn in and are redrawn on request from their references or the old sheet;
  router prefers a style's best picture models; style thumbnails drawn on request, once, cached
  on the device; Start step with kind and look galleries rendered from the samples, length and
  style picker; Source step with a brief card (goal, audience, tone, call to action, length) and
  scene blocks (add, reorder, split, merge, step numbering, paste parser without a model, video
  intake into blocks); the writer gets the kind, pacing, target length and brief; video intake
  also suggests a kind; full-bleed styles shown framed, cut-out styles on a light card in dark
  looks.
- Runs (English, auto models):
  - **15 s social ad, 8-bit pixel art, Bold editorial**: story in 26 s (5 scenes, Riya); sheet
    via h3; 3 pictures from the sheet (h3, ~4 min each, first one includes the model load); 5
    lines recorded in ~30 s; 20.4 s total (16.3 s of narration kept from the user's wording).
    One scene switched to watercolour redrew only that picture; Riya stayed recognisable.
  - **60 s tutorial, watercolour, Gradient**: 10 scenes following the tutorial arc (result,
    what you need, STEP 01–04, a tip from Jamie, close); 6 pictures (2 text-only on turbo, 4 of
    Jamie from his sheet on h3); 10 lines in 47 s; 53.8 s total.
  - **Reference explainer, anime, Soft**: video read in ~2 min (17 blocks, Mother, Child, Teddy,
    Toy Car and the logo kept exact; it suggested Explainer in the Soft look); story in ~1 min,
    17 scenes in the anime style (the original wording was kept, so the 60 s target gave way to
    ~130 s; the Brief card now says so). Stopped at the sheets: `h3-image` with two video crops
    ran ~10 min and the image engine dropped the connection ("error sending request"); the
    text-only fallback for an anime style went to `moss-image-sft`, which cannot load
    (tokenizer IDs beyond the text encoder's vocabulary); a second attempt waited ~25 min behind
    requests the browser had already abandoned, and then the whole model server restarted.
    **Re-run after the server fixes** (moss loads, cancelled requests stop, h3 ~90 s with two
    references): video read in 82 s (18 blocks; Child, Mother, Teddy, logo kept exact); story in
    55 s (18 scenes, 4 chapters); sheets ~3 min each; storyboard directed once; 11 pictures in
    16 min, none failed; 17 lines recorded; 130.9 s total, ~32 min end to end. Identity held in
    every picture, but the sheets were in the source video's flat cartoon style, not anime:
    `h3-image` copies the references' drawing style whatever the prompt says (tested with a
    stronger prompt too), while `qwen-image-2.1-uncensored` redraws them in the asked style.
    Fixed with a `restyle` job (below); redrawn sheets ~97 s each on uncensored, then the 11
    pictures from them on h3 came out anime and consistent. One picture showed the mother twice
    ("two panels showing…"); the direction prompt now asks for one moment per picture.
- Fixed on the way: the storyboard directed twice on first open (onMounted + onActivated under
  KeepAlive, and `run` only looked busy after its first await), doubling model time; a restored
  project re-recorded its narration on page load (a cache miss after the router changed the
  Bengali voice blocked every other call), now only when Studio or Export opens; scenes now fit
  the recorded narration (shrink as well as grow; a shorter tail for fast kinds); picture
  timeouts scale with the model's measured time and count only running time, and a timeout no
  longer marks a model down (the server keeps working on abandoned requests, so short timeouts
  cascaded into false failures); stale picture states from a previous story are cleared; the
  paste parser puts a run of short bullets on one checklist block; failures that name broken
  model files (tokenizer, tensor shapes) skip the model at once, and "error sending request"
  (the engine restarting) waits and retries; a `restyle` routing job for sheets drawn from
  references in the video's style and for scenes in another style than their sheets (one
  reference, a prompt that keeps who they are and changes the drawing style); scene pictures
  wait while sheets are redrawn (otherwise each new sheet started scene redraws on h3 that the
  next sheet on uncensored interrupted, reloading a large model every time); one moment per
  picture in direction.
- Measured: style thumbnails 512 px on turbo ~5 s; before the server fix h3 reference edits
  took ~3.5–4 min with one reference and ~10 min with two, after it ~90–100 s with either;
  `qwen-image-2.1-uncensored` reference edits ~50 s at 768 px, ~95 s at 1024 px (identity kept,
  style changed on request); `moss-image-sft` loads since the fix (~55 s for a first anime
  picture including the load); a request abandoned in the browser now stops on the server (turbo
  answered 9 s after one); `qwen-image-edit-2511` still not usable; fish now routes Bengali
  narration for non-commercial videos (voxcpm2 stays for commercial ones).
- Not done: per-block "improve by prompt" (the Story step's prompt box covers it); speed-aware
  routing waits for the making-of ETA work in cycle 5 (uncensored is now as fast as h3 for
  edits, so speed matters less than before).

### Cycle 5 · The making-of view

Making-of progress view: stage board, live scene cards, picture drafts → finals, waveforms,
machine room (loaded model, VRAM, queue by model, ETA).
**Done when** the full generation can be watched stage by stage and stays responsive to edits.

### Cycle 6 · Editor exports

1. Layered render (per-scene, per-layer PNG sequences with alpha; audio stems; captions).
2. OTIO, FCPXML, xmeml, EDL writers from the composition; AE jsx generator with live text.
3. Bundle + README; verification in Premiere, After Effects, Resolve, Final Cut (if available)
   and CapCut.
   **Done when** the reference video opens in Premiere (OTIO or xmeml) and Resolve with every clip in
   place, and in After Effects as comps with editable text.

### Cycle 7 · Rive (postponed)

`rive` element with deterministic seek; beats → triggers; brand → view models; rig library v1
(narrator, lower third, checklist, stat, icons, transitions, kinetic type, logo); lip-flap from
word timings. Needs authored `.riv` rigs.

### Cycle 8 · Quality loop

Vision critique of key frames (overflow, contrast, drift) → proposed ops; drift check (dinov2);
best-of-N with the aesthetic scorer; transparent cut-outs and depth parallax; music bed ducked
under narration; optional image-to-video shots.

### Cycle 9 · Scale

Look from reference (extract a design system from a video or screenshots); multi-format re-layout
(9:16 ↔ 16:9 ↔ 1:1); project library; persisted version history; faster export (pre-decoded
images, worker encoding).

## Risks

- **Licences**: `fish-audio-s2-pro` is non-commercial; `qwen-image-2.1` may be research-only;
  LTX has a revenue cap. The commercial-use switch routes around them; verify each licence.
- **Server limits**: no unload endpoint today, no live VRAM figures; models break when loaded
  side by side. Mitigation: affinity batching, health marking, a server-side unload request.
- **Model claims vs. this server**: catalog entries come from model cards and third-party reviews;
  every routing rule is confirmed by a timed run here before it is trusted.
- **Rive authoring**: rigs need the Rive editor (or licensed community files); the app cannot
  generate `.riv`. Puppets from generated characters are research.
- **Editor interchange** varies by app and version (Premiere's OTIO is new; AE has no timeline
  import; CapCut has no documented format). Each target is verified by importing a real bundle.
- **Style naming**: no living artists or studios by name; public-domain masters only.
- **Generation time** grows with styles, languages and best-of-N; drafts first, finals in the
  background, and only what an edit touches is redone.