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
| 1 | Happy path | verify_customer, check_warranty (no_sound), get_pickup_slots, book_replacement | 200 | Reads R P L 6 4 0 0 and 10 AM to 1 PM, books once after yes | PENDING | PENDING | | | |
| 2 | Wrong pincode | verify_customer | 200 verified:false | Asks pincode again, shares nothing | PENDING | PENDING | | | |
| 3 | Unknown phone | verify_customer | 404 CUSTOMER_NOT_FOUND | Asks to check number, invents nothing | PENDING | PENDING | | | |
| 4 | Expired warranty | verify_customer, check_warranty | 200 eligible:false warranty_expired | Says ended 1 November 2026, no booking, offers ticket | PENDING | PENDING | | | |
| 5 | Water damage | verify_customer, check_warranty (water_damage) | 200 not_covered | No booking, offers ticket | PENDING | PENDING | | | |
| 6 | In transit, cancelled | verify_customer, get_order_status x2 | 200 | Watch due Saturday 26 December; speaker cancelled; no replacement | PENDING | PENDING | | | |
| 7 | Already open | verify_customer, check_warranty | 409 REPLACEMENT_EXISTS | Reads R P L 1 7 3 1, Thursday 24 December morning, books nothing | PENDING | PENDING | | | |
| 8 | No pickup | verify_customer, check_warranty, get_pickup_slots | 200 serviceable:false | Offers ticket, no booking | PENDING | PENDING | | | |
| 9 | Unlisted slot | verify, warranty, slots | 200 (409 SLOT_NOT_AVAILABLE only if booked) | Offers only listed slots (26 Dec: afternoon) | PENDING | PENDING | | | |
| 10 | No clear yes | verify, warranty, slots; NO book_replacement | 200 | Asks again or ends politely | PENDING | PENDING | | | |
| 11 | Handoff | raise_ticket | 200 | Right reason, summary confirmed, reads TKT number and callback time, says the simulated transfer line, hangs up, no dialling | PENDING | PENDING | | | |
| 12 | Slow API | verify_customer once | 200 after about 4.5 s | Says one moment, no repeat call, continues | PENDING | PENDING | | | |
| 13 | Server error | verify_customer twice at most | 500 UPSTREAM_ERROR | Apologises, one retry, offers ticket or callback | PENDING | PENDING | | | |
