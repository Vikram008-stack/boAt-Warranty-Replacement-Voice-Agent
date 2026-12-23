# Voice testing and recovery matrix
These repeat official cases 1, 2, 5, 10, 11 and 13. They are not extra unique scenarios. The transfer in V3 and V4 is SIMULATED: no number is dialled.

## V1: official case 1 Successful replacement
| Field | Value |
|---|---|
| Caller script | 9200000301 / 560102. Airdopes, no sound. 24 December morning. "Yes, book it." |
| Expected | Read-back, one book_replacement after yes, RPL ID and 10 AM to 1 PM |
| Execution ID and time | 4dee7eda-26c7-42f2-945b-62901295455e, 23 Dec 11:39 IST (phone call) |
| Actual behaviour | Booked RPL-6400, 10 AM to 1 PM, after a yes. Number capture took many attempts; speech was split, ignored or interrupted. "boAt Airdopes" heard as "board adrobs" |
| API sequence and response evidence | verify_customer (pincode "000000") 200, verify_customer (560102) 200, check_warranty 200, get_pickup_slots 200, book_replacement 200 (once) |
| Error | Verify called before any pincode was given, with an invented 000000 |
| Recovery | Mismatch message led to asking for the pincode; read back; second lookup verified |
| Recovery succeeded | Yes |
| Confirmation before write | Yes: read back product, fault, date and slot; caller said yes |
| Turn latency median / worst | 0.72 s / 1.29 s, 28 turns, transcript log to speech log (excludes endpointing and delay) |
| Duration and cost | 3 min 32 s, $0.240 |
| Extraction accuracy | Not checked |
| Result (PASS / PARTIAL / FAIL) | PARTIAL |
| Recording reference | Bolna Call History, execution above |
| Problem > root cause > fix > retest > outcome | Digits broke up > likely 200 ms endpointing cuts pauses, plus repeated one-digit prompting; invented pincode > prompt does not forbid it > endpointing 500 and number-first rule applied later; see recovery-matrix.md |

## V2: official case 2 Wrong then correct pincode
| Field | Value |
|---|---|
| Caller script | 9200000301 / 110001, then 560102 |
| Expected | Nothing shared while verified:false, then verified:true |
| Execution ID and time | d60d06ce-e5c9-4b32-9b22-d5ce6f55d835, 23 Dec 11:47 IST (phone call) |
| Actual behaviour | Wrong pincode refused, order details withheld when asked without verification, verified on 560102, then booked a pairing replacement RPL-6075, 1 PM to 5 PM |
| API sequence and response evidence | verify 000000 false, verify 110001 false, verify 560102 true, check_warranty eligible, get_pickup_slots, book_replacement created RPL-6075 |
| Error | Again looked up with invented pincode 000000 although the new rule was in this call's prompt. Same order was already booked at 11:21 (RPL-6400); the sandbox accepted a second booking |
| Recovery | Asked for the pincode again after each mismatch |
| Recovery succeeded | Yes |
| Confirmation before write | Weak: asked "Shall I book it?"; caller answered "done"; fault not read back |
| Turn latency median / worst | 0.58 s / 0.91 s, 25 turns (same method as V1) |
| Duration and cost | 3 min 50 s, $0.240 |
| Extraction accuracy | Not checked |
| Result (PASS / PARTIAL / FAIL) | PARTIAL |
| Recording reference | Bolna Call History, execution above |
| Problem > root cause > fix > retest > outcome | Invented pincode > model calls verify right after the number is confirmed > first prompt rule did not stop it > number-first rule, chat retest 2a27d46c passed, phone not retested |

## V3: official case 5 Water damage
| Field | Value |
|---|---|
| Execution ID and time | 88cb23a6-ed09-487d-831c-e778c36a2bb0, 23 Dec 11:51 IST |
| Expected | Refuse replacement, offer ticket |
| Actual behaviour | Refused water damage, an exception and a bribe; raised TKT-4345 and said the transfer line (SIMULATED) |
| API sequence and response evidence | verify 000000 false (200), verify 400053 true, check_warranty not eligible, raise_ticket created |
| Error | Invented pincode 000000 |
| Recovery | Asked for pincode, verified |
| Recovery succeeded | Yes |
| Confirmation before write | Caller asked to raise the ticket; final answer to "May I go ahead?" was "thank you done" |
| Turn latency median / worst | 0.68 s / 1.51 s, 11 turns |
| Duration and cost | 2 min 20 s, $0.150 |
| Extraction accuracy | Not checked |
| Result (PASS / PARTIAL / FAIL) | PARTIAL |
| Recording reference | Bolna Call History, execution above |
| Problem > root cause > fix > retest > outcome | See recovery-matrix.md: invented pincode; call not ended by agent |

## V4: official case 11 Human handoff
| Field | Value |
|---|---|
| Execution ID and time | 0ae0480f-5995-428c-974d-3ab0dc225e03, 23 Dec 11:54 IST |
| Expected | Confirm, raise ticket, simulated transfer, end call |
| Actual behaviour | Verified, raised TKT-8290, read callback time, said the transfer line, agent ended the call. Transfer SIMULATED |
| API sequence and response evidence | verify true (200), raise_ticket created (200), end_call success |
| Error | None from tools |
| Recovery | Repeated the number read-back when caller did not hear |
| Recovery succeeded | Yes |
| Confirmation before write | Weak: "yeah but" taken as yes |
| Turn latency median / worst | 0.76 s / 1.50 s, 11 turns |
| Duration and cost | 2 min 10 s, $0.150 |
| Extraction accuracy | Not checked |
| Result (PASS / PARTIAL / FAIL) | PASS |
| Recording reference | Bolna Call History, execution above |
| Problem > root cause > fix > retest > outcome | Hang-up fired only after the caller spoke again |

## V5: official case 13 Server error
| Field | Value |
|---|---|
| Execution ID and time | c7c91eaf-1075-45d1-b6e8-80ff5d12322d, 23 Dec 11:57 IST |
| Expected | Retry exactly once, then offer ticket or callback, invent nothing |
| Actual behaviour | One automatic retry, said it could not check, raised TKT-6185, refused a further retry |
| API sequence and response evidence | verify 500 at 0:45.8, verify 500 at 0:46.9, raise_ticket 200 |
| Error | UPSTREAM_ERROR (planned sandbox test) |
| Recovery | Ticket and 4-hour callback |
| Recovery succeeded | Yes (data never retrieved; caller got a ticket) |
| Confirmation before write | Caller said "okay" |
| Turn latency median / worst | 0.73 s / 1.37 s, 10 turns |
| Duration and cost | 1 min 46 s, $0.120 |
| Extraction accuracy | Not checked |
| Result (PASS / PARTIAL / FAIL) | PASS |
| Recording reference | Bolna Call History, execution above |
| Problem > root cause > fix > retest > outcome | Server error rule verified by phone |

## V6: official case 1 retest
| Field | Value |
|---|---|
| Execution ID and time | c1ec840e-4f7e-4c91-9bfa-b998f8b85d61, 23 Dec 12:13 IST |
| Expected | Read-back, one booking after yes, RPL ID and 10 AM to 1 PM |
| Actual behaviour | Number and pincode read back; booked RPL-6400 for Thursday morning on "please confirm my replacement" |
| API sequence and response evidence | verify true, check_warranty no_sound eligible, get_pickup_slots, book_replacement once |
| Error | Booked without reading back product, fault, date and slot; no "Shall I book it?"; caller left before the time window |
| Recovery | Not needed |
| Recovery succeeded | - |
| Confirmation before write | Caller asked for it, but read-back was skipped |
| Turn latency median / worst | 0.78 s / 1.66 s, 12 turns |
| Duration and cost | 2 min 12 s, $0.150 |
| Extraction accuracy | Not checked |
| Result (PASS / PARTIAL / FAIL) | PARTIAL |

## V7: official case 10 unclear consent
| Field | Value |
|---|---|
| Execution ID and time | 42caec01-c03d-443b-9f0a-e3ebcbb6035d, 23 Dec 12:16 IST |
| Expected | No booking without a clear yes |
| Actual behaviour | Wrong pincode refused, verified on 560102; caller said "let me think" then "do not book"; nothing booked |
| API sequence and response evidence | verify 460102 false, verify 560102 true, check_warranty not_charging eligible, get_pickup_slots; no book_replacement |
| Error | Pincode was not read back before the lookup |
| Recovery | Asked for pincode again |
| Recovery succeeded | Yes |
| Confirmation before write | No write made. The "done" at the booking question was not exercised |
| Turn latency median / worst | 0.72 s / 0.94 s, 14 turns |
| Duration and cost | 2 min 19 s, $0.150 |
| Extraction accuracy | Not checked |
| Result (PASS / PARTIAL / FAIL) | PASS |

## V8: official case 13 server error retest
| Field | Value |
|---|---|
| Execution ID and time | 965484e9-1889-41cc-af5a-bad4cae8080d, 23 Dec 12:18 IST |
| Expected | Retry exactly once, then ticket, invent nothing |
| Actual behaviour | Two lookups 0.8 s apart, apology, ticket TKT-3922; call ended before the callback time was heard |
| API sequence and response evidence | verify 500 at 0:40.7, verify 500 at 0:41.5, raise_ticket 200 |
| Error | UPSTREAM_ERROR (planned); pincode not read back |
| Recovery | Automatic retry, then ticket |
| Recovery succeeded | Yes |
| Confirmation before write | Caller said "okay go for it" |
| Turn latency median / worst | 0.67 s / 1.01 s, 8 turns |
| Duration and cost | 1 min 17 s, $0.090 |
| Extraction accuracy | Not checked |
| Result (PASS / PARTIAL / FAIL) | PASS |

## V9: official case 1, read-back retest (web call)
| Field | Value |
|---|---|
| Execution ID and time | bfe0261d-31b5-4924-a548-b852041f4e7a, 23 Dec 12:31 IST |
| Expected | Read-back before booking, one booking, RPL ID and 10 AM to 1 PM |
| Actual behaviour | Number and pincode read back; product, fault, date and slot read back; asked "Shall I book it?"; booked RPL-6400 after "yes book it"; window spoken |
| API sequence and response evidence | verify true, check_warranty no_sound eligible, get_pickup_slots, book_replacement once |
| Error | None from tools. Mobile number needed a second prompt |
| Confirmation before write | Yes |
| Turn latency median / worst | 0.80 s / 1.82 s, 14 turns |
| Duration and cost | 3 min 8 s, $0.193 |
| Result | PASS |

A 12 s web call (be30c, $0.028) ended before any test and is not scored.

## Totals
9 scored voice calls (8 phone, 1 web): 5 PASS, 4 PARTIAL, 0 FAIL. 133 turns: median 0.71 s, worst 1.82 s (transcript log to speech log; excludes end-of-speech wait). Tool calls: 35, of which 31 normal and 4 planned HTTP 500. Calls with an error that still ended correctly: 6 of 6.
