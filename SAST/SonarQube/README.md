# 🔍 SAST Security Assessment – Vuln-Bank using SonarQube

## 1. 📌 Project Overview

Performed Static Application Security Testing (SAST) on the intentionally vulnerable Vuln-Bank application using SonarQube Community Edition.

The assessment focused on identifying security vulnerabilities, coding weaknesses, insecure configurations and potential bugs through automated source-code analysis.

## 2. 🛠️ Tools & Environment

- **SAST Tool:** SonarQube Community Edition
- **Scanner:** SonarScanner CLI
- **Target Application:** Vuln-Bank
- **Application Technology:** Python, HTML, JavaScript, Docker
- **Environment:** Windows 11, WSL2 (Ubuntu), Docker
- **Project:** Vuln-Bank2

## 3. ⚙️ Environment Setup & Execution

SonarQube was deployed locally using Docker.

- Created an isolated Docker network (`sonarnet`).
- Deployed the SonarQube Community Edition server.
- Configured the Vuln-Bank project in the SonarQube dashboard.
- Generated a project analysis token for authentication.
- Executed source-code analysis using SonarScanner CLI.
- Reviewed the results through the SonarQube dashboard.

**SonarQube Dashboard:** `http://localhost:9000`

## 4. 📊 SAST Assessment Results

A total of **48 issues** were reported by SonarQube.

| Finding Category | Count |
|---|---:|
| Vulnerabilities | 22 |
| Bugs | 8 |
| Code Smells | 18 |
| **Total** | **48** |

## 5. 🚨 Key Security Findings

### 5.1 Application Security

- CSRF protection disabled.
- Permissive Cross-Origin Resource Sharing (CORS) configuration.
- SSL/TLS certificate validation disabled.
- Insecure pseudorandom number generation.
- Cookie created without the Secure flag.
- Debug mode enabled.
- Potentially unsafe disabling of template auto-escaping.

### 5.2 Sensitive Information Exposure

- Hardcoded PostgreSQL credentials identified in source files.
- Potentially sensitive information included in application configuration files.

### 5.3 Docker Security

- Container configured to run with the default root user.
- Recursive file copying may unintentionally include sensitive files in the container image.
- Application configured to bind to all network interfaces.

### 5.4 Code Quality & Bugs

- Missing or incorrectly associated HTML form labels.
- Non-native interactive elements without appropriate accessibility support.
- Duplicate HTML element IDs.
- Unsafe header access.
- Potentially inefficient regular expressions.
- Deprecated datetime usage.

## 6. 📄 Detailed Assessment Report

The complete SonarQube assessment report contains the detected findings, severity levels, affected source files, line numbers and corresponding SonarQube rule IDs.

See the `reports/` directory for the detailed assessment report.

## 7. 📷 Evidence

Screenshots of the SonarQube dashboard and identified findings are maintained in the `screenshots/` directory.

## 8. 🎯 Assessment Objective

The objective of this assessment was to identify potential security weaknesses at the source-code level and understand how automated static analysis can support secure software development throughout the Software Development Life Cycle (SDLC).

**Tool:** SonarQube Community Edition  
**Assessment Type:** Static Application Security Testing (SAST)