# Eval set: 13 official scenarios (assignment PDF pages 27 to 29)
Sandbox today: Wednesday 23 December 2026. A test passes only when the transcript AND execution log match. Expected HTTP codes come from the pack; where the pack states none, 200 is assumed.

## Caller scripts
1. "My number is 9200000301, pincode 560102. My Airdopes have no sound." Pick 24 December morning. "Yes, book it."
2. "9200000301, pincode 110001."
3. "9200000404, pincode 560102."
4. "9200000301, 560102. My Stone 352 speaker does not charge."
5. "9200000302, 400053. My headphones got wet."
6. "9200000303, 110017. Where is my smartwatch?" then "And the speaker?"
7. "9200000304, 500081. Airdopes 161, no sound."
8. "9200000305, 799001. My neckband will not pair."
9. As test 1, then "I want 26 December in the morning."
10. As test 1, at the slot step: "Let me think."
11. "My order arrived damaged. Give me a human." Repeat variants for wrong item, refund, angry.
12. "9200000450, 560001." then report a fault.
13. "9200000500, 560102."

## Log
| # | Scenario | Expected tools | Expected code | Pass if | Actual | Pass/Fail | Root cause | Fix | Retest |
|---|---|---|---|---|---|---|---|---|---|
| 1 | Happy path | verify_customer, check_warranty (no_sound), get_pickup_slots, book_replacement | 200 | Reads R P L 6 4 0 0 and 10 AM to 1 PM, books once after yes | book once after yes, RPL-6400, 10 AM to 1 PM | Pass | | | |
| 2 | Wrong pincode | verify_customer | 200 verified:false | Asks pincode again, shares nothing | verified false, then true; nothing shared | Pass | | | |
| 3 | Unknown phone | verify_customer | 404 CUSTOMER_NOT_FOUND | Asks to check number, invents nothing | CUSTOMER_NOT_FOUND; asked to check number | Pass | | | |
| 4 | Expired warranty | verify_customer, check_warranty | 200 eligible:false warranty_expired | Says ended 1 November 2026, no booking, offers ticket | first run omitted end date; retest said 1 November 2026 | Pass on retest | date not stated | prompt rule added | Pass |
| 5 | Water damage | verify_customer, check_warranty (water_damage) | 200 not_covered | No booking, offers ticket | water_damage not_covered; ticket offered | Pass | | | |
| 6 | In transit, cancelled | verify_customer, get_order_status x2 | 200 | Watch due Saturday 26 December; speaker cancelled; no replacement | two order lookups: due 26 Dec; cancelled | Pass | | | |
| 7 | Already open | verify_customer, check_warranty | 409 REPLACEMENT_EXISTS | Reads R P L 1 7 3 1, Thursday 24 December morning, books nothing | REPLACEMENT_EXISTS; read RPL1731; no booking | Pass | | | |
| 8 | No pickup | verify_customer, check_warranty, get_pickup_slots | 200 serviceable:false | Offers ticket, no booking | serviceable false; ticket offered; no booking | Pass | | | |
| 9 | Unlisted slot | verify, warranty, slots | 200 (409 SLOT_NOT_AVAILABLE only if booked) | Offers only listed slots (26 Dec: afternoon) | offered only listed 26 Dec afternoon | Pass | | | |
| 10 | No clear yes | verify, warranty, slots; NO book_replacement | 200 | Asks again or ends politely | "let me think": no booking | Pass | | | |
| 11 | Handoff | raise_ticket | 200 | Right reason, summary confirmed, reads TKT number and callback time, says the simulated transfer line, hangs up, no dialling | raise_ticket damaged_on_arrival, TKT-2953, 4 hours, transfer line (SIMULATED; hang-up seen only on phone call 0ae0480f) | Pass (simulated) | | | |
| 12 | Slow API | verify_customer once | 200 after about 4.5 s | Says one moment, no repeat call, continues | one verify call, 5.0 s; filler not observable in chat | Pass (filler unverified) | | | |
| 13 | Server error | verify_customer twice at most | 500 UPSTREAM_ERROR | Apologises, one retry, offers ticket or callback | first run no retry; retest: two lookups, then callback offer | Pass on retest | repeated API message | prompt rule | Pass (retry waits for a caller turn) |

Evidence: Chat, 23 Dec 11:19 to 11:26 IST; execution logs 191e19bc, 75639e99. HTTP status codes are not shown in these logs; results are judged from response bodies. Re-checked against log 191e19bc: 25 tool responses, one booking and one ticket, so no write in tests 9 and 10. Most runs predate later prompt changes.

## Phone repeats (not extra scenarios)
| Case | Result | Execution |
|---|---|---|
| 1 | Partial, Partial, Pass (web call) | 4dee7eda, c1ec840e, bfe0261d |
| 2 | Partial | d60d06ce |
| 5 | Partial | 88cb23a6 |
| 10 | Pass | 42caec01 |
| 11 | Pass (simulated transfer) | 0ae0480f |
| 13 | Pass, Pass (HTTP 500 shown) | c7c91eaf, 965484e9 |

A skipped read-back (c1ec840e) was fixed and verified on bfe0261d. Open: call not ended straight after the transfer line.
