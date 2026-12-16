# API checklist and manual results

Status reflects the tester's reported execution, not a new run. Expected validation errors are hypotheses where the API specification does not state the behavior.

| ID | Scenario | Expected | Actual | Result |
|---|---|---|---|---|
| TC-01 | List bookings | 200; array of numeric IDs | 200; array, 878 ms, 31.15 KB | Pass |
| TC-02 | Retrieve existing booking | 200; booking object | 200; 718 ms, 940 B | Pass |
| TC-03 | Non-existing ID | 404 | 404; Not Found, 627 ms, 758 B | Pass |
| TC-04 | Filter Jane Doe | Matching IDs | 200; several IDs unavailable or mismatched; disappeared on repeat | Inconclusive |
| TC-05 | Create valid booking | 200; ID and matching data | 200; ID and data, 664 ms, 963 B | Pass |
| TC-06 | Retrieve created booking | 200; matching data | 200; matching data, 736 ms, 926 B | Pass |
| TC-07 | Create token | 200; non-empty string | 200; token received, 616 ms, 796 B | Pass |
| TC-08 | Full update | 200; price 250, deposit false, Dinner | 200; matching data, 205 ms, 924 B | Pass (response) |
| TC-09 | Partial update | 200; price 350, other fields unchanged | 200; other fields reported unchanged, 626 ms, 940 B; exact updated price not separately logged in manual report | Pass in automated rerun |
| TC-10 | Delete own booking | 201; subsequent GET not found | 201, 193 ms, 756 B; GET Not Found | Pass |
| TC-11 | Missing firstname | 400 or validation 4xx | 500, 624 ms, 772 B, plain text | Fail vs hypothesis |
| TC-12 | Price as string abc | 400 or validation 4xx; no creation | 200, null price; GET confirmed null, 203 ms, 959 B | Fail vs hypothesis |
| TC-13 | Price -1 | Reject if negative prices forbidden | 200, -1 | Potential issue |
| TC-14 | Price 0 | Depends on requirements | 200, 0 | Inconclusive |
| TC-15 | Price 1 | Accept if allowed | 200, 1 | Pass vs hypothesis |
| TC-16 | Checkout before checkin | Reject reversed dates | 200; reversed dates in response, 671 ms, 961 B | Fail vs hypothesis |
| TC-17 | Invalid token | 403; no changes | 403, 615 ms, 766 B; unchanged price | Inconclusive: exported request sent token as query parameter; corrected header needs retest |

The public shared environment can change between calls. The initial 404 results caused by accidentally using POST instead of GET are excluded as test execution errors. Timings are individual observations, not performance benchmarks.
