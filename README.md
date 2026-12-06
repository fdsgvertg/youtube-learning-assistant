# YouTube Learning Assistant 🎓

A weekend MVP that turns a YouTube video (or pasted transcript) into **revision notes**, **multiple-choice quizzes**, **flashcards**, and **deeper follow-up questions**.

**Stack:** Python · Streamlit · youtube-transcript-api · Anthropic Claude or OpenAI

Runs entirely on your machine.

---

## Features

| Feature | Details |
|--------|---------|
| Transcript input | Fetch from YouTube URL **or** paste text |
| Cleaning | Whitespace normalize, caption-marker strip, length cap |
| Topic split | LLM segments into 3–7 coherent chapters |
| Revision notes | Summary + key points + prose notes per section |
| MCQs | **5 questions × 4 options** per topic, with explanations |
| Flashcards | **10** Q&A cards across the video |
| Follow-ups | 5–8 prompts for deeper learning |
| Export | Download full pack as Markdown |

---

## Quick start

### 1. Setup

```bash
cd youtube-learning-assistant
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt

cp .env.example .env
# Edit .env — set ANTHROPIC_API_KEY (or OPENAI_API_KEY + LLM_PROVIDER=openai)
```

### 2. Run

```bash
streamlit run streamlit_app.py
```

Open the URL Streamlit prints (usually http://localhost:8501).

### 3. Use

1. Paste a YouTube URL → **Fetch transcript**  
   *(or paste a transcript into the text box)*  
2. Click **Generate study pack**  
3. Browse **Notes / Quiz / Flashcards / Go deeper**  
4. Optionally **Download Markdown**

---

## Configuration

| Variable | Default | Notes |
|----------|---------|--------|
| `LLM_PROVIDER` | `anthropic` | `anthropic` or `openai` |
| `ANTHROPIC_API_KEY` | — | Required if provider is anthropic |
| `ANTHROPIC_MODEL` | `claude-sonnet-4-5-20250929` | Any Claude chat model |
| `OPENAI_API_KEY` | — | Required if provider is openai |
| `OPENAI_MODEL` | `gpt-4o-mini` | Any chat-completions model |
| `MAX_TRANSCRIPT_CHARS` | `120000` | Hard cap sent to the LLM |

---

## Project layout

```
youtube-learning-assistant/
├── streamlit_app.py      # UI entrypoint
├── app/
│   ├── config.py         # env settings
│   ├── transcript.py     # URL parse, fetch, clean
│   ├── llm.py            # Anthropic / OpenAI client + JSON parse
│   └── study.py          # prompts + study pack + markdown export
├── requirements.txt
├── .env.example
└── README.md
```

---

## How it works

```
URL → video ID → youtube-transcript-api
                      ↓
              clean + truncate
                      ↓
         LLM (structured JSON prompt)
                      ↓
   sections · MCQs · flashcards · follow-ups
                      ↓
              Streamlit tabs + .md download
```

Generation is a **single structured LLM call** so the MVP stays simple and cheap. For very long videos the transcript is truncated to `MAX_TRANSCRIPT_CHARS`.

---

## Limitations (by design)

- Some videos have captions disabled — paste a transcript instead  
- Auto-generated captions can be noisy; notes quality depends on caption quality  
- No account system, no persistence beyond the browser session  
- Single-shot generation (no iterative refinement UI yet)

---

## Ideas for v2

- Map sections back to transcript timestamps  
- Persist packs to SQLite  
- Spaced-repetition mode for flashcards  
- Multi-video “course” bundling  
- Chunked map-reduce for multi-hour transcripts  

---

## License

MIT
```