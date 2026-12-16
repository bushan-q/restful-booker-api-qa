# Potential API defects

The observed behaviors are reproduced or reported during practice; expected validation rules are not explicitly verified product requirements. Severity/priority assume a commercial booking service, not a production release decision.

## API-BUG-001 — Missing firstname returns HTTP 500

- Severity: Medium; Priority: Low (proposed)
- Status: Open for investigation
- Endpoint: POST /booking
- Environment: Restful Booker public API, Postman; macOS
- Preconditions: API available

### Steps
1. Send POST /booking with Content-Type application/json and the body below.
2. Inspect status and body.

```json
{
  "lastname": "QATest",
  "totalprice": 150,
  "depositpaid": true,
  "bookingdates": {
    "checkin": "2027-01-10",
    "checkout": "2027-01-15"
  },
  "additionalneeds": "Breakfast"
}
```

Expected: clear client validation error (e.g. 400); missing firstname identified.
Actual: 500 Internal Server Error; plain-text body "Internal Server Error"; 624 ms, 772 B.
Reproducibility: 3/3 reported. Impact: poor error handling and diagnostics.

## API-BUG-002 — Invalid price accepted and stored as null

- Severity: High; Priority: Medium (proposed)
- Status: Open for investigation
- Endpoint: POST /booking, GET /booking/{id}
- Environment: Restful Booker public API, Postman; macOS

### Steps
1. Send POST /booking with Content-Type application/json and the body below.
2. Copy bookingid from response.
3. GET the returned ID; inspect totalprice.

```json
{
  "firstname": "Rushan",
  "lastname": "QATest",
  "totalprice": "abc",
  "depositpaid": true,
  "bookingdates": {
    "checkin": "2027-01-10",
    "checkout": "2027-01-15"
  },
  "additionalneeds": "Breakfast"
}
```

Expected: client validation error, no booking creation (hypothesis).
Actual: 200 OK; returned price null; subsequent GET confirmed null. 203 ms, 959 B in the recorded run.
Reproducibility: 3/3 for POST, persistence checked once. Impact: invalid price may affect billing and data integrity.

## Additional observations

- Date order: POST accepted checkin 2027-01-15 and checkout 2027-01-10 (200; 671 ms, 961 B); repeat and persistence not confirmed.
- Negative price: POST accepted -1 and echoed it. Price 0 also accepted; allowed price boundaries must be clarified.
- Filtered IDs sometimes disappeared or mismatched; not reproduced on repeat. Concurrent changes are possible, not proven.
