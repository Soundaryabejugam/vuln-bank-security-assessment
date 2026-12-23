
# SQL Injection💉

## 1. Vulnerability Summary
Multiple SQL Injection techniques were identified during security testing of the Vuln Bank application.

## 2. Injection Types Identified

### 2.1 Time-Based Blind SQL Injection
**Finding:** PostgreSQL time-based SQL injection was identified using the `pg_sleep()` function. Delayed server responses were observed during testing.

**Evidence:**
![Time-Based SQL Injection, Watch Burp Suite Repeater Recording](sqli-time-based.mp4)


### 2.2 Boolean-Based Blind SQL Injection
**Finding:** Boolean-based SQL injection was tested using true and false SQL conditions, with differences observed in application responses.

**Evidence:**
![Boolean-Based SQL Injection](sqli-boolean-based.png)

### 2.3 Error-Based SQL Injection
**Finding:** Crafted SQL input triggered database error messages, exposing PostgreSQL-related error details.

**Evidence:**
![Error-Based SQL Injection](sqli-error-based.png)

### 2.4 Second-Order SQL Injection
**Finding:** Stored user input was observed affecting a subsequent database query, indicating potential second-order SQL injection.

**Evidence:**
**Second-order SQL injection** was observed when stored password input affected a subsequent SQL query. The crafted input altered the query structure, causing the password condition to be treated as blank.

**At Register:**
![Second-Order SQL Injection at register](sqli-second-order_part1.png)


**At Login:**
![Second-Order SQL Injectionat login](sqli-second-order_part2.png)

## 3. Database
PostgreSQL

## 4. Security Impact
Depending on exploitability, SQL injection may allow authentication bypass, unauthorized database access, or sensitive data exposure.

## 5. Recommendations
- Use parameterized queries and prepared statements.
- Avoid dynamically constructing SQL queries using untrusted input.
- Apply server-side input validation.
- Prevent database error details from being exposed to users.
