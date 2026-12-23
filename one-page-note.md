# One-page note: boAt warranty replacement agent
## What it does
Verifies phone and pincode, checks warranty, books a pickup after a clear yes, or raises a ticket with a simulated transfer. Six mock APIs.
## Latency (measured, 5 phone calls, 85 turns)
Median 0.70 s, worst 1.51 s, from logged transcript to logged speech. Excludes end-of-speech wait (500 ms) and linear delay (800 ms).
## Cost (measured)
5 calls, 13 min 38 s, $0.90: $0.18 a call, $0.066 a minute. Short test calls, not real traffic.
## Business case (estimates unless stated)
Human Rs 90 a call (vendor benchmark), 10,000 calls a month, 60% finished alone, setup Rs 4,00,000, Rs 85 a dollar.
- AI at Rs 28 (4 min plan): saving Rs 2,60,000 a month, break-even 31%, payback about 1.5 months.
- AI at measured Rs 15: saving Rs 3,87,000, break-even 17%, payback about 1 month.
- Human Rs 55 with 45% finished alone loses Rs 32,500 a month.
## Test results
Chat 13 of 13 after 2 retests (11 first time). Phone 2 pass, 3 partial.
## Before production
OTP, duplicate-booking check, reliable hang-up after transfer, real callback queue, monitoring and fallback.
