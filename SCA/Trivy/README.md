# 📦 Software Composition Analysis (SCA) – Vuln-Bank using Trivy

## 1. 📌 Project Overview

Performed Software Composition Analysis (SCA) on the intentionally vulnerable Vuln-Bank application using Trivy.

The assessment focused on identifying known vulnerabilities in third-party open-source dependencies used by the application.

## 2. 🛠️ Tools & Environment

- **SCA Tool:** Trivy
- **Target Application:** Vuln-Bank
- **Dependency Manifest:** requirements.txt
- **Operating Environment:** Ubuntu (WSL2)
- **Container Environment:** Docker

## 3. ⚙️ Installation & Configuration

Installed Trivy on Ubuntu WSL using the official Aqua Security APT repository.

Verified the installation using:

```bash
trivy --version
```

## 4. 🔍 Scan Execution

Executed filesystem scanning against the Vuln-Bank application to identify vulnerable dependencies.

**Dependency scan:**

```bash
trivy fs .
```

**Vulnerability-only scan with report generation:**

```bash
trivy fs --scanners vuln -o trivy-report.txt .
```

## 5. 📊 Assessment Results

The scan results are documented in the `reports/` directory.

The report includes information such as:

- Vulnerable package names
- Identified CVE IDs
- Severity levels
- Installed package versions
- Fixed versions (where available)

## 6. 📄 Scan Report

The generated Trivy vulnerability report is available in the `reports/` directory.

## 7. 📷 Evidence

Screenshots demonstrating Trivy installation, dependency scanning and vulnerability results are available in the `screenshots/` directory.

## 8. 🎯 Assessment Objective

The objective was to identify vulnerable third-party dependencies and understand the importance of dependency security and vulnerability management in the Software Development Life Cycle (SDLC).

**Tool:** Trivy  
**Assessment Type:** Software Composition Analysis (SCA)