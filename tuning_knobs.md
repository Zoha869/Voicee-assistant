# LiveKit Voice Agent — Tuning Knobs Report

*Project:* LiveKit Voice Assistant (Groq LLM + Deepgram STT/TTS + Silero VAD)
*Tested by:* Zoha Javed
*Date:* August 2026

---

## 1. Overview

This report documents empirical testing of AgentSession tuning parameters on a LiveKit voice agent. Each knob was changed one at a time, keeping all other parameters constant, and tested live via the LiveKit Cloud Console using consistent voice prompts.

*Stack used:*
- LLM: Groq (llama-3.3-70b-versatile)
- STT: Deepgram
- TTS: Deepgram
- VAD: Silero

---

## 2. Baseline Configuration (Default — Best Overall Result)

This was the starting configuration, and it produced the most natural, balanced conversational experience:

python
session = AgentSession(
    vad=silero.VAD.load(min_silence_duration=0.55),
    stt=deepgram.STT(),
    llm=groq.LLM(model="llama-3.3-70b-versatile"),
    tts=deepgram.TTS(),
    allow_interruptions=True,
    min_endpointing_delay=0.5,
    max_endpointing_delay=3.0,
)


| Parameter | Baseline Value |
|---|---|
| min_endpointing_delay | 0.5s |
| max_endpointing_delay | 3.0s |
| allow_interruptions | True |
| min_silence_duration (VAD) | 0.55s |

*Observed behavior:* Quick, natural response after user stops speaking. Agent correctly waits through short thinking pauses. User can interrupt agent mid-response, and agent stops immediately.

---

## 3. Tested Knob Changes & Results

| # | Knob | Baseline → Changed | Observed Result |
|---|---|---|---|
| 1 | min_endpointing_delay | 0.5s → *1.5s* | Agent noticeably delays before responding — feels slower and less natural, but avoids cutting the user off. |
| 2 | allow_interruptions | True → *False* | Agent no longer stops when interrupted; it continues speaking its full response regardless of user input. |
| 3 | max_endpointing_delay | 3.0s → *1.0s* | Agent starts responding prematurely — cuts in while the user is still mid-sentence during a brief pause (e.g., "umm..."), producing unnatural interruptions. |

---

## 4. Measured Latency (from terminal logs)

Latency was measured directly from AgentSession debug logs — specifically the time between user turn committed (user finished speaking) and conversation_item_added for the assistant's reply. The same test prompt ("Tell me a short joke.") was used across runs for a fair comparison.

| Run | Config | endpointing_delay (from log) | User turn committed | Assistant reply ready | *Latency* |
|---|---|---|---|---|---|
| A | Baseline (max_endpointing_delay=3.0) | 3.0 | 16:17:20.269 | 16:17:24.454 | *4.19s* |
| B | Baseline (max_endpointing_delay=3.0), repeat | 3.0 | 16:20:55.165 | 16:20:59.536 | *4.37s* |
| C | max_endpointing_delay=1.0 | 1.0 | 16:23:46.431 | 16:24:00.946 | *14.52s** |

*\*Note on Run C:* this run showed repeated inference is slower than realtime warnings from the Silero VAD plugin and a job executor is unresponsive warning, indicating the local machine was under heavier load during this test. The unusually high latency is therefore likely affected by system performance at the time of testing, not purely by the max_endpointing_delay change itself. This run should be re-tested under normal system load for a cleaner comparison.

*Baseline average (Runs A & B): ~4.28s* response latency, measured consistently under normal system conditions.

An earlier test with a different prompt ("Can you tell me about the weather today?") measured *9.16s* latency — longer responses naturally take more generation time, which is why the "Tell me a short joke" prompt was standardized for comparison above.

---

## 5. Recommendation

Based on empirical testing, the *baseline configuration* (min_endpointing_delay=0.5, max_endpointing_delay=3.0, allow_interruptions=True) gave the best overall balance of responsiveness and natural conversation flow, and is recommended as the production default.

| Use Case | Recommended Setting |
|---|---|
| General conversational assistant | Baseline (as above) |
| Fast-turnaround / low-latency bots | Lower min_endpointing_delay (~0.3–0.5s), keep allow_interruptions=True |
| Announcements / instructions that must not be cut off | allow_interruptions=False |
| Users who pause to think mid-sentence | Keep max_endpointing_delay ≥ 2.5–3.0s to avoid premature cutoffs |

---

## 6. Test Methodology

- Each knob was changed individually (single-variable testing), all other parameters kept constant.
- Test performed via LiveKit Cloud Console with live voice input.
- Consistent test prompt ("Tell me a short joke.") was used across latency-measured runs for fair comparison.
- Terminal transcript logging (conversation_item_added event) was used to confirm LLM responses independent of audio playback.
- Latency figures were computed from AgentSession debug log timestamps (user turn committed → conversation_item_added for assistant), not estimated manually — giving precise, reproducible measurements.
- One run (Run C) was affected by local system load (VAD inference running slower than realtime); this is flagged in Section 4 rather than silently included as clean data.
-