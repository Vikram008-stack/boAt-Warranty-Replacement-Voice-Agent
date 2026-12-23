# boAt warranty replacement voice agent ("Maya")
Mesa School case study. Mock API and mock data. Not affiliated with or endorsed by boAt.

**Status:** agent configured and saved (6 tools, extraction, call summary). Not yet tested; see the eval log.

## Contents
- [prompt.md](prompt.md): system prompt
- [tools/](tools/): six tool definitions, key replaced by `<PASTE_KEY_HERE>`
- [eval-13.md](eval-13.md): 13 scenarios and results
- [one-page-note.md](one-page-note.md): latency, cost, business case
- [test-log.md](test-log.md): run log
- [architecture.mmd](architecture.mmd): components diagram

## Setup
1. In Bolna Agent Studio, build a cascaded agent with English as the only language.
2. Welcome message and Canvas: copy from `prompt.md`.
3. Tools tab, Custom Function, Write manually: paste each JSON in `tools/`, replacing the whole placeholder (angle brackets included) with the class key from the assignment pack.
5. Check one read tool returns 200 in the execution log, then run `eval-13.md`.

## Saved agent settings
Agent ID `0709019d-424e-43fe-8efb-3202112462e8`. Cascaded. openai gpt-5.4-mini, low verbosity and reasoning, 300 tokens. Deepgram nova-3. ElevenLabs Turbo v2.5. Endpointing 500 ms, linear delay 800 ms, 2 words to interrupt, call timeout 600 s.

## Layers, latency and fallback
| Layer | Measured latency | Fallback today |
|---|---|---|
| Speech to text (Deepgram) | pending | none configured |
| Model (gpt-5.4-mini) | pending | none configured |
| Voice (ElevenLabs) | pending | none configured |
| Mesa API | pending | spoken apology, one retry for lookups, ticket offer (prompt rule) |
| Human handoff | raise_ticket | ticket number, callback time, then a simulated transfer line and hang-up |

At 10,000 calls a day we would add provider fallback, monitoring and alerts, and a live transfer queue. These are proposals, not built.

## Components
Solid: in the design and being configured. Dashed: not yet in place.
```mermaid
flowchart LR
  C[Caller: web call] --> STT[STT: Deepgram] --> LLM[LLM + prompt in Bolna] --> TTS[TTS: ElevenLabs] --> C
  LLM --> T[6 custom tools] --> API[(Mesa mock API)]
  API --> H[Simulated transfer line, hang up, specialist calls back]
  LLM --> E[Extractions and call summary]
```

## Known limits
- Phone plus pincode is weak identity proof.
- The human transfer is simulated: after the ticket the agent says it is transferring, then hangs up. No number is dialled. The assignment asks for a real transfer, so this may cost marks.
- No provider fallback is configured.
- The boAt pack has no notify (Telegram or email) endpoint.

## Results (23 Dec)
- Unique scenarios: 13 official cases. Chat: 11 of 13 passed first time, 13 of 13 after fixes (tests 4 and 13 retested). Not all were re-run after later prompt changes.
- Phone: 5 calls repeating cases 1, 2, 5, 11, 13: 2 pass, 3 partial, 0 fail. See voice-matrix.md.
- Turn time (85 turns): median 0.70 s, worst 1.51 s, transcript log to speech log; excludes 500 ms endpointing and 800 ms linear delay settings.
- Calls: average 2 min 44 s and $0.18; 5 calls $0.90; total spend about $1.05.
- Recovery and open defects: recovery-matrix.md.
- The human transfer is SIMULATED: ticket, spoken line, hang-up. No number is dialled. The brief expects a transfer tool, so this may be graded differently.
- Saved settings: endpointing 500 ms, linear delay 800 ms, words before interrupting 2, silence hang-up 15 s; transcriber keywords boAt, Airdopes, Stone, Rockerz, Wave, pincode.
