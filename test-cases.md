# Detailed API test cases

Environment: Restful Booker public demo, Postman 12.39.6 (export metadata), macOS (version not recorded for this session). Use only bookings created for this practice.

## TC-05 / TC-06 — Create and retrieve a booking

Priority: High. Preconditions: select environment; API available.

1. POST /booking with firstname Rushan, lastname QATest, totalprice 150, depositpaid true, checkin 2027-01-10, checkout 2027-01-15, additionalneeds Breakfast.
2. Save the returned bookingid.
3. GET /booking/{bookingid} using the returned ID.
4. Compare all fields with the submitted body.

Expected: 200 for both; valid numeric ID; matching data.
Actual: both returned 200 and matching data was reported. PASS.

## TC-08 / TC-09 — Full and partial update

Priority: High. Preconditions: create a new booking; obtain valid token via POST /auth.

1. PUT /booking/{bookingid} with Cookie: token=<token> and full body changing totalprice to 250, depositpaid to false and additionalneeds to Dinner.
2. Validate response.
3. PATCH same ID with totalprice 350 and valid Cookie.
4. Validate updated price and unchanged fields.

Expected: both 200, fields match each operation.
Actual: automated assertions passed in final historical run. Separate GET persistence checks are not automated. PASS for response validation.

## TC-10 — Delete booking

Priority: High. Preconditions: own existing booking; valid token.
1. DELETE /booking/{bookingid} with valid Cookie.
2. GET the same ID.
Expected: 201 for DELETE (demo-specific); 404 and Not Found for GET.
Actual: passed in final historical run.

## TC-11 — Required field missing

Priority: Medium. POST /booking with valid body except no firstname.
Expected: validation 4xx; no booking creation (hypothesis).
Actual: 500 Internal Server Error, 3/3. FAIL vs hypothesis. See API-BUG-001.

## TC-12 — Invalid price type

Priority: High. POST /booking with totalprice "abc", otherwise valid body. Retrieve returned ID using GET.
Expected: validation 4xx, no creation (hypothesis).
Actual: 200, null price confirmed through GET. POST behavior reproduced 3/3. FAIL vs hypothesis. See API-BUG-002.

## TC-17 — Invalid token

Priority: High. Create own booking and note its price. PATCH with only Cookie: token=invalid123, no valid auth or cookie jar; set price to 500. GET again.
Expected: 403, price unchanged.
Historical actual: 403 and unchanged price, but export had token in query rather than header. Corrected request needs fresh execution.
