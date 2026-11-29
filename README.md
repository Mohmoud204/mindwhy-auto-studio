# MindWhy Auto Studio 🧠

**Free automation app for the MindWhy YouTube channel — from topic to publishing package, no n8n, no server, no card.**

The user picks a **topic + an idea + a duration**, presses **«شغّل كل شيء» (Run everything)**, and the app does the rest automatically — with the user present only at the two approval gates he chose himself: **picking the idea** and **approving the script**.

Live demo of the same pattern: the Flash agent (single `index.html`, GitHub + Vercel).

## What it does (the pipeline)

1. **Topic** — type a topic/category, or tap one of 3 ready topics.
2. **Ideas** — the LLM generates 10 ideas (JSON: title, hook line, one-sentence answer, 3 mechanisms, experiment). User clicks ONE. *(Approval gate 1)*
3. **Duration** — 1 / 3 / 5 / 10 minutes (default 5). Word targets: 150 / 450 / 750 / 1500 words; ~6 scenes per minute. Character outfit is locked here and repeated verbatim in every scene image prompt.
4. **Run everything** — automatic, in order, each step with live status (waiting / running / done / failed):
   - **a. Research** — real sources via CORS-open APIs: Wikipedia search + summary REST API and DuckDuckGo Instant Answer. Sources are listed, editable, addable, removable. If none are found the app says so plainly and lets the user paste sources manually. **Sources are never invented.**
   - **b. Script** — LLM (Prompt 2 from the prompt pack): full American English script + title + description (with verbatim sources) + 15 tags + thumbnail question + 3 Shorts. *(Approval gate 2 — scenes wait for the «اعتمد السكريبت» button.)*
   - **c. Scenes** — LLM (Prompt 3) in batches (one script section per request, max 10 scenes per request): exact voiceover slices, image prompt with character/outfit lock, duration, SFX, subtitle text — plus a Wan 2.1 and an LTX-Video image-to-video prompt per scene.
   - **d. Images** — one 1280×720 image per scene via Pollinations (Flux), batches of 10 with a 5s gap, per-image retry.
   - **e. Voiceover** — per-scene numbered text files (`scene-01.txt`…) ready to paste into **TTSMaker, Christ voice 2599 (US male)**. Optional in-browser preview via `speechSynthesis`, clearly labelled "preview only — NOT Christ".
   - **f. Subtitles + montage files** — downloadable `subtitles.ass` (white text, thick black outline, bottom safe area, max 2 lines) and `ffmpeg-montage.sh` (concat + subtitle burn-in + loudnorm −16.5 LUFS) and `wan-prompts.txt`, `ltx-prompts.txt`, plus the combined `video-prompts.txt` (model picker: Wan 2.1 / LTX-Video / Both, default Both).
   - **g. Thumbnail** — Pollinations base image, then the video's question drawn on it with canvas (bold white, thick black outline, bottom-center), downloadable as 1280×720 PNG.
   - **h. Publishing package** — title, description, tags, thumbnail question, 3 Shorts, pinned-comment text for Shorts — each with a copy button — plus a manual YouTube Studio upload checklist (Sat / Tue / Thu schedule).
5. **Projects** — every run is saved in `localStorage` (topic, idea, duration, script, scenes, statuses) with resume; past projects listed in the sidebar; export `scenes.json` + `script.txt`.

## Video models — Wan 2.1 and LTX-Video

The app generates per-scene image-to-video prompts for **both** models: `wan-prompts.txt` (Wan 2.1), `ltx-prompts.txt` (LTX-Video, phrased with short simple motion descriptions — LTX works best with simple, clear motion), and the combined `video-prompts.txt` (both sections, or only the model picked in the picker). **Wan 2.1:** stronger motion quality and finer detail, but needs a bigger GPU and more time. **LTX-Video:** faster and lighter, great for quick batches. GPU note: small models (Wan 2.1 1.3B and small LTX variants) run on free Colab T4; the big 13B/14B models need a bigger GPU like Kaggle P100.

## LLM engine (free, no key required)

- **Recommended: OmniRoute on your PC, or a Groq free key** — fastest, no 45s waits (see "Text providers" below). **Default without any key: Pollinations keyless text** — `POST https://text.pollinations.ai/openai`, model `openai-fast`, OpenAI-compatible. Verified working from this VM (1.3s) and from a browser (1997 ms). Anonymous tier: one request at a time per IP with gaps — the app queues LLM calls sequentially and enforces the anonymous tier's 45s gap between replies (with a visible countdown and automatic retry on HTTP 402 FREE_LIMIT) and shows "waiting" honestly.
- **Presets in Settings:** **Groq free key** (default `openai/gpt-oss-120b`, alt `openai/gpt-oss-20b`), Pollinations keyless (default when no key is saved), **Gemini free key** (`https://generativelanguage.googleapis.com/v1beta/openai`, `gemini-2.5-flash` / `gemini-2.0-flash`), **OpenRouter free** (`openrouter/free`), plus custom base URL + model + key (free OpenAI-compatible providers only). Keys are saved **separately per provider** in `localStorage` and are sent nowhere except the chosen provider.
- Long outputs: `max_tokens` 6000. If a JSON reply fails to parse, the app retries once with "reply with JSON only", then shows the raw text and the parse error honestly — never silently faking a result.
- All fetches have timeouts (AbortController: 90s text, 120s images) and show the exact error in Arabic.


## Text providers (free)

Priority for text generation — the app tries them in this order and falls back automatically:

1. **Your chosen provider** (whatever preset you picked in Settings).
2. **OmniRoute (local, on your PC)** — base `http://localhost:20128/v1`, model = your Combo name (a combo of free models with auto-fallback). Free, open-source, runs on your computer (omniroute.online). Works only from your computer's browser, not from your phone. If OmniRoute is not running, the app falls back automatically.
3. **Groq (free key)** — `openai/gpt-oss-120b` (default) or `openai/gpt-oss-20b` (30 RPM / 1,000 RPD / 8,000 TPM / 200,000 TPD each on the free tier). Get a free key in ~2 minutes: sign in with Google at **https://console.groq.com/keys** (no card) and paste the key once in Settings.
4. **Gemini (free key)** — `gemini-2.5-flash` / `gemini-2.0-flash` from AI Studio (no card).
5. **OpenRouter (free key)** — `:free` models, e.g. `openrouter/free`.
6. **Pollinations keyless (last resort)** — no key needed, but the anonymous tier allows only 1 reply every 45 seconds per IP; the app waits automatically (visible countdown) and retries on HTTP 402 FREE_LIMIT.

Keys are saved **separately per provider** in the browser (localStorage) and stay saved when you switch providers. A provider with no saved key is skipped in the chain, so a missing key never blocks a run. No paid model, paid tier, or paid provider anywhere.

## Free models only — no paid models, ever

The app offers **only free providers**: **Groq free key** (recommended), Pollinations keyless, Gemini free key, and OpenRouter `:free` models. There is no paid model, paid tier, or paid provider ID anywhere in the UI, the settings, or this README.

If a free model hits its rate or quota limit (HTTP 429 or a rate-limit message), the app **automatically falls back to another free model** (Pollinations keyless is the last-resort fallback). If every free model is limited at the same time, the app tells the user plainly to **wait a few minutes and try again** — it never suggests paying or upgrading.

## Design

- Dark Claude-Code style (`#0f0f0f` bg, `#141414`/`#1a1a1a` panels, `#262626` borders, accent `#D97757`), Arabic RTL default + EN toggle.
- Sidebar with pipeline steps (live status dots), centered main area, sticky bottom action bar.
- **All UI text is Arabic (EN toggle switches the UI to English); ALL generated content (ideas, script, scenes, titles, descriptions) is American English.**

## Honest limits (also stated inside the app)

- **No in-browser video rendering** — the app gives scene images + voiceover text + subtitles + the ffmpeg script; the real video is rendered with ffmpeg.
- **No Christ voice inside the app** — the real Christ voice comes from TTSMaker with the exported per-scene text.
- **No direct YouTube upload** — upload stays manual in YouTube Studio (checklist provided).
- **No AI video generation inside the app** (provider 403 region block) — instead each scene gets a Wan 2.1 and an LTX-Video image-to-video prompt ready to paste into ComfyUI/Colab.
- **No passwords, no fake uploads, no invented sources.**
- **No paid models** — free providers only; on rate limits the app falls back to another free model or tells you to wait.

## Files

- `index.html` — the whole app (single file, all CSS+JS inline, no external JS dependencies).
- `vercel.json` — `cleanUrls` + rewrite everything to `/index.html`.
- `README.md` — this file.

## Run locally

```bash
cd mindwhy-auto-repo
python3 -m http.server 8000
# open http://localhost:8000/
```

## Deploy (Vercel, free)

Import the GitHub repo in Vercel — no build command, no environment variables. The API key (if any) is entered inside the app's Settings, never as an env var.
