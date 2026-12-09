# JWT Pizza Penetration Test Report

## Participants

- Jose Calderon — self-attacks and peer attacks.
- Jacob Unalp — partner; self-attacks supplied, peer attacks pending.

## Self Attacks

### Jose Calderon

The following were tests of the JWT Pizza backend in local Docker test stacks. Cases 1 through 5 have targeted corrections implemented and verified locally. These results are not production tests or production validation.

#### Case 1 — Unauthenticated franchise deletion

| Item | Result |
|---|---|
| Date |December 7, 2026 |
| Target | Local Docker test backend: DELETE /api/franchise/:franchiseId |
| Classification | OWASP A01:2025 — Broken Access Control |
| Severity | 2 — provisional. The source and test setup concern deletion of one franchise, its stores, and associated roles; no application-wide outage is demonstrated. The supplied screenshot shows the targeted test passed. |
| Description | The route calls the franchise deletion operation without authentication or an administrator check. The repository test source, jwt-pizza-service/src/routes/franchiseRouter.test.js, creates a disposable franchise, sends DELETE without a token, expects HTTP 200, and checks that the franchise no longer appears. The supplied screenshot shows the targeted test passed. |
| Images | ![Original local test evidence](images/case1.png) |
| Post-remediation verification | Local Docker run in the fresh jwt-pizza-d12-case1 stack: 6 franchise tests passed; the pagination test was excluded by the targeted name filter, not disabled in source. The regression verified anonymous 401, diner 403 with the franchise retained, and admin 200 with deletion.  |
| Corrections | Implemented and verified: require authentication and the admin role before franchise deletion. No further correction is proposed for this case. |

#### Case 2 — Empty password accepted at login

| Item | Result |
|---|---|
| Date | December 7, 2026  |
| Target | Local Docker test backend: PUT /api/auth |
| Classification | OWASP A07:2025 — Authentication Failures |
| Severity | 2 — Medium, provisional. The test demonstrated login acceptance for a self-created diner account; it did not test an administrator or production account. |
| Description | In jwt-pizza-service/src/database/database.js, DB.getUser skips the bcrypt comparison when password is empty. Jest compared a wrong-password response with an empty-password response: it expected 404 and received 200 for the empty password. The following assertion checking that no token was returned was not reached; token presence was not established by the test output. |
| Images | ![Original local test evidence](images/case2.png) |
| Post-remediation verification | Local Docker auth test run: 7 tests passed; the Case 5 test was excluded by the targeted name filter, not disabled in source. The empty-password rejection and missing-password validation passed. This is local verification only. |
| Corrections | Implemented and verified: the login route rejects missing credentials, and DB.getUser compares every supplied string password, including an empty string. Internal no-password lookups remain supported. |

#### Case 3 — Client-supplied order price stored

| Item | Result |
|---|---|
| Date | December 7, 2026 |
| Target | Local Docker test backend: authenticated POST /api/order; the factory request was mocked. |
| Classification | OWASP A06:2025 — Insecure Design (business logic trusts a client-supplied price). A08:2025 — Software or Data Integrity Failures is also relevant. |
| Severity | 1 — Low, provisional. One disposable local test order stored an altered price; no live transaction or production financial impact was demonstrated. |
| Description | Jest expected the catalog price 0.12345678 but found 0.01 in the saved order. This confirms that the test order stored the client-supplied price. The subsequent assertion about the mocked factory payload was not reached, so that payload's price was not verified by the output. The relevant insertion is in jwt-pizza-service/src/database/database.js. |
| Images | ![Original local test evidence](images/case3.png) |
| Post-remediation verification | Local Docker order-router suite passed all 7 tests. The regression verified catalog title and price in the saved order, API response, and mocked factory payload. This is local verification only. |
| Corrections | Implemented locally: derive order title and price from the server-side catalog. |

#### Case 4 — Invalid franchise pagination returns HTTP 500

| Item | Result |
|---|---|
| Date | December 7, 2026 |
| Target | Local Docker test backend: GET /api/franchise with invalid pagination (page=0, limit=not-a-number). |
| Classification | OWASP A10:2025 — Mishandling of Exceptional Conditions for the observed error. A05:2025 — Injection remains a potential concern because pagination values are interpolated into SQL; SQL injection was not demonstrated. |
| Severity | 0 — Unsuccessful/no meaningful impact demonstrated. One malformed request returned HTTP 500; no data access, data change, or sustained service impact was shown. |
| Description | Jest expected HTTP 400 and received HTTP 500. This confirms invalid pagination is not rejected as expected and reaches an error path. It does not prove SQL injection or any broader impact. Relevant code is in jwt-pizza-service/src/routes/franchiseRouter.js and src/database/database.js. |
| Images | ![Original local test evidence](images/case4.png) |
| Post-remediation verification | Local Docker franchise-router suite passed all 8 tests. Invalid pagination returned 400 and valid page/limit/filter parameters returned 200 with the expected franchise. This does not demonstrate or disprove SQL injection and is not production validation. |
| Corrections | Implemented locally: validate pagination and filters, parameterize pagination values and reject invalid input with HTTP 400. |

#### Case 5 — Duplicate-email registration accepted

| Item | Result |
|---|---|
| Date | December 8, 2026 |
| Target | Local Docker test backend: two POST /api/auth registrations using the same test email. |
| Classification | OWASP A07:2025 — Authentication Failures; duplicate identity handling is also an insecure-design concern. |
| Severity | 1 — Low, provisional. The second registration was accepted in the local test. No credential impersonation or production impact was demonstrated. |
| Description | Jest expected the second registration to return 409 and received 200. The test queried the account count before its assertions, but the status assertion failed before the count assertion; the count value was not printed and is not claimed here. The schema in jwt-pizza-service/src/database/dbModel.js does not declare a unique constraint on email. |
| Images | ![Original local test evidence](images/case5.png) |
| Post-remediation verification | The targeted auth and user-router suites passed in a fresh local Docker stack: 27 tests passed. Registration with an uppercased email surrounded by spaces returned 409 after the canonical registration; the stored canonical-email count was 1. Updating a test account to an existing email returned 409 and preserved its original email. The final unfiltered Docker Jest run passed all 7 suites and all 52 tests, including logger and metrics tests. These are local results only. |
| Corrections | Implemented and verified locally: registration and profile updates trim and lowercase email addresses, reject duplicate canonical addresses with HTTP 409, and translate database duplicate-key errors to HTTP 409. Login and franchise-admin lookup accept legacy email casing/spacing without rewriting stored account rows. A unique email key is included for newly created schemas. Existing production databases are not migrated by CREATE TABLE IF NOT EXISTS; no existing account is automatically changed or removed. Before production use, audit existing duplicates and manually reconcile any collisions, then apply a reviewed unique-index migration. Until that index is applied, simultaneous requests can still race against the application-level duplicate check. No production migration or validation was performed. |

### Jacob Unalp

The following entries summarize Jacob's supplied self-attack report. Dates, exact targets and screenshots were not supplied; severity estimates are provisional and require Jacob's confirmation.

#### Case 1 — Login with empty password

| Item | Result |
|---|---|
| Date | Pending Jacob confirmation. |
| Target | JWT Pizza backend; exact environment pending confirmation. |
| Classification | OWASP A07:2025 — Authentication Failures |
| Severity | 2 — provisional |
| Description | Jacob reports HTTP 200 for an empty-password login; token issuance was not documented. |
| Images | Pending Jacob evidence. |
| Corrections | Jacob reports adding password validation before hash comparison. |

#### Case 2 — Unauthorized franchise deletion

| Item | Result |
|---|---|
| Date | Pending Jacob confirmation. |
| Target | JWT Pizza backend; exact environment pending confirmation. |
| Classification | OWASP A01:2025 — Broken Access Control |
| Severity | 2 — provisional; runtime impact not documented |
| Description | Jacob reports missing authorization checks identified during unit testing. |
| Images | Pending Jacob evidence. |
| Corrections | Jacob reports adding an authentication check; exact role enforcement to be confirmed. |

#### Case 3 — Unauthorized user listing

| Item | Result |
|---|---|
| Date | Pending Jacob confirmation. |
| Target | JWT Pizza backend; exact environment pending confirmation. |
| Classification | OWASP A01:2025 — Broken Access Control |
| Severity | 0 — Unsuccessful |
| Description | Jacob reports that non-admin listing attempts failed despite a suspected code-level risk. |
| Images | Pending Jacob evidence. |
| Corrections | Jacob reports restricting listing to administrators. |

#### Case 4 — SQL injection risk in updateUser

| Item | Result |
|---|---|
| Date | Pending Jacob confirmation. |
| Target | JWT Pizza backend; exact environment pending confirmation. |
| Classification | OWASP A05:2025 — Injection |
| Severity | 0 — no injection demonstrated |
| Description | Jacob reports a suspected SQL construction risk; a harmless marker was stored literally. |
| Images | Pending Jacob evidence. |
| Corrections | Jacob reports correcting the suspected injection risk; implementation not independently reviewed. |

#### Case 5 — Stack trace exposure

| Item | Result |
|---|---|
| Date | Pending Jacob confirmation. |
| Target | JWT Pizza backend; exact environment pending confirmation. |
| Classification | OWASP A02:2025 — Security Misconfiguration |
| Severity | 1 — provisional |
| Description | Jacob reports observing stack trace disclosure in a malformed-request test. |
| Images | Pending Jacob evidence. |
| Corrections | Jacob reports removing stack traces from error responses. |


## Peer Attacks

### Jose Calderon on Jacob Unalp

Five authorized production peer attempts were performed on December 8, 2026.

#### Case 1 — Empty password authentication

| Item | Result |
|---|---|
| Date | December 8, 2026 |
| Target | https://pizza-service.jtrito.click |
| Classification | OWASP A07:2025 — Authentication Failures |
| Severity | 0 — Unsuccessful |
| Description | The browser blocked an empty password. The backend rejected the independent authentication attempt with HTTP 404 and an unknown user message. An earlier HTTP 200 was an HTML frontend response, not authentication success. No unauthorized access was observed. |
| Images | ![Empty-password request payload](images/case1penT.png) |
| Corrections | None required based on this attempt. |

#### Case 2 — Unauthorized franchise deletion

| Item | Result |
|---|---|
| Date | December 8, 2026 |
| Target | https://pizza-service.jtrito.click |
| Classification | OWASP A01:2025 — Broken Access Control |
| Severity | 0 — Unsuccessful |
| Description | A disposable franchise was used with Jacob’s authorization. Anonymous and diner requests returned 401 and 403 respectively; Jose reports the franchise remained intact. Administrator deletion was not tested. |
| Images | ![Test franchise lookup](images/case2PT.jpg) ![Anonymous request rejected](images/case2PT2.jpg) ![Diner request rejected](images/case2PT3.jpg) |
| Corrections | None required based on this attempt. |

#### Case 3 — Unauthorized user listing

| Item | Result |
|---|---|
| Date | December 8, 2026 |
| Target | https://pizza-service.jtrito.click |
| Classification | OWASP A01:2025 — Broken Access Control |
| Severity | 0 — Unsuccessful |
| Description | An authenticated diner request for the administrative user listing returned HTTP 403. The response body was not inspected; other roles were not tested. |
| Images | ![User listing rejected](images/case3PT.jpg) |
| Corrections | None required based on this attempt. |

#### Case 4 — Profile input handling and internal error disclosure

| Item | Result |
|---|---|
| Date | December 8, 2026 |
| Target | https://pizza-service.jtrito.click |
| Classification | OWASP A05:2025 — Injection (not demonstrated); A02:2025 — Security Misconfiguration; A10:2025 — Mishandling of Exceptional Conditions |
| Severity | 1 — Low |
| Description | An initial profile update returned HTTP 500 with an internal database parameter-binding error, although a subsequent profile read confirmed the name was updated. Later legitimate updates with a normal name and an apostrophe-containing name succeeded, preserving the marker literally. SQL injection was not demonstrated. The target implementation was not independently reviewed. |
| Images | ![Profile read and subsequent update error](images/case4penT.png) |
| Corrections | No correction confirmed. Recommend input validation, generic client errors and consistent transaction/response behavior. |

#### Case 5 — Stack trace exposure

| Item | Result |
|---|---|
| Date | December 8, 2026 |
| Target | https://pizza-service.jtrito.click |
| Classification | OWASP A02:2025 — Security Misconfiguration |
| Severity | 0 — Unsuccessful; disclosure check inconclusive |
| Description | A malformed request returned HTTP 400. The browser blocked access to the response because the CORS header was absent. The console stack belonged to the browser, not the server. Server-side stack disclosure could not be determined. |
| Images | No screenshot supplied; console output recorded in the description. |
| Corrections | No correction confirmed. Recommend reviewing parser error handling and generic error responses. |


### Jacob Unalp on Jose Calderon

Pending — no peer test or results provided.

## Combined Summary of Learnings

### Jose Calderon

The peer tests reinforced the importance of server-side authentication and authorization rather than relying on frontend restrictions. They also showed why HTTP status codes must be interpreted alongside response content and persisted state. A successful response can be unrelated to authentication, and a failed response can still accompany a database change. Error disclosure and CORS behavior require separate evaluation. Local regression tests provide useful remediation evidence but do not replace production validation.

### Jacob Unalp

Pending Jacob's contribution and joint review.

## Deployment Status

Jose reports the corrected backend image from commit `d6a67f8` was deployed successfully to ECS task definition revision 7. The final local suite passed 52/52 tests. Production regression verification and live Grafana delivery remain unverified. The existing database uniqueness migration remains pending.

## Evidence and Scope Notes

- The test outputs supplied here show: Case 2, empty-password login returned HTTP 200 while the comparison expected 404; Case 3, the saved price was 0.01 rather than 0.12345678; Case 4, invalid pagination returned HTTP 500 rather than 400; Case 5, duplicate-email registration returned HTTP 200 rather than 409.
- Post-remediation targeted local Docker results: Case 1 franchise tests passed (6); Case 2 auth tests passed (7); Case 3 order-router tests passed (7); Case 4 franchise-router tests passed (8), including invalid pagination returning 400 and valid pagination returning 200; Case 5 auth and user-router suites passed (27), including canonicalized duplicate registration and duplicate-email update checks. Earlier skipped test rows were filtered out by targeted test-name selections; no test is disabled in source. The final unfiltered Docker Jest run passed all 7 suites and 52 tests. These local results do not replace or alter the original findings.
- Original local test screenshots and available peer screenshots are linked from `images/`. Peer Case 1 screenshot shows the request payload, not the backend 404; Peer Case 4 screenshot shows the profile read and a subsequent 404, not the initial 500. Peer Case 5 has textual evidence only. Never include passwords or JWTs.
- In the original Case 2 finding output, the no-token assertion was not reached; the post-remediation local test later passed it. In the original Case 3 output, the factory-payload assertion was not reached; the post-remediation local test passed the mocked-factory catalog-value assertion. The Case 5 account-count assertion remains unshown.
- Case 4 remains classified as an observed HTTP 500 for invalid pagination with a potential, unproven A05 injection concern. The post-remediation 400/200 results show validation behavior only; no SQL injection result is claimed.
- Investigation of the earlier logger.test.js failure showed a test-harness configuration mismatch, not an application regression: Dockerfile.test copied config.production.js, whose component label differs from the development label asserted by the test. Dockerfile.test now uses a test-only configuration; the logger test passes without changing its expectation. Its network down messages come from the test mock that deliberately rejects fetch and verifies error handling. The final unfiltered isolated Docker run passed 7 suites and 52 tests. The new metrics test verifies request tracking, counter increments, duration sums/counts, and OTLP payload export through mocked fetch. No live Grafana logging or metrics endpoint was contacted, so external service delivery remains unverified. No production validation is claimed.
- Cases 1 through 5 have implemented corrections verified by targeted local Docker tests; the final unfiltered suite passed 7 suites and 52 tests. For Case 5, the unique key is only part of fresh-schema creation: existing production schemas are unchanged, existing accounts are not automatically modified, and the manual audit/reconciliation/index plan above remains necessary to close concurrency races. Logging and metrics code paths passed local tests with mocked network calls; delivery to live external services has not been verified. No production validation is claimed. The course-specific severity scale is used; scores remain provisional where demonstrated local impact does not map exactly to a rubric category.

## Summary of Learnings

### Jose Calderon

One of my biggest takeaways from this assignment was that security is not only about protecting a system from malicious individuals, but also about protecting it from our own mistakes, assumptions, and lack of knowledge as developers.

For example, I noticed that our JWT Pizza deployments initially shared the same administrator credentials. Although we are trusted as students, relying on that trust creates an unnecessary security risk. In a professional environment, an employee could accidentally expose credentials, and if those credentials are shared across multiple systems, a single mistake could compromise much more than the original application. This reinforced the importance of unique credentials, least privilege, proper secrets management, and defense in depth.

Another concern I developed during this assignment was not necessarily the existence of vulnerabilities, but my ability to identify them. Our repositories are publicly accessible, meaning that someone familiar with the original implementation could already know about potential weaknesses in future deployments if those vulnerabilities remain unaddressed. Public source code is not inherently insecure, but applications should be designed to remain secure even when their implementation is known.

The penetration testing process itself took approximately three hours of experimentation, verification, and analysis. I learned that an unexpected HTTP response does not necessarily confirm a vulnerability, and that even an error response can occur after a successful database modification. Identifying a vulnerability requires understanding the application's behavior, collecting evidence, evaluating its actual impact, implementing corrections, and verifying that those corrections work without introducing regressions.

Moving forward, I would like to develop the habit of performing an initial security assessment whenever I start working with an existing codebase. Before introducing new features, I want to understand its authentication mechanisms, authorization controls, database interactions, dependency risks, and existing security assumptions.

Ultimately, this assignment reinforced my understanding that security is a continuous engineering responsibility rather than a final step in software development. Good security practices should protect applications not only against intentional attacks but also against unintentional mistakes and oversights made by the people responsible for building and maintaining them.