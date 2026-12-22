
# 🔐 Sensitive Information Disclosure & Privilege Escalation

## 1. Vulnerability Summary

Security weaknesses were identified in the user registration functionality of the Vuln Bank application. The application exposed sensitive internal user attributes in registration responses and allowed client-controlled parameters to influence privileged account properties.

The registration endpoint also disclosed whether a username already existed, creating a username enumeration risk.

## 2. Findings

### 2.1 Sensitive Information Disclosure

**Affected Functionality:** User Registration

**Finding:** The registration response exposed internal user-related fields, including:

- `debug_mode`
- `user_id`
- `is_admin`

**Security Impact:**
- Exposure of internal application and user information.
- Disclosure of administrative status and internal account attributes.
- Additional information available to attackers for further reconnaissance.

### 2.2 Privilege Escalation Through Registration Parameter Manipulation

**Affected Functionality:** User Registration

**Finding:** The registration endpoint accepted client-controlled parameters such as `balance` and `is_admin` without properly enforcing server-side restrictions.

By modifying these parameters during registration, a normal user was able to create an account with administrative privileges.

**Security Impact:**
- Unauthorized administrative account creation.
- Potential access to privileged application functionality.
- Unauthorized manipulation of account balance values.
- Compromise of application authorization controls.

### 2.3 Username Enumeration

**Affected Functionality:** User Registration

**Finding:** The application returned a specific response message indicating when a submitted username already existed.

This behavior allowed users to distinguish between registered and unregistered usernames.

**Security Impact:**
- Attackers may identify valid usernames.
- Disclosed usernames may be used in targeted phishing or password-guessing attempts.
- Increased risk of account-targeted attacks.

## 3. Evidence

**Registration Response – Sensitive Information Disclosure and Privilege Escalation:**

![Sensitive Data Exposure and Privilege Escalation](sensitive-data-privilege-escalation.png)

**Username Enumeration – Existing Username Response:**

![Username Enumeration](username-enumeration.png)

## 4. Recommendations

- Never accept privileged attributes such as `is_admin` or account balance directly from user registration requests.
- Assign roles and initial account balances exclusively through trusted server-side logic.
- Use an explicit allowlist of permitted registration fields.
- Avoid exposing internal attributes such as `debug_mode` and unnecessary user metadata in API responses.
- Return consistent registration responses that do not reveal whether a username already exists.
- Apply rate limiting and monitoring to registration and account-related endpoints.
- Enforce server-side authorization checks for all privileged operations.

## 5. OWASP Mapping

- **OWASP Top 10 (2021):** A01 – Broken Access Control; A05 – Security Misconfiguration.
- **OWASP API Security Top 10:** API3 – Broken Object Property Level Authorization, where applicable.
