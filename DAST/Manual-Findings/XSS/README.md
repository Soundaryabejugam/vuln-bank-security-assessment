
# 🛡️ XSS – Cross-Site Scripting

## 1. Vulnerability Summary

A Cross-Site Scripting (XSS) vulnerability was identified during security testing of the Vuln Bank application on the Transfer page. User-supplied input was not properly handled, allowing HTML/JavaScript content to execute in the browser.

## 2. Finding – XSS on Transfer Page

**Affected Functionality:** Fund Transfer

**Finding:** During testing, an HTML iframe element containing a JavaScript URL was submitted as input on the Transfer page. The browser executed the JavaScript and displayed an alert, demonstrating script execution in the application context.

**Test Payload:**

```html
<iframe src="javascript:alert('XSS Vulnerability')"></iframe>
```

**Security Impact:**

- Execution of attacker-controlled JavaScript in a user's browser.
- Potential manipulation of application content.
- Potential phishing or unauthorized actions within the user's browser session.
- Exposure of sensitive information accessible to the affected page, depending on the application's security controls.

## 3. Evidence

**Video Demonstration – XSS on Transfer Page**

[xss-transfer-page.mp4](xss-transfer-page.mp4)

## 4. Recommendations

- Apply context-aware output encoding to all user-controlled data.
- Sanitize user input using a trusted HTML sanitization library where HTML input is required.
- Avoid inserting untrusted data directly into HTML or DOM elements.
- Use safe DOM APIs such as `textContent` instead of unsafe HTML insertion methods.
- Implement a restrictive Content Security Policy (CSP) as an additional security layer.
- Validate and sanitize user input on the server side.

## 5. OWASP Mapping

- **OWASP Top 10 (2021):** A03 – Injection.
