
# 🌐 CORS – Cross-Origin Resource Sharing Misconfiguration

## 1. Vulnerability Summary

A potential CORS misconfiguration was identified during security testing of the Vuln Bank application. The server reflected the client-supplied Origin value in the `Access-Control-Allow-Origin` response header instead of enforcing a strict allowlist of trusted origins.

## 2. Finding – Arbitrary Origin Reflection

**Finding:** During testing, the application was observed reflecting the supplied Origin value in the `Access-Control-Allow-Origin` response header.

The response also contained the `Vary: Origin` header. This indicates that the response varied based on the supplied Origin, but does not by itself establish that the CORS configuration is secure.

**Observed Response Headers:**

```http
Access-Control-Allow-Origin: [Supplied Origin]
Vary: Origin
```

**Security Impact:** If arbitrary origins are trusted and sensitive responses are accessible cross-origin, malicious websites may be able to read sensitive application data from authenticated users' browsers.

## 3. Evidence

**Request**

![CORS Origin Reflection](cors-origin-reflection-req.png)

**Response**

![CORS Origin Reflection](cors-origin-reflection-res.png)

## 4. Recommendations

- Maintain a strict allowlist of trusted origins.
- Do not blindly reflect arbitrary Origin values.
- Avoid allowing `null` origins unless explicitly required.
- Do not enable credentialed cross-origin access for untrusted origins.
- Review `Access-Control-Allow-Credentials` configuration.
- Restrict allowed HTTP methods and headers to those required.
- Validate CORS behavior on sensitive API endpoints.

## 5. OWASP Mapping

- **OWASP Top 10 (2021):** A05 – Security Misconfiguration.
