# Recovery matrix
| Defect | Root cause (inferred unless shown in logs) | Fix | Retest | Evidence | Outcome |
|---|---|---|---|---|---|
| verify_customer called with invented pincode 000000 | Model looked up as soon as the number was confirmed | First a rule "never fill in zeros" (did not hold); then ask number first, pincode only after a yes | Chat | Logs 4dee7eda, d60d06ce, 88cb23a6 (defect); 2a27d46c (one lookup, real pincode) | Verified: calls c1ec840e, 42caec01, 965484e9 sent no made-up value |
| Mobile number split or ignored | 200 ms endpointing cut pauses between digits | Endpointing 500 ms, keywords | Phone | 4dee7eda, d60d06ce (before / mixed); 88cb23a6, 0ae0480f, c7c91eaf (correct at first read-back) | Improved, small sample |
| Server error: API message read, no retry | Prompt let the API text be spoken | One automatic retry, then ticket | Chat, then phone | 75639e99 (fail), 0736acc1 (retry after a caller turn), c7c91eaf (two lookups 1.2 s apart, TKT-6185) | Verified |
| Expiry date not said | Rule missing | State the end date | Chat | test-log.md, test 4 retest | Verified |
| "done", "yeah but" accepted as yes | Yes not defined | Listed as not a yes | None | d60d06ce, 0ae0480f | Open |
| Call not ended straight after transfer line | Hang-up check appears to run on caller turns | Prompt line to end the call | Chat | 0ae0480f (ended after caller spoke), 88cb23a6 (caller hung up), 2a27d46c (no hang-up action) | Open; 15 s silence timeout |
| Second booking accepted on same order | Mock API keeps no state | None possible in prompt | None | RPL-6400 then RPL-6075 | Production needs duplicate check |

| Read-back skipped before booking | Model treated "please confirm my replacement" as enough | Stricter read-back rule | Chat, then web call | f92af (chat), bfe0261d | Verified once |

## Before and after
| Problem | Before | After | Verified how |
|---|---|---|---|
| Invented pincode | 000000 in calls 1 to 3 | None in calls 6 to 8 | Phone and chat |
| Broken digits | Calls 1 and 2 split or ignored | Calls 3 to 8 read back correctly | Phone, small sample |
| Unclear consent | "done", "yeah but" accepted | "let me think": nothing booked | Partly; "done" not re-exercised |
| Server failure | No retry, API message read | One retry, then ticket | Phone, twice |
| Ending after simulated transfer | Not ended straight away | No new evidence | Open |
