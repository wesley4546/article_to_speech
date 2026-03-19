# article_to_speech — Research & Direction Plan

## Your Goal

> Provide a way to **listen to articles being read aloud as you read them**, to aid comprehension.

The key differentiator here is the **synchronized reading experience** — audio + visual text together, not just a "paste URL, get audio file" tool.

---

## What Already Exists

There are **many** mature tools that already solve this problem, both free and paid:

### Polished commercial products
| Tool | Highlights | Cost |
|------|-----------|------|
| **Speechify** | Word-by-word highlight sync, 200+ voices, browser extension + mobile, PDF/web/docs | Free tier; $139/yr for premium |
| **NaturalReader** | Chrome extension, handles web/PDF/Google Docs/ePub, AI voices | Free tier; paid plans |
| **Voice Out** | Chrome extension, 100+ voices, highlight sync, background listening | Free |
| **Read Aloud** | Open-source Chrome/Firefox extension, 40+ languages, cloud AI voices (Google, Azure, OpenAI) | Free |

### Built-in browser features
| Tool | Highlights |
|------|-----------|
| **Microsoft Edge Read Aloud** | Built-in, free, neural voices, word highlighting as it reads — essentially your exact use case out of the box |
| **Chrome "Listen to this page"** | Native Chrome feature for reading pages aloud |

### Emerging / niche tools
| Tool | Highlights |
|------|-----------|
| **Readwise Reader** | TTS + annotation + note-sync — rated top pick for 2026 |
| **SwiftRead** | Flashes words one at a time while reading aloud (speed-reading focus) |
| **Paper2Audio** | Good for academic papers specifically |

### Open-source Python TTS libraries (if you did build it)
| Library | Notes |
|---------|-------|
| **Coqui TTS** | High-quality neural voices, multiple model architectures |
| **pyttsx3** | Simple, works offline, lower voice quality |
| **RealtimeTTS** | Real-time streaming, supports many backends (OpenAI, ElevenLabs, Edge, Kokoro) |
| **Kokoro** | Lightweight (82M params), high quality, Apache 2.0 licensed |

---

## Honest Assessment

### The "don't build it" case
- **Microsoft Edge Read Aloud** does exactly what you described — for free, built into the browser, with word-level highlighting sync. It works on any webpage.
- **Read Aloud** (open-source Chrome/Firefox extension) also does this well and supports swapping in premium AI voices.
- **Speechify** is the most polished version of this concept and has years of development behind it.
- Building a Python CLI/app would give you a *worse* experience than these browser-integrated tools, since the whole point is reading along visually while listening.

### The "build it anyway" case — possible niches
If you want to build something for **learning** or to scratch a specific itch, here are angles where existing tools fall short:

1. **Article extraction + offline audio generation** — Fetch an article by URL, extract clean text (via `trafilatura` or `readability`), generate an audio file (via Kokoro/Edge TTS) for offline listening (commute, gym). Basically a personal podcast maker.
2. **Synchronized HTML reader** — A local web app that shows the article with word-level highlight sync, using a modern open-source TTS. Think "Edge Read Aloud but self-hosted and customizable."
3. **AI-enhanced reading** — Summarize or annotate the article with an LLM before/during reading. Add vocabulary definitions, section summaries, or difficulty-adjusted versions.
4. **Batch processing pipeline** — Feed it an RSS feed or reading list, wake up to a playlist of audio articles. None of the free tools do this well.

---

## Recommendation

### If the goal is just to solve the problem for yourself:
**Use Microsoft Edge Read Aloud or the "Read Aloud" browser extension.** They already do exactly what you described, are free, and work today.

### If the goal is to build something as a project:
**Go with option 1 or 4 above** — a CLI tool that takes article URLs and produces audio files for offline listening. This is a genuine gap, is achievable as a Python project, and avoids competing with browser-integrated tools on their home turf.

A rough architecture would be:

```
article_to_speech/
├── pyproject.toml
├── src/
│   └── article_to_speech/
│       ├── __init__.py
│       ├── cli.py              # CLI entry point (click/typer)
│       ├── extractor.py        # Article fetching + content extraction
│       ├── tts.py              # TTS engine abstraction (edge-tts, kokoro, etc.)
│       └── output.py           # Audio file output (MP3/WAV)
├── tests/
└── README.md
```

**Key libraries:**
- `trafilatura` or `newspaper3k` — article extraction from URLs
- `edge-tts` (free, no API key) or `kokoro` — speech synthesis
- `typer` — CLI interface
- `pytest` — testing

---

## Open Questions for You

1. Do you want to **use an existing tool** and call it done, or **build this as a learning/portfolio project**?
2. If building: CLI tool for offline audio, or a web app with synchronized reading?
3. Voice quality preference: free (Edge TTS) vs. high-quality local (Kokoro, ~82M model) vs. paid API (OpenAI/ElevenLabs)?
