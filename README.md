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
| Speech to text (Deepgram) | not measured per part | none configured |
| Model (gpt-5.4-mini) | not measured per part | none configured |
| Voice (ElevenLabs) | not measured per part | none configured |
| Mesa API | not measured per part | spoken apology, one retry for lookups, ticket offer (prompt rule) |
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
- 13 official scenarios in Chat: 11 passed first time, 13 after retests of 4 and 13. Not all re-run after later prompt changes.
- 9 voice calls (8 phone, 1 web; cases 1, 2, 5, 10, 11, 13): 5 pass, 4 partial, 0 fail. See voice-matrix.md.
- Turn time (133 turns): median 0.71 s, worst 1.82 s, transcript log to speech log; excludes end-of-speech wait, so the caller hears a longer gap.
- Phone calls: average 2 min 26 s and $0.16; $1.29 for 8; total billed $1.69.
- Recovery, open defects: recovery-matrix.md. Read-back skip fixed and verified on one call. Open: call not ended straight after the transfer line.
- The human transfer is SIMULATED: ticket, spoken line, hang-up. No number is dialled.
- Saved settings: endpointing 500 ms, linear delay 800 ms, words before interrupting 2, silence hang-up 15 s; transcriber keywords boAt, Airdopes, Stone, Rockerz, Wave, pincode.
