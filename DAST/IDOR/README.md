
# 🔓 IDOR – Insecure Direct Object Reference

## 1. Vulnerability Summary

An Insecure Direct Object Reference (IDOR) vulnerability was identified in the account transaction lookup functionality. The application relies on the account number supplied in the URL without properly validating authentication and account ownership.

## 2. Findings

### 2.1 Unauthorized Access to Another User's Transactions

**Finding:** While logged in as Soundarya, the application allowed access to another user's transaction details by changing the account number in the URL. The server did not properly verify whether the requested account belonged to the authenticated user.

**Security Impact:** An attacker may access sensitive financial transaction details belonging to other users by modifying account identifiers.

**Evidence:**

![IDOR - Access to Another User's Transactions](idor-account-transaction-access.png)

### 2.2 Missing Authentication Validation

**Finding:** The transaction lookup endpoint continued returning account transaction details even after the authentication token/cookie was removed from the request. The server did not properly enforce authentication before processing the request.

**Security Impact:** Unauthenticated users may access sensitive transaction information.

**Evidence:**

![IDOR - Access Without Authentication](idor-without-authentication.png)

### 2.3 Acceptance of Undefined Account Numbers

**Finding:** The application also accepted undefined or invalid account numbers during transaction lookup instead of properly validating the supplied account identifier.

**Security Impact:** Improper account identifier validation may lead to unexpected application behavior and could expose additional weaknesses in account lookup and access-control logic.

**Evidence:**

![IDOR - Undefined Account Number](idor-undefined-account-number.png)

## 3. Overall Security Impact

- Unauthorized access to other users' financial transaction details.
- Access to protected transaction functionality without authentication.
- Insufficient validation of account identifiers.
- Potential exposure of sensitive banking information.

## 4. Recommendations

- Enforce authentication on all protected transaction endpoints.
- Implement server-side Object-Level Authorization (BOLA) checks.
- Verify that the authenticated user owns or is authorized to access the requested account.
- Never rely solely on account numbers supplied by the client.
- Validate account identifiers and reject invalid or undefined values.
- Return appropriate HTTP status codes when authentication or authorization fails.

## 5. OWASP Mapping

- **OWASP Top 10 (2021):** A01 – Broken Access Control.
- **OWASP API Security Top 10:** API1 – Broken Object Level Authorization (BOLA).
