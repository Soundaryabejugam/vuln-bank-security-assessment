
# 🌐 SSRF – Server-Side Request Forgery

## 1. Vulnerability Summary

A Server-Side Request Forgery (SSRF) vulnerability was identified in the Vuln Bank application through its file-upload-from-URL functionality.

The application accepted user-supplied URLs and fetched resources from the server side without adequately restricting access to internal resources or validating external destinations.

## 2. Findings

### 2.1 Access to Internal Server Resources

**Affected Functionality:** File Upload from URL

**Finding:** The application allowed URLs pointing to internal server resources to be submitted through the file-upload functionality.

The following internal URLs were tested:

```text
http://127.0.0.1:5000/internal/config.json
http://127.0.0.1:5000/internal/secret
```

The application fetched the requested resources and stored the retrieved content on the application server.

The uploaded content was subsequently accessible through the application's static upload path.

**Observed Resource:**

```text
http://172.30.187.100/static/uploads/519872_secret
```

**Security Impact:**
- Potential access to internal server resources.
- Exposure of sensitive configuration or application data.
- Potential access to resources not intended to be publicly accessible.

**Evidence:**

![SSRF Internal URL Submission](ssrf-internal-url-upload.png)

![SSRF HTTP Request and Response](ssrf-internal-request-response.png)


### 2.2 Out-of-Band SSRF Using Interactsh

![Retrieved Internal Resource](ssrf-internal-resource-access.png)

**Affected Functionality:** File Upload from URL

**Finding:** Interactsh was used to verify server-side outbound requests.

A unique Interactsh URL was submitted through the file-upload-from-URL functionality. An interaction was subsequently observed, demonstrating that the application server initiated an outbound request to the supplied external domain.

**Security Impact:**
- Attackers may cause the application server to make requests to attacker-controlled external destinations.
- Server-side network access may be abused if destination restrictions are insufficient.
- Depending on network configuration, internal services may be exposed to further SSRF attacks.

**Evidence:**

![Interactsh URL Submission](ssrf-interactsh-upload.png)


![Interactsh Server Interaction](ssrf-interactsh-callback.png)

## 3. Overall Security Impact

- Server-side requests to attacker-controlled URLs.
- Potential access to internal application resources.
- Possible exposure of sensitive configuration and application data.
- Abuse of server-side network connectivity.

## 4. Recommendations

- Implement a strict allowlist of permitted URL schemes, domains, and destinations.
- Block requests to localhost, private IP ranges, loopback addresses, and link-local addresses.
- Validate resolved IP addresses and revalidate them after DNS resolution to prevent DNS rebinding.
- Disable redirects or validate every redirect destination.
- Restrict outbound network access using firewall rules and network segmentation.
- Avoid exposing sensitive internal resources through public upload functionality.
- Apply strict file-upload validation and secure storage controls.
- Do not rely solely on client-side URL validation.

## 5. OWASP Mapping

- **OWASP Top 10 (2021):** A10 – Server-Side Request Forgery (SSRF).
