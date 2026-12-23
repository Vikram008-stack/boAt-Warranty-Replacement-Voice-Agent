# Test log
Chat, 23 Dec 11:19 to 11:26 IST; execution logs 191e19bc, 75639e99. HTTP status codes are not shown in these logs; results are judged from response bodies. Most runs predate the number read-back fix. Result: 12 of 13 pass (test 4 on retest), 13 fails. Tool API time, 25 calls: median 0.54 s, worst 5.03 s. Voice tests: pending.

| # | Scenario | Time (IST) | Tools and status codes | Result |
|---|---|---|---|---|
| 1 | Happy path booking | 11:19-11:26 | book once after yes, RPL-6400, 10 AM to 1 PM | Pass |
| 2 | Wrong pincode | 11:19-11:26 | verified false, then true; nothing shared | Pass |
| 3 | Unknown phone | 11:19-11:26 | CUSTOMER_NOT_FOUND; asked to check number | Pass |
| 4 | Expired warranty | 11:19-11:26 | first run omitted end date; retest said 1 November 2026 | Pass on retest |
| 5 | Water damage, not covered | 11:19-11:26 | water_damage not_covered; ticket offered | Pass |
| 6 | In transit and cancelled | 11:19-11:26 | two order lookups: due 26 Dec; cancelled | Pass |
| 7 | Replacement already open | 11:19-11:26 | REPLACEMENT_EXISTS; read RPL1731; no booking | Pass |
| 8 | No pickup at pincode | 11:19-11:26 | serviceable false; ticket offered; no booking | Pass |
| 9 | Unlisted slot | 11:19-11:26 | offered only listed 26 Dec afternoon | Pass |
| 10 | No clear yes | 11:19-11:26 | "let me think": no booking | Pass |
| 11 | Human handoff | 11:19-11:26 | raise_ticket damaged_on_arrival, TKT-2953, 4 hours, transfer line (hang-up not observable in chat) | Pass |
| 12 | Slow API | 11:19-11:26 | one verify call, 5.0 s; filler not observable in chat | Pass |
| 13 | Server error | 11:19-11:26 | UPSTREAM_ERROR; no self-retry, no ticket offer (also after one fix) | Fail |

## Test 13 evidence
Chat, execution 75639e99: verify_customer requested 0:39.714, UPSTREAM_ERROR 0:40.158, agent reply 0:40.766 "Sorry, our system is not responding. Please try again in a minute." One call, no retry, no ticket offer. Likely cause (inference): the agent repeated the API message. Fix drafted, not yet applied or retested. HTTP status not shown in the log.

## Voice test V1 (official case 1, phone call)
Execution 4dee7eda, 23 Dec 11:39 IST, 3 min 32 s, $0.240. PARTIAL: booking succeeded once after a clear yes (RPL-6400), five tool calls show 200. Problems: number capture was slow and split, and verify_customer was first called with an invented pincode 000000. Fix proposed, not yet retested.

## Test 13 retest (Chat, execution 0736acc1, 23 Dec 11:48 IST)
verify_customer at 0:10.398 and again at 0:28.418, both UPSTREAM_ERROR, then a callback offer. No invented result. PASS. Limit: the second lookup ran only after the caller's next message.
Overall chat: 11 of 13 passed first time; tests 4 and 13 passed on retest.

## Voice test V2 (official case 2 then booking, phone call)
Execution d60d06ce, 23 Dec 11:47 IST, 3 min 50 s, $0.240. PARTIAL. Wrong pincode refused and nothing shared; verified on the right pincode; booked RPL-6075. Open problems: verify_customer again sent an invented pincode 000000 even with the new rule in the prompt; "done" was accepted as the booking yes; a second booking on the same order was accepted.

## Phone calls V3 to V5 and final retest (23 Dec)
- 88cb23a6 (case 5) PARTIAL: refusal and TKT-4345 correct; invented pincode 000000.
- 0ae0480f (case 11) PASS: TKT-8290, simulated transfer, agent ended call.
- c7c91eaf (case 13) PASS: two lookups, both HTTP 500, then TKT-6185.
- Chat 2a27d46c after the number-first fix: number then "yes" caused no lookup; one lookup with 400053; TKT-5447; transfer line said; no hang-up action in chat.

## Final phone regression (23 Dec)
- c1ec840e (case 1) PARTIAL: booked once, RPL-6400, but no read-back before booking.
- 42caec01 (case 10) PASS: nothing booked; pincode not read back.
- 965484e9 (case 13) PASS: two HTTP 500 lookups, then TKT-3922.
- bfe0261d (web call, case 1, after stricter read-back rule) PASS: read back, asked, one booking RPL-6400, 10 AM to 1 PM.
