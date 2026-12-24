# Needle (Cactus Compute) — how it fits ESpeechServer

**Status:** exploration / not wired into `app.py` yet. Do **not** add `cactus-needle` to default Render deps until a product explicitly opts in.

**Upstream:** [cactus-compute/needle](https://github.com/cactus-compute/needle) · pip `cactus-needle` · weights [Cactus-Compute/needle2](https://huggingface.co/Cactus-Compute/needle2)

**Companion:** `docs/AGENT_BRAIN.md` §8.3

---

## 1. What it is (and is not)

| Needle is | Needle is not |
|-----------|----------------|
| A **tiny on-device language model** for **tool calling** and **structured extraction** (Needle 2: ~45M params, **~14MB** engine, **~28MB RAM** per session) | **Not TTS** |
| **Not STT** — it does not hear audio | Not a Whisper / Google Speech replacement |
| **Text in → JSON out** (grammar-constrained calls) | Not a chatty study-guide writer (no free-text essays) |
| Offline inference after the engine is cached | A substitute for `youtube-transcript-api` / yt-dlp |

Cactus’s **separate** engine (`cactus transcribe`, Whisper/Parakeet) *can* do speech. That is **not** this repo’s Needle package. Mixing them up is the main confusion.

**Mental model:** ESpeechServer remains the **ears**. Needle is a **tiny brain** that turns transcript text into **typed JSON** or **function calls**, with a **confidence score** (act above a threshold; escalate below).

```
audio / YouTube URL
        → ESpeechServer  (captions or Google SR)
        → plain `transcription` string
        → Needle extract() / Needle.run(tools=…)
        → structured payload  OR  empty [] (off-topic / refuse)
        → optional: big LLM only when Needle.confidence is low
```

---

## 2. Why it is interesting for this product

1. **Same codeset, two products** already share STT. Needle is the first **cheap, local** step after text exists:
   - **Liberation Lab / YesSpeech:** transcript → outline, quiz items, glossary terms, “is this educational?” flags.
   - **Nori:** live speech → intents (`save_note`, `set_timer`, `append_transcript_chunk`) without calling a 7B+ cloud model on every utterance.
2. **RAM budget:** ~28MB for a Needle session is compatible with **Render free (512MB)** *if* we keep **one gunicorn worker** and do **not** load Needle in parallel with ffmpeg + yt-dlp on the same request.
3. **Contract matches our JSON APIs:** `extract(text, PydanticModel)` or `@needle.tool` + `agent.run(query)`.
4. **Confidence gating** is built in: low score → keep showing raw transcript, or call a larger model later. Fine-tuned `.cact` files currently report `confidence: null` (calibration is base-model only).

---

## 3. What not to use it for

- Replacing **`/uploadAudio`** or **`/transcribeUrl`**.
- Generating long “wow” study-guide prose. Needle **refuses** with empty `[]` when no declared tool fits; it does **not** write markdown essays.
- Feeding **end-user YouTube cookies**. Unrelated; still a bad idea (see `AGENT_BRAIN` cookies/embeds).
- Shipping **`cactus-needle` on every Nori deploy by default** until measured: first process download from Hugging Face, extra image size, and JAX/engine platform tags (`manylinux2014_x86_64`, etc.).

---

## 4. Product-shaped schemas (starting points)

### 4.1 Liberation Lab — extract a teaser card

```python
from pydantic import BaseModel

class StudyTeaser(BaseModel):
    title: str
    one_sentence_summary: str
    key_points: list[str]
    quiz_questions: list[str]
    terms_to_define: list[str]
```

```python
import needle
teaser = needle.extract(transcription, StudyTeaser)
# teaser is a StudyTeaser or None
```

Pass **only** the transcript (and maybe video title). Do not expect timestamps unless they appear in the text.

### 4.2 Nori — live speech as tools

```python
import needle

@needle.tool
def save_note(text: str):
    "Persist a short note from the user's spoken words."
    return {"ok": True, "n": len(text)}

@needle.tool
def ignore_noise():
    "Call when the utterance is not a command (cough, filler, background)."
    return {"ignored": True}

agent = needle.Needle(tools=[save_note, ignore_noise])
out = agent.run(transcription)
```

Off-topic / unmatched → empty calls `[]` — treat as “no command.”

---

## 5. Where to run it (three placements)

| Placement | Pros | Cons |
|-----------|------|------|
| **A. Same Flask process** (`ENABLE_NEEDLE=true`, lazy-load one global `Needle`) | One URL; Lab WordPress already proxies | RAM + first-download on Render; competing with ffmpeg |
| **B. Separate small worker / second Render service** | Isolate OOM; Nori stays lean | Another deploy to operate |
| **C. On-device (future Nori / native)** | Tiny RAM; no cloud round-trip | Needs mobile Cactus runtime, not this Flask repo |

**Recommendation:** prototype **A** behind an env flag on **YesSpeech only**; keep Nori STT-only until latency/RAM is measured. Optional later: `POST /structureTranscript` so WordPress can send `{ "transcription": "..." }` without re-uploading audio.

Suggested response shape (if implemented):

```json
{
  "ok": true,
  "source": "needle_extract",
  "confidence": 0.91,
  "schema": "StudyTeaser",
  "data": { "title": "...", "key_points": [] }
}
```

Low confidence or `None` extract → `422` or `200` with `data: null` and `next_step: "use_raw_transcription"` (do not invent fields).

---

## 6. Ops notes (if we opt in)

- **Install:** `pip install cactus-needle` (engine fetched once from HF into `~/.cache/cactus-needle/`). Air-gap: `needle fetch` / `NEEDLE_LIB_PATH`.
- **Docker:** bake the engine in the image (`needle fetch` in Dockerfile) so Render cold starts do not hit Hugging Face.
- **Do not** load Needle on the same request as **yt-dlp + ffmpeg + chunked Google SR**. Sequence: finish STT → drop media temps → then extract.
- **Fine-tune:** JSONL of `{query, tools, answers}` → LoRA → `needle build … --out my.cact`. Use for Lab-specific field names; remember confidence may be `None` after tune.
- **Legal:** extraction of user transcripts still falls under product ToS / educational-use policy.

---

## 7. Decision log

| Date | Decision |
|------|----------|
| 2026-08-18 | Explore only. Document here. **Do not** add Needle to `requirements.txt` or production `app.py` until YesSpeech wants `/structureTranscript` and RAM is measured on Render. |

---

## 8. Quick local try (developer laptop)

```bash
pip install cactus-needle
python - <<'PY'
from pydantic import BaseModel
import needle

class StudyTeaser(BaseModel):
    title: str
    one_sentence_summary: str
    key_points: list[str]

text = "Photosynthesis converts light energy into chemical energy in plants."
print(needle.extract(text, StudyTeaser))
PY
```

First run downloads the engine; later runs are offline.
