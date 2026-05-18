# AI Comic Book_YC

> Turn any educational curriculum — a topic, a markdown outline, or a textbook PDF — into a **6-scene comic book PDF** in one command, with an **autonomous visual-QA subagent** that re-renders any panel that fails consistency review.

Built by [Andy](mailto:xw2871@nyu.edu) for the YC Startup School application. Powered by **Claude** for lesson planning, storyboarding, and vision-based QA review, and **Google Nano Banana 2** for photo-quality manga panel art.

```bash
c2c topic "Riemann Sums" --grade "AP Calculus AB"
# -> outputs/runs/20260517-143012_riemann_sums/riemann_sums_comic.pdf
```

The `samples/` folder ships with reference comic pages, pre-written lesson plans for every AP Calc AB unit, and three fully-rendered showcase runs so you can verify the pipeline before spending API credits — see [`samples/README.md`](samples/README.md).

---

## Why this exists

I spent the last semester student-teaching AP Calculus and watched my students light up when math was wrapped in a story (Doraemon teaching Nobita about derivatives, etc.). I prototyped this manually for months inside an `OpenClaw` workspace of prompt-skill markdown files. This repo turns that whole workflow into a **single launchable agent** any teacher can run from their laptop.

The thesis: every curriculum standard in the world has a story attached to it; you just need an agent that can find it, draw it, and ship a printable lesson in under a minute.

---

## What it produces

For every run the agent writes a timestamped folder under `outputs/runs/...` containing:

| File | What it is |
| --- | --- |
| `lesson.json` | Structured lesson plan — essential questions, objectives, sections, common misconceptions |
| `storyboard.json` | 6-scene comic script with pedagogical beats |
| `dialogue.txt` | Clean speaker-tagged dialogue (drop straight into ElevenLabs / Noiz for voiceover) |
| `panels/scene_NN.svg` | One vector panel per scene (re-written if QA triggered a re-render) |
| `qa_reports.json` | Per-panel QA verdicts: `pass / warn / fail`, 0-100 consistency score, six diagnostic axes, suggestions, retry count |
| `<title>_comic.pdf` | **The final shareable comic book** (includes a QA appendix table) |
| `book.json` | Machine-readable manifest of the whole run |

---

## Install

```bash
git clone <your-repo-url> "AI Comic Book_YC"
cd "AI Comic Book_YC"
python -m venv .venv && source .venv/bin/activate
pip install -e .
cp .env.example .env       # add your ANTHROPIC_API_KEY (and GEMINI_API_KEY for Nano Banana 2)
```

Requires Python 3.10+. The only mandatory API key is `ANTHROPIC_API_KEY`.

---

## Three ways to feed it a curriculum

### 1. Topic only (fastest demo)

```bash
c2c topic "L'Hopital's Rule" --grade "AP Calculus AB"
```

The agent uses canonical curricular knowledge for the grade level you supply.

### 2. Markdown / text outline

```bash
c2c markdown ./my_lesson_outline.md \
    --topic "Photosynthesis" \
    --grade "7th-grade Life Science"
```

Useful when a colleague hands you a Google Doc or you're working from a district pacing guide.

### 3. Textbook PDF (with page range)

```bash
c2c pdf ./Thomas_Calculus_14e.pdf \
    --topic "Riemann Sums" \
    --grade "AP Calculus AB" \
    --pages 380-400
```

The agent uses `pdfplumber` to pull text from the page range, then asks Claude to extract the topic-relevant content verbatim before storyboarding it.

### Optional flags

| Flag | What it does |
| --- | --- |
| `--cast Doraemon --cast Nobita` | Set recurring characters (repeat the flag). Default cast: Doraemon + Nobita. |
| `--setting "Tokyo middle school"` | Light setting hint shared with the storyboard model. |
| `--reference ./refs/page1.png` | Reference comic page / character sheet sent to Nano Banana 2 with **every** panel request to lock visual style. Repeat the flag for multiple. |
| `--no-chain` | Disable rolling self-reference (off by default — usually you want it on). |
| `--no-qa` | Skip the visual-consistency QA subagent (default: ON). |
| `--qa-retries N` | Re-render any panel whose QA verdict is `fail` up to N times (default: 1). |
| `--out ./my_outputs` | Override the output directory. |

### Visual consistency (Nano Banana 2)

When `IMAGE_BACKEND=gemini`, the agent uses **two** layers of reference-image conditioning to keep every panel in the same universe:

1. **Static references** — every image you pass with `--reference` is base64-embedded in the `inlineData` parts of every Gemini call. Use this for character turnarounds, palette sheets, or a published page from a comic you want to match.
2. **Rolling self-reference** — after panel N renders, its PNG bytes are cached and prepended to panel N+1's request. This is the same trick the original `gemini_image_gen_template.js` used and stops the model from drifting (e.g. swapping a "futuristic math lab" for a "cottage" mid-story).

Example with three locked references plus rolling chain:

```bash
c2c topic "Riemann Sums" --grade "AP Calculus AB" \
  --reference ./refs/doraemon_sheet.png \
  --reference ./refs/nobita_sheet.png \
  --reference ./refs/sample_page.jpg
```

The agent caps references at 6 per request (Nano Banana 2 accepts up to 14, but we leave headroom for the prompt + latency).

---

## How the pipeline works

```
   ┌────────────┐    ┌──────────────┐    ┌────────────────┐    ┌──────────────┐
   │  Input     │ ─► │  Lesson plan │ ─► │   Storyboard    │ ─► │ Panel render │
   │ (topic /   │    │  (Claude     │    │  (Claude JSON, │    │ (SVG via     │
   │  md / PDF) │    │   JSON)      │    │   6 scenes)    │    │  Claude OR   │
   └────────────┘    └──────────────┘    └────────────────┘    │  PNG via     │
                                                               │  Nano        │
                                                               │  Banana 2)   │
                                                               └──────┬───────┘
                                                                      │
                                                                      ▼
                                                     ┌──────────────────────────┐
                                                     │ QA subagent (Claude       │
                                                     │ vision) -- scores each    │
                                                     │ panel on 6 axes; failing  │
                                                     │ panels are re-rendered    │
                                                     │ with the reviewer's       │
                                                     │ suggestions appended.     │
                                                     └──────┬───────────────────┘
                                                            │
                                                            ▼
                                                     ┌────────────────┐
                                                     │  PDF comic     │
                                                     │  (ReportLab +  │
                                                     │   svglib) +    │
                                                     │  QA appendix   │
                                                     └────────────────┘
```

Each stage is a single Claude / Gemini call with a tightly-scoped system prompt; intermediate artifacts are written to disk so failures are recoverable and individual stages are easy to iterate on.

### The visual-QA subagent (`curriculum_to_comic/qa.py`)

After every panel is rendered, the QA subagent rasterizes its SVG with the
same `svglib + reportlab.renderPM` path the final PDF uses, then sends the
rendered PNG **plus** the storyboard's scene brief to Claude vision. The
reviewer returns a strict-JSON `PanelQAReport` (`pass | warn | fail` plus
six diagnostic axes: style match, visual density, scene fidelity, dialogue
bubble readability, math overlay visibility, and series consistency). Any
panel with a `fail` verdict is re-rendered up to `--qa-retries` times with
the reviewer's concrete `suggestions` appended to the illustrator prompt.

Every run also gets a `qa_reports.json` artifact and a QA appendix table at
the back of the final PDF.

---

## Python API

```python
from curriculum_to_comic import ComicAgent
from curriculum_to_comic.extractors import from_topic

agent = ComicAgent(cast=["Doraemon", "Nobita"])
result = agent.run(from_topic("Definite Integrals", "AP Calculus AB"))

print(result.book.pdf_path)
print(result.storyboard.scenes[0].dialogue)
```

---

## Pluggable image backends

| Backend (`IMAGE_BACKEND=`) | Cost | Look | Required key |
| --- | --- | --- | --- |
| `svg` _(default fallback)_ | Free | Vector / cel-shaded | none beyond Claude |
| `gemini` _(recommended)_ | Pay-per-image via Google | Photorealistic anime manga | `GEMINI_API_KEY` |

When `IMAGE_BACKEND=gemini`, panels are generated by **Google's Nano Banana 2** (`gemini-3.1-flash-image-preview`) and embedded as PNGs inside the same SVG layout the SVG backend uses, so the PDF compiler is unchanged.

## Roadmap

- [x] Pluggable image backends (SVG default, Gemini Nano Banana 2 wired)
- [ ] OpenAI gpt-image + Replicate SDXL backends
- [ ] Voice-over export with ElevenLabs (`dialogue.txt` is already TTS-clean).
- [ ] Web UI (Streamlit) for non-technical teachers.
- [ ] Standards-alignment auto-tagger (CCSS / NGSS / AP CED).

---

## Configuration reference

All settings via env vars (loaded from `.env`):

| Var | Default | Purpose |
| --- | --- | --- |
| `ANTHROPIC_API_KEY` | _(required)_ | Claude API key |
| `C2C_REASONING_MODEL` | `claude-sonnet-4-5` | Model for lesson + storyboard |
| `C2C_VISUAL_MODEL` | `claude-sonnet-4-5` | Model for SVG panels |
| `GEMINI_API_KEY` | _(optional)_ | Required when `IMAGE_BACKEND=gemini` |
| `IMAGE_BACKEND` | `svg` | `svg` (free) or `gemini` (Nano Banana 2) |
| `C2C_OUTPUT_DIR` | `outputs` | Where to write runs |

---

## License

MIT. See `LICENSE`.
