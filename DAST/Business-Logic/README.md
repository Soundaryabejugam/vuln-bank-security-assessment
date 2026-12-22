
# ⚙️ Business Logic Vulnerabilities

## 1. Vulnerability Summary

Multiple business logic vulnerabilities were identified in the Vuln Bank application. The application failed to enforce proper validation and authorization checks in certain banking operations, allowing unexpected or unauthorized actions.

## 2. Findings

### 2.1 Negative Transfer Amount Accepted

**Finding:** The money transfer functionality accepted negative values in the transfer amount field instead of enforcing a positive transaction amount.

**Security Impact:** Improper amount validation may allow unintended financial transactions and affect account balance calculations.

**Evidence:**

![Negative Transfer Amount](business-negative-transfer-amount.png)

### 2.2 Missing Account Number Validation

**Finding:** The transfer functionality did not properly validate the supplied account number to ensure that it was valid and associated with an eligible account.

**Security Impact:** Invalid or unintended account references may be processed, potentially causing incorrect transaction handling.

**Evidence:**

![Missing Account Number Validation](business-missing-account-validation.png)

### 2.3 Negative Virtual Card Limit Accepted

**Finding:** The virtual card creation functionality accepted a negative limit instead of validating that the configured card limit was a valid positive value.

**Security Impact:** Invalid card limits may result in unexpected application behavior and incorrect financial limit enforcement.

**Evidence:**

![Negative Virtual Card Limit](business-negative-card-limit.png)

### 2.4 Unauthorized Card Freeze

**Finding:** A user was able to freeze another user's card by supplying the card ID. The card IDs were predictable and could potentially be enumerated.

**Security Impact:** Unauthorized users may interfere with other users' banking operations by freezing their cards.

**Evidence:**

![Unauthorized Card Freeze](business-unauthorized-card-freeze.png)

## 3. Overall Security Impact

- Improper handling of financial transactions.
- Acceptance of invalid financial values.
- Potential manipulation of account and card operations.
- Unauthorized modification of other users' card status.
- Insufficient server-side business rule enforcement.

## 4. Recommendations

- Validate transfer amounts on the server side and reject zero or negative values.
- Verify account number existence, ownership, and eligibility before processing transfers.
- Enforce valid minimum and maximum limits during virtual card creation.
- Implement object-level authorization checks for all card operations.
- Ensure users can modify or freeze only cards they are authorized to manage.
- Avoid relying on predictable identifiers as an authorization mechanism.
- Apply server-side validation for all critical banking business rules.

## 5. OWASP Mapping

- **OWASP Top 10 (2021):** A04 – Insecure Design; A01 – Broken Access Control.
- **OWASP API Security Top 10:** API1 – Broken Object Level Authorization (BOLA), where applicable.
