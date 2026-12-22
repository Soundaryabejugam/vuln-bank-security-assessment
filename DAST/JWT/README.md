
# JWT Security Assessment

## 1. Vulnerability Summary
Multiple JWT implementation and validation weaknesses were identified during security testing of the Vuln Bank application. The findings include improper token validation, claim manipulation, token exposure through URL parameters, and privilege escalation.

## 2. Findings

### 2.1 JWT Accepted in URL Query Parameters

**Finding:** The application accepted JWT tokens through URL query parameters while accessing the dashboard.

**Security Impact:** Tokens in URLs may be exposed through browser history, server logs, proxy logs, and referrer information.

**Evidence:**

![JWT Query Parameter](jwt-query-parameter.png)

### 2.2 Missing JWT Validation

**Finding:** The transactions endpoint returned transaction information even after removing the JWT token from the request. The endpoint did not properly enforce authentication.

**Security Impact:** Unauthenticated users may access transaction information. Account-level authorization must also be enforced.

**Evidence:**

![Missing JWT Validation](jwt-missing-validation.png)

### 2.3 JWT Claim Manipulation

**Finding:** The `is_admin` claim was modified from `false` to `true`. Testing demonstrated that a modified token could be accepted by the application. The testing also identified exposure of the JWT signing secret.

**Security Impact:** An attacker who can forge a valid token may obtain unauthorized administrative privileges.

**Evidence:**

![JWT Claim Manipulation](jwt-claim-manipulation.png)

![JWT Token Claim Manipulation](jwt-token-claim-manipulation.png)

### 2.4 Vertical Privilege Escalation

**Finding:** A normal user's modified JWT was accepted when accessing functionality intended for privileged users.

**Security Impact:** Normal users may gain access to administrative functionality without the required authorization.

**Evidence:**

![Vertical Privilege Escalation](jwt-vertical-privilege-escalation-case.png)

![Privilege Escalation Normal Case](jwt-privilege-escalation-normal-case.png)

### 2.5 Unauthorized Access to Secure Admin API

**Affected Endpoint:** `/sup3r_s3cr3t_admin`

**Finding:** A normal user's modified JWT with the `is_admin=true` claim was used to access the secure admin API.

**Security Impact:** Unauthorized users may access restricted administrative functionality.

**Evidence:**

![Normal User Access](jwt-secure-api-normal-user-access.png)

![Modified Normal User Token](jwt-secure-api-modified-normal-user-token1.png)

### 2.6 Loan Approval Authorization Bypass

**Affected Endpoint:** `/admin/approve_loan/{loan_id}`

**Finding:** A modified normal-user JWT was accepted when accessing the loan approval functionality. Testing also identified an accessible loan ID through sequential ID testing.

**Security Impact:** Unauthorized users may perform administrative loan approval actions.

**Evidence:**

![Modified Token Loan Testing](<jwt-secure-api-modified-normal-user-token2(loan id bruteforce).png>)

![Loan Approval Access](<jwt-secure-api-modified-normal-user-token3(accessable).png>)

## 3. Security Impact

- Authentication and authorization bypass.
- Unauthorized access to administrative APIs.
- Potential vertical privilege escalation.
- Exposure of sensitive transaction information.
- Unauthorized access to privileged business operations.

## 4. Recommendations

- Validate JWT signatures on every authenticated request.
- Use strong, securely stored signing keys and rotate exposed keys.
- Enforce an explicit algorithm allowlist and reject unsigned tokens.
- Validate token expiration, issuer, audience, and other required claims.
- Never trust client-controlled role or privilege claims without server-side verification.
- Implement role-based authorization on administrative endpoints.
- Avoid transmitting JWTs through URL query parameters.
- Enforce authentication and account-level authorization on transaction endpoints.
