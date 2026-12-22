
# 📁 File Upload Vulnerabilities

## 1. Vulnerability Summary

Multiple security weaknesses were identified in the profile picture upload functionality of the Vuln Bank application. The application did not properly validate uploaded file formats, sanitize file content, or prevent disclosure of internal server information.

## 2. Findings

### 2.1 Unrestricted File Format Upload

**Affected Functionality:** Profile Picture Upload

**Finding:** The application accepted files with different file formats instead of restricting uploads to approved image formats.

**Security Impact:**
- Upload of potentially malicious or unexpected file types.
- Potential abuse of the upload functionality.
- Increased risk of server-side attacks depending on file storage and processing behavior.

### 2.2 Sensitive Information Exposure in Request Body

**Finding:** The file upload request body exposed additional information that should be reviewed and minimized. The application did not adequately restrict unnecessary information included in the upload request.

**Security Impact:**
- Potential disclosure of sensitive application or user information.
- Increased exposure of internal implementation details.

### 2.3 Missing File Content Sanitization

**Finding:** The application did not adequately sanitize or inspect uploaded file content before accepting it.

**Security Impact:**
- Potential acceptance of malicious file content.
- Possible abuse of uploaded content if it is later processed or served unsafely.

### 2.4 Server-Side File Path Disclosure

**Finding:** The HTTP response disclosed the complete server-side file path associated with the uploaded profile picture.

**Security Impact:**
- Exposure of internal server directory structure.
- Disclosure of implementation details that may assist further attacks.

## 3. Evidence

**HTTP Request,Response- Uploaded File and File Path Disclosure:**

![File Upload HTTP Request](file-upload-request,response.png)


## 4. Recommendations

- Allow only explicitly approved image formats.
- Validate file extensions, MIME types, and actual file signatures (magic bytes).
- Do not trust client-supplied Content-Type headers or filenames.
- Sanitize filenames and validate uploaded file content.
- Store uploaded files outside the application web root where possible.
- Generate server-side filenames instead of trusting user-supplied names.
- Prevent execution of uploaded files.
- Avoid returning absolute server-side filesystem paths in HTTP responses.
- Return only necessary upload status and resource information.
- Apply file size limits and appropriate access controls.

## 5. OWASP Mapping

- **OWASP Top 10 (2021):** A05 – Security Misconfiguration; A04 – Insecure Design, depending on the underlying weakness.
