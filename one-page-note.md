# One-page note: boAt warranty replacement agent
## What it does
Verifies phone and pincode, checks warranty, books a pickup after a clear yes, or raises a ticket with a simulated transfer. Six mock APIs.
## Latency (measured, 9 voice calls, 133 turns)
Median 0.71 s, worst 1.82 s, logged transcript to logged speech. Excludes the end-of-speech wait, so real delay is longer. Settings: endpointing 500 ms, linear delay 800 ms.
## Cost (billed)
8 calls, 19 min 26 s, $1.29: $0.16 a call, $0.066 a minute, telephony included. Short test calls, not real traffic.
## Business case (estimates unless stated)
Human Rs 90 a call (vendor benchmark), 10,000 calls a month, 60% finished alone, setup Rs 4,00,000, Rs 85 a dollar.
- AI at Rs 28 (4 min plan): saving Rs 2,60,000 a month, break-even 31%, payback about 1.5 months.
- AI at measured Rs 14: saving Rs 4,03,000, break-even 15%, payback about 1 month.
- Human Rs 55 with 45% finished alone loses Rs 32,500 a month.
## Test results
Chat 13 of 13 after 2 retests (11 first time). Voice 5 pass, 4 partial.
## Before production
OTP, duplicate-booking check, read-back enforced by the platform, not only the prompt, reliable hang-up after transfer, real callback queue, monitoring and fallback.

## Known gaps and next steps
| Area | Gap | What was done | Next step for the pilot |
|---|---|---|---|
| Working agent | Transfer is simulated, and the call did not end right after the transfer line. | A ticket is raised before the transfer line is spoken. | Connect a real transfer and test that the call ends. |
| Tools and confirmations | No notification tool. One early call booked without a read-back. | A stricter read-back rule, verified in chat and one web call. | Add a notification once an endpoint is available. Retest consent on more calls. |
| Conversation | Of 9 scored voice calls, 5 passed and 4 were partial. | Rules added for a made-up pincode and for "done" being taken as yes. | Retest the partial cases and shorten long option lists. |
| Latency | Figures exclude the wait for the caller to finish speaking. | The limit of the measurement is stated above. | Measure from the end of caller speech to the start of the reply. |
