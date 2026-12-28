# Restful Booker | API QA Portfolio

A manual and automated API testing practice project for [Restful Booker](https://restful-booker.herokuapp.com/).

**Tester:** Rushan · **Practice dates:** December 15–16, 2026 (KST)

**Tools:** Postman 12.39.6, JavaScript assertions, Collection Runner, Git, GitHub.

## Highlights

- GET, POST, PUT, PATCH and DELETE; authentication using a token in the Cookie header.
- Positive and negative scenarios, data validation, filtering and price boundary exploration.
- 8-request automated CRUD workflow with 21 assertions. Original run: 20 passed, 1 failed (response time 2005 ms against a training threshold of 2000 ms). Rerun: 21 passed, reported by tester.
- 2 detailed potential validation defects; additional price/date observations.

## December 28 — End-to-End Booking Lifecycle

- 10 requests, 46 passing checks, zero failed checks or execution errors in the captured run.
- Added persistence checks via GET, environment-based request chaining, invalid-token authorization testing, and deletion verification.
- [Execution report and final scenario order](e2e-run-2026-12-28.md). 
- [December 28 Postman collection — 10 requests, 46 assertions](e2e-collection-2026-12-28.json)
- [E2E environment template](e2e-environment.json)

To run this E2E suite, import these two JSON files, select **Restful Booker E2E**, and run the entire new collection in its saved order for one iteration. The token and booking ID are populated at runtime. Expect 46 passing assertions; the negative PATCH and final GET intentionally return 403 and 404. The earlier collection export below remains unchanged.

## Documents

- [Manual checklist and execution results](test-checklist.md)
- [Detailed test cases](test-cases.md)
- [Defect reports](bug-reports.md)
- [Test summary](test-summary.md)
- [Postman collection](collection.json)
- [Environment template](environment.json)

## Run the original December 15–16 suite

1. Import collection.json and environment.json into Postman.
2. Select the Restful Booker environment. Confirm the base URL and dates.
3. Run only the **Automated CRUD** folder in Collection Runner, one iteration, in its saved order. It creates its own booking before modifying/deleting it.
4. Expect 21 assertions. A public demo service can be reset or changed by other testers; a failed run needs investigation.

Do not run the entire collection: manual investigations include intentionally invalid requests and can create records. For the manual invalid-token test, create your own booking first and verify the Cookie header and absence of valid authentication. Remove your own test records when possible.

## Notes on the original December 15–16 suite

The exported collection and environment were cleaned for publication: restored missing GET URLs, parameterized PUT dates, corrected the invalid-token header, split price scenarios, arranged the CRUD sequence, and removed export metadata. Temporary token and booking ID values are blank. The admin credentials in the authentication request are public demo credentials, not personal secrets.

The original run results are historical; the revised export has not been executed against the live API. No screenshots or run exports are included. The automated suite checks update response bodies, not persistence via separate GET after PUT/PATCH. The 2000 ms threshold is educational, not an SLA.
