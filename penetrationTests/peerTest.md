# Penetration Testing

## Participants
Jacob Unalp
Jose Calderon

## Jacob Unalp

### Self Attacks

#### Attack 1: Login with Empty Password

Date: December 8, 2026
Target: pizza.jtrito.click
Classification: Identification and Authentication Failure
Severity: 2
Description: Sniper Attack attempting to login a user with an empty password, response status was 200. 

Image: Not present, fix implemented before image could be captured

Correction: The fix replaces the line with  `if (!user || !password || !(await bcrypt.compare(password, user.password))) {`.

#### Attack 2: Any Authenticated User can delete a franchise
Date: December 8, 2026
Target: pizza.jtrito.click
Classification: Broken Access Control
Severity: 1
Description: Intruder attack using test account, response was 200.

Image: Not present, fix implemented before image could be captured

Correction: Added an authentication check before being able to delete a franchise.

#### Attack 3: Any Authenticated User can list all users
Date: December 8, 2026
Target: pizza.jtrito.click
Classification: Broken Access Control
Severity: 0
Description: Intruder attack using test account, response was 404: unauthorized.

Correction: Updated code anyway to allow only admins to get a list of users.

#### Attack 4: SQL Injection risk in updateUser
Date: December 8, 2026
Target: pizza.jtrito.click
Classification: Injection
Severity: 1
Description: Injection of harmless marker in name field, marker present in plain text.

Image: Not present, fix implemented before image could be captured

Correction: Force inputs to use SQL ? placeholders.


#### Attack 5: Stack Trace exposed when an invalid response is received
Date: December 8, 2026
Target: pizza.jtrito.click
Classification: Security Misconfiguration
Severity: 1
Description: Malformed login request, returned stack trace 

Image: Not present, fix implemented before image could be captured

Correction: Removed stack trace reporting from error message

### Peer Attacks

#### Attack 1: Login with Empty Password
Date: December 8, 2026
Target: pizza-service.jmcr94.click
Classification: Identification and Authentication Failure
Severity: 0
Description:  Sniper Attack attempting to login a user with an empty password, response status was 403. Issue not present.

#### Attack 2: Any Authenticated User can delete a franchise
Date: December 8, 2026
Target: pizza-service.jmcr94.click
Classification: Broken Access Control
Severity: 0
Description: Using test account, attempted to login and call delete franchise endpoint, response was 403. Issue not present.

#### Attack 3: Unauthorized User Listing
Date: December 9, 2026
Target: pizza-service.jmcr94.click
Classification: Broken Access Control
Severity: 0
Description: Attack unsuccessful due to lack of knowledge of API endpoint and inability to verify using Admin account. Vulnerability may or may not exist, unable to verify. Strongly recommended to review code and verify problem with self attack or manual code review.

#### Attack 4: Stack Trace Exposed due to malformed request
Date: December 9, 2026 
Target: pizza-service.jmcr94.click
Classification: Security Misconfiguration
Severity: 0
Description: Attack unsucessful, stack trace is properly hidden upon receiving a malformed login request. Service correctly returns HTTP 400 status code and does not include stack trace in response.

#### Attack 5: SQL Injection Risk in Update User
Date: December 9, 2026
Target: pizza.jmcr94.click
Classification: Injection Risk
Severity: 0
Description: Attack unsucessful, attempted to delete Pizza database by using ; DROP pizza; -- as a username when updating user. Issue may still be present, database name might just be wrong. Recommend reviewing code with self attack later.

## Jose Calderon

### Self Attacks

The following were tests of the JWT Pizza backend in local Docker test stacks. Cases 1 through 5 have targeted corrections implemented and verified locally. These results are not production tests or production validation.

#### Attack 1 — Unauthenticated franchise deletion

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

#### Attack 2 — Empty password accepted at login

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

#### Attack 3 — Client-supplied order price stored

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

#### Attack 4 — Invalid franchise pagination returns HTTP 500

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

#### Attack 5 — Duplicate-email registration accepted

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

### Peer Attacks

Five authorized production peer attempts were performed on December 8, 2026.

#### Attack 1 — Empty password authentication

| Item | Result |
|---|---|
| Date | December 8, 2026 |
| Target | https://pizza-service.jtrito.click |
| Classification | OWASP A07:2025 — Authentication Failures |
| Severity | 0 — Unsuccessful |
| Description | The browser blocked an empty password. The backend rejected the independent authentication attempt with HTTP 404 and an unknown user message. An earlier HTTP 200 was an HTML frontend response, not authentication success. No unauthorized access was observed. |
| Images | ![Empty-password request payload](images/case1penT.png) |
| Corrections | None required based on this attempt. |

#### Attack 2 — Unauthorized franchise deletion

| Item | Result |
|---|---|
| Date | December 8, 2026 |
| Target | https://pizza-service.jtrito.click |
| Classification | OWASP A01:2025 — Broken Access Control |
| Severity | 0 — Unsuccessful |
| Description | A disposable franchise was used with Jacob’s authorization. Anonymous and diner requests returned 401 and 403 respectively; Jose reports the franchise remained intact. Administrator deletion was not tested. |
| Images | ![Test franchise lookup](images/case2PT.jpg) ![Anonymous request rejected](images/case2PT2.jpg) ![Diner request rejected](images/case2PT3.jpg) |
| Corrections | None required based on this attempt. |

#### Attack 3 — Unauthorized user listing

| Item | Result |
|---|---|
| Date | December 8, 2026 |
| Target | https://pizza-service.jtrito.click |
| Classification | OWASP A01:2025 — Broken Access Control |
| Severity | 0 — Unsuccessful |
| Description | An authenticated diner request for the administrative user listing returned HTTP 403. The response body was not inspected; other roles were not tested. |
| Images | ![User listing rejected](images/case3PT.jpg) |
| Corrections | None required based on this attempt. |

#### Attack 4 — Profile input handling and internal error disclosure

| Item | Result |
|---|---|
| Date | December 8, 2026 |
| Target | https://pizza-service.jtrito.click |
| Classification | OWASP A05:2025 — Injection (not demonstrated); A02:2025 — Security Misconfiguration; A10:2025 — Mishandling of Exceptional Conditions |
| Severity | 1 — Low |
| Description | An initial profile update returned HTTP 500 with an internal database parameter-binding error, although a subsequent profile read confirmed the name was updated. Later legitimate updates with a normal name and an apostrophe-containing name succeeded, preserving the marker literally. SQL injection was not demonstrated. The target implementation was not independently reviewed. |
| Images | ![Profile read and subsequent update error](images/case4penT.png) |
| Corrections | No correction confirmed. Recommend input validation, generic client errors and consistent transaction/response behavior. |

#### Attack 5 — Stack trace exposure

| Item | Result |
|---|---|
| Date | December 8, 2026 |
| Target | https://pizza-service.jtrito.click |
| Classification | OWASP A02:2025 — Security Misconfiguration |
| Severity | 0 — Unsuccessful; disclosure check inconclusive |
| Description | A malformed request returned HTTP 400. The browser blocked access to the response because the CORS header was absent. The console stack belonged to the browser, not the server. Server-side stack disclosure could not be determined. |
| Images | No screenshot supplied; console output recorded in the description. |
| Corrections | No correction confirmed. Recommend reviewing parser error handling and generic error responses. |

## Combined Summary of Learnings

### Jose Calderon

One of my biggest takeaways from this assignment was that security is not only about protecting a system from malicious individuals, but also about protecting it from our own mistakes, assumptions, and lack of knowledge as developers.

For example, I noticed that our JWT Pizza deployments initially shared the same administrator credentials. Although we are trusted as students, relying on that trust creates an unnecessary security risk. In a professional environment, an employee could accidentally expose credentials, and if those credentials are shared across multiple systems, a single mistake could compromise much more than the original application. This reinforced the importance of unique credentials, least privilege, proper secrets management, and defense in depth.

Another concern I developed during this assignment was not necessarily the existence of vulnerabilities, but my ability to identify them. Our repositories are publicly accessible, meaning that someone familiar with the original implementation could already know about potential weaknesses in future deployments if those vulnerabilities remain unaddressed. Public source code is not inherently insecure, but applications should be designed to remain secure even when their implementation is known.

The penetration testing process itself took approximately three hours of experimentation, verification, and analysis. I learned that an unexpected HTTP response does not necessarily confirm a vulnerability, and that even an error response can occur after a successful database modification. Identifying a vulnerability requires understanding the application's behavior, collecting evidence, evaluating its actual impact, implementing corrections, and verifying that those corrections work without introducing regressions.

Moving forward, I would like to develop the habit of performing an initial security assessment whenever I start working with an existing codebase. Before introducing new features, I want to understand its authentication mechanisms, authorization controls, database interactions, dependency risks, and existing security assumptions.

Ultimately, this assignment reinforced my understanding that security is a continuous engineering responsibility rather than a final step in software development. Good security practices should protect applications not only against intentional attacks but also against unintentional mistakes and oversights made by the people responsible for building and maintaining them. 

### Jacob Unalp

This deliverable really opened my eyes to just how easy it is to accidentally introduce security vulnerabilities into programs without knowledge. A lot of seemingly innocent lines of code had pretty severe security vulnerabilities, as well as oversights that might have been catastrophic if discovered by malicious actors. Patching these oversights wasn't difficult, but it is critical that such oversights are caught and patched before deploying to production, otherwise major damage can occur to customers as well as the product. Internal penetration testing is necessary to avoid these losses.