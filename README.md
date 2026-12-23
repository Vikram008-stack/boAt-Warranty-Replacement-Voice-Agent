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
4. Tools tab, Transfer Call: add an authorised destination number.
5. Check one read tool returns 200 in the execution log, then run `eval-13.md`.

## Saved agent settings
Agent ID `0709019d-424e-43fe-8efb-3202112462e8`. Cascaded. openai gpt-5.4-mini, low verbosity and reasoning, 300 tokens. Deepgram nova-3. ElevenLabs Turbo v2.5. Endpointing 200 ms, linear delay 800 ms, 2 words to interrupt, call timeout 600 s.

## Layers, latency and fallback
| Layer | Measured latency | Fallback today |
|---|---|---|
| Speech to text (Deepgram) | pending | none configured |
| Model (gpt-5.4-mini) | pending | none configured |
| Voice (ElevenLabs) | pending | none configured |
| Mesa API | pending | spoken apology, one retry for lookups, ticket offer (prompt rule) |
| Human handoff | pending | ticket with callback time |

At 10,000 calls a day we would add provider fallback, monitoring and alerts, and a tested transfer queue. These are proposals, not built.

## Components
Solid: in the design and being configured. Dashed: not yet in place.
```mermaid
flowchart LR
  C[Caller: web call] --> STT[STT: Deepgram] --> LLM[LLM + prompt in Bolna] --> TTS[TTS: ElevenLabs] --> C
  LLM --> T[6 custom tools] --> API[(Mesa mock API)]
  LLM -.-> X[Transfer Call: destination pending] -.-> H[Human]
  LLM --> E[Extractions and call summary]
```

## Known limits
- Phone plus pincode is weak identity proof.
- Human transfer is pending a destination number.
- No provider fallback is configured.
- The boAt pack has no notify (Telegram or email) endpoint.
