# Recovery matrix
| Defect | Root cause (inferred unless shown in logs) | Fix | Retest | Evidence | Outcome |
|---|---|---|---|---|---|
| verify_customer called with invented pincode 000000 | Model looked up as soon as the number was confirmed | First a rule "never fill in zeros" (did not hold); then ask number first, pincode only after a yes | Chat | Logs 4dee7eda, d60d06ce, 88cb23a6 (defect); 2a27d46c (one lookup, real pincode) | Fixed in chat; not retested by phone |
| Mobile number split or ignored | 200 ms endpointing cut pauses between digits | Endpointing 500 ms, keywords | Phone | 4dee7eda, d60d06ce (before / mixed); 88cb23a6, 0ae0480f, c7c91eaf (correct at first read-back) | Improved, small sample |
| Server error: API message read, no retry | Prompt let the API text be spoken | One automatic retry, then ticket | Chat, then phone | 75639e99 (fail), 0736acc1 (retry after a caller turn), c7c91eaf (two lookups 1.2 s apart, TKT-6185) | Verified |
| Expiry date not said | Rule missing | State the end date | Chat | test-log.md, test 4 retest | Verified |
| "done", "yeah but" accepted as yes | Yes not defined | Listed as not a yes | None | d60d06ce, 0ae0480f | Open |
| Call not ended straight after transfer line | Hang-up check appears to run on caller turns | Prompt line to end the call | Chat | 0ae0480f (ended after caller spoke), 88cb23a6 (caller hung up), 2a27d46c (no hang-up action) | Open; 15 s silence timeout |
| Second booking accepted on same order | Mock API keeps no state | None possible in prompt | None | RPL-6400 then RPL-6075 | Production needs duplicate check |

## Before and after
| Problem | Before | After | Verified how |
|---|---|---|---|
| Invented pincode | 000000 sent in 3 phone calls | One lookup with the real pincode | Chat only |
| Broken digits | Split or ignored in calls 1 and 2 | Read back correctly in calls 3 to 5 | Phone, small sample |
| Ambiguous consent | "done", "yeah but" accepted | Rule added | Not yet |
| Server failure | No retry, API message read | One retry, then ticket | Phone |
| Ending after simulated transfer | Not ended straight away | Unchanged in evidence | Open |
