# Test Summary Report

**Project:** Restful Booker API QA practice
**Tester:** Rushan
**Dates:** December 15–16, 2026 (KST)
**Environment:** Public demo API, Postman 12.39.6; macOS version not recorded for this project.

## Scope and methods

Manual CRUD, filtering, authentication, input validation, exploratory boundaries, JavaScript assertions and Collection Runner. Database, load testing, security assessment and comprehensive performance testing excluded.

## Execution

17 manual checklist scenarios (including split boundary values; not the same as lesson count). See [checklist](test-checklist.md) for individual results and qualifications. Two detailed potential defects, plus date/price observations; no confirmed production requirements for validation errors.

| Run | Requests | Passed assertions | Failed assertions |
|---|---:|---:|---:|
| Initial automated subset | 4 | 13 | 0 |
| Full CRUD initial | 8 | 20 | 1 |
| Full CRUD rerun | 8 | 21 | 0 |

Historical full-run failure: 2005 ms vs a self-selected threshold of <2000 ms. Not a confirmed performance defect. The final run was reported successful by the tester. These assertions are not unique manual scenarios.

## Risks and limitations

Shared service data may reset or be modified concurrently; no DB access; exact API validation requirements unverified; response-body checks after PUT/PATCH do not independently prove persistence; invalid-token request needs retest after correcting exported header. No screenshot/video evidence included. Revised export is statically checked only, not live-tested.

## Conclusion

Core CRUD behavior passed the original automated rerun. Data validation observations warrant clarification and investigation before a hypothetical commercial release. This is a training exercise, not an actual production readiness decision.
