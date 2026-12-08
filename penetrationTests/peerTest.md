# JWT Pizza Penetration Test Report

## Participants

- Jose Calderon — self-attacks.
- Partner — pending; no partner identity or test results were provided.

## Self Attacks

### Jose Calderon

The following were tests of the JWT Pizza backend in local Docker test stacks. Cases 1 through 5 have targeted corrections implemented and verified locally. These results are not production tests or production validation.

#### Case 1 — Unauthenticated franchise deletion

| Item | Result |
|---|---|
| Date | Pending exact date — the screenshot/output is held separately by Jose and was not available for inspection. |
| Target | Local Docker test backend: DELETE /api/franchise/:franchiseId |
| Classification | OWASP A01:2025 — Broken Access Control |
| Severity | 2 — provisional. The source and test setup concern deletion of one franchise, its stores, and associated roles; no application-wide outage is demonstrated. Runtime output is not available here. |
| Description | The route calls the franchise deletion operation without authentication or an administrator check. The repository test source, jwt-pizza-service/src/routes/franchiseRouter.test.js, creates a disposable franchise, sends DELETE without a token, expects HTTP 200, and checks that the franchise no longer appears. Jose reports saving the test output and screenshot separately, but the actual output was not provided here, so a passing runtime result is not claimed. |
| Images | Pending — Jose reports the screenshot is stored separately. It is not in this repository; add it under penetrationTests/evidence/ and link it relatively when available. |
| Post-remediation verification | Local Docker run in the fresh jwt-pizza-d12-case1 stack: 6 franchise tests passed; the pagination test was excluded by the targeted name filter, not disabled in source. The regression verified anonymous 401, diner 403 with the franchise retained, and admin 200 with deletion. The original finding description and evidence note are preserved. |
| Corrections | Implemented and verified: require authentication and the admin role before franchise deletion. No further correction is proposed for this case. |

#### Case 2 — Empty password accepted at login

| Item | Result |
|---|---|
| Date | December 7, 2026 — output supplied during this session; no timestamp appears in the output. |
| Target | Local Docker test backend: PUT /api/auth |
| Classification | OWASP A07:2025 — Authentication Failures |
| Severity | 2 — Medium, provisional. The test demonstrated login acceptance for a self-created diner account; it did not test an administrator or production account. |
| Description | In jwt-pizza-service/src/database/database.js, DB.getUser skips the bcrypt comparison when password is empty. Jest compared a wrong-password response with an empty-password response: it expected 404 and received 200 for the empty password. The following assertion checking that no token was returned was not reached; token presence was not established by the test output. |
| Images | Pending — screenshot held separately by Jose; not present in this repository. |
| Post-remediation verification | Local Docker auth test run: 7 tests passed; the Case 5 test was excluded by the targeted name filter, not disabled in source. The empty-password rejection and missing-password validation passed. This is local verification only. |
| Corrections | Implemented and verified: the login route rejects missing credentials, and DB.getUser compares every supplied string password, including an empty string. Internal no-password lookups remain supported. |

#### Case 3 — Client-supplied order price stored

| Item | Result |
|---|---|
| Date | December 7, 2026 — output supplied during this session; no timestamp appears in the output. |
| Target | Local Docker test backend: authenticated POST /api/order; the factory request was mocked. |
| Classification | OWASP A06:2025 — Insecure Design (business logic trusts a client-supplied price). A08:2025 — Software or Data Integrity Failures is also relevant. |
| Severity | 1 — Low, provisional. One disposable local test order stored an altered price; no live transaction or production financial impact was demonstrated. |
| Description | Jest expected the catalog price 0.12345678 but found 0.01 in the saved order. This confirms that the test order stored the client-supplied price. The subsequent assertion about the mocked factory payload was not reached, so that payload's price was not verified by the output. The relevant insertion is in jwt-pizza-service/src/database/database.js. |
| Images | Pending — screenshot held separately by Jose; not present in this repository. |
| Post-remediation verification | Local Docker order-router suite passed all 7 tests. The regression verified catalog title and price in the saved order, API response, and mocked factory payload. This is local verification only. |

#### Case 4 — Invalid franchise pagination returns HTTP 500

| Item | Result |
|---|---|
| Date | December 7, 2026 — output supplied during this session; no timestamp appears in the output. |
| Target | Local Docker test backend: GET /api/franchise with invalid pagination (page=0, limit=not-a-number). |
| Classification | OWASP A10:2025 — Mishandling of Exceptional Conditions for the observed error. A05:2025 — Injection remains a potential concern because pagination values are interpolated into SQL; SQL injection was not demonstrated. |
| Severity | 0 — Unsuccessful/no meaningful impact demonstrated. One malformed request returned HTTP 500; no data access, data change, or sustained service impact was shown. |
| Description | Jest expected HTTP 400 and received HTTP 500. This confirms invalid pagination is not rejected as expected and reaches an error path. It does not prove SQL injection or any broader impact. Relevant code is in jwt-pizza-service/src/routes/franchiseRouter.js and src/database/database.js. |
| Images | Pending — screenshot held separately by Jose; not present in this repository. |
| Post-remediation verification | Local Docker franchise-router suite passed all 8 tests. Invalid pagination returned 400 and valid page/limit/filter parameters returned 200 with the expected franchise. This does not demonstrate or disprove SQL injection and is not production validation. |

#### Case 5 — Duplicate-email registration accepted

| Item | Result |
|---|---|
| Date | December 8, 2026 — output supplied during this session; no timestamp appears in the output. |
| Target | Local Docker test backend: two POST /api/auth registrations using the same test email. |
| Classification | OWASP A07:2025 — Authentication Failures; duplicate identity handling is also an insecure-design concern. |
| Severity | 1 — Low, provisional. The second registration was accepted in the local test. No credential impersonation or production impact was demonstrated. |
| Description | Jest expected the second registration to return 409 and received 200. The test queried the account count before its assertions, but the status assertion failed before the count assertion; the count value was not printed and is not claimed here. The schema in jwt-pizza-service/src/database/dbModel.js does not declare a unique constraint on email. |
| Images | Pending — screenshot held separately by Jose; not present in this repository. |
| Post-remediation verification | The targeted auth and user-router suites passed in a fresh local Docker stack: 27 tests passed. Registration with an uppercased email surrounded by spaces returned 409 after the canonical registration; the stored canonical-email count was 1. Updating a test account to an existing email returned 409 and preserved its original email. The final unfiltered Docker Jest run passed all 7 suites and all 52 tests, including logger and metrics tests. These are local results only. |
| Corrections | Implemented and verified locally: registration and profile updates trim and lowercase email addresses, reject duplicate canonical addresses with HTTP 409, and translate database duplicate-key errors to HTTP 409. Login and franchise-admin lookup accept legacy email casing/spacing without rewriting stored account rows. A unique email key is included for newly created schemas. Existing production databases are not migrated by CREATE TABLE IF NOT EXISTS; no existing account is automatically changed or removed. Before production use, audit existing duplicates and manually reconcile any collisions, then apply a reviewed unique-index migration. Until that index is applied, simultaneous requests can still race against the application-level duplicate check. No production migration or validation was performed. |

#### Case 5 — Existing database migration plan (not executed)

This procedure is for a DBA to review and run later. It does not automatically alter or remove accounts. Test it first on a recent production backup restored to an isolated staging database.

1. Back up the production database and verify the restore. Inspect the existing table definition and indexes with `SHOW CREATE TABLE user;` and `SHOW INDEX FROM user;`. Confirm whether `user_email_unique` already exists and note the email column collation.
2. Run this read-only duplicate audit with authorized access. It groups by normalized email and reports account IDs for manual review:

   ```sql
   SELECT LOWER(TRIM(email)) AS canonical_email,
          COUNT(*) AS account_count,
          GROUP_CONCAT(id ORDER BY id) AS user_ids
   FROM user
   GROUP BY LOWER(TRIM(email))
   HAVING COUNT(*) > 1;
   ```

3. If any groups are returned, stop and have the account owners/operator decide how to reconcile each collision. Do not delete, merge, rename, or otherwise modify accounts automatically. Repeat the audit until it returns no rows.
4. During a planned maintenance window, pause registration and profile email changes so requests cannot race with the schema change. On staging first, then production after review, add the unique index only if it is absent:

   ```sql
   ALTER TABLE user ADD UNIQUE KEY user_email_unique (email);
   ```

5. Verify with `SHOW INDEX FROM user;` and rerun the duplicate audit. Confirm representative existing accounts still have their original IDs and stored email values, and that login works. Then deploy the application correction and resume writes.

The application uses `CREATE TABLE IF NOT EXISTS`, so it will not apply this index to an existing database. The duplicate pre-check handles ordinary sequential requests; the unique index is required to prevent concurrent duplicate inserts. No audit, account change, index migration, deployment, or production validation has been performed.
### Partner

Pending — partner self-attacks and evidence have not been provided.

## Peer Attacks

### Jose Calderon on Partner

Pending — no peer target, authorization, or results provided.

### Partner on Jose Calderon

Pending — no peer test or results provided.

## Combined Summary of Learnings

Pending until both participants complete their work.

## Evidence and Scope Notes

- The test outputs supplied here show: Case 2, empty-password login returned HTTP 200 while the comparison expected 404; Case 3, the saved price was 0.01 rather than 0.12345678; Case 4, invalid pagination returned HTTP 500 rather than 400; Case 5, duplicate-email registration returned HTTP 200 rather than 409.
- Post-remediation targeted local Docker results: Case 1 franchise tests passed (6); Case 2 auth tests passed (7); Case 3 order-router tests passed (7); Case 4 franchise-router tests passed (8), including invalid pagination returning 400 and valid pagination returning 200; Case 5 auth and user-router suites passed (27), including canonicalized duplicate registration and duplicate-email update checks. Earlier skipped test rows were filtered out by targeted test-name selections; no test is disabled in source. The final unfiltered Docker Jest run passed all 7 suites and 52 tests. These local results do not replace or alter the original findings.
- Case 1 output and all screenshots are reported by Jose as saved separately, but are not present in the frontend repository. Add the screenshots under penetrationTests/evidence/ and replace the pending entries with relative Markdown links before submission.
- In the original Case 2 finding output, the no-token assertion was not reached; the post-remediation local test later passed it. In the original Case 3 output, the factory-payload assertion was not reached; the post-remediation local test passed the mocked-factory catalog-value assertion. The Case 5 account-count assertion remains unshown.
- Case 4 remains classified as an observed HTTP 500 for invalid pagination with a potential, unproven A05 injection concern. The post-remediation 400/200 results show validation behavior only; no SQL injection result is claimed.
- Investigation of the earlier logger.test.js failure showed a test-harness configuration mismatch, not an application regression: Dockerfile.test copied config.production.js, whose component label differs from the development label asserted by the test. Dockerfile.test now uses a test-only configuration; the logger test passes without changing its expectation. Its network down messages come from the test mock that deliberately rejects fetch and verifies error handling. The final unfiltered isolated Docker run passed 7 suites and 52 tests. The new metrics test verifies request tracking, counter increments, duration sums/counts, and OTLP payload export through mocked fetch. No live Grafana logging or metrics endpoint was contacted, so external service delivery remains unverified. No production validation is claimed.
- Cases 1 through 5 have implemented corrections verified by targeted local Docker tests; the final unfiltered suite passed 7 suites and 52 tests. For Case 5, the unique key is only part of fresh-schema creation: existing production schemas are unchanged, existing accounts are not automatically modified, and the manual audit/reconciliation/index plan below remains necessary to close concurrency races. Logging and metrics code paths passed local tests with mocked network calls; delivery to live external services has not been verified. No production validation is claimed. The course-specific severity scale is used; scores remain provisional where demonstrated local impact does not map exactly to a rubric category.





