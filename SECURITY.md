# Security Policy

AI QE Sentinel is designed with security, privacy, and least-privilege access as first-class principles.

This document explains how Sentinel accesses your repositories, how data is handled, and how to report security issues.

---

## 🔐 Permissions & Access

AI QE Sentinel is installed as a **GitHub App** and operates under GitHub’s permission model.

### Repository Access
- **Read-only access** to repository contents
- Used to analyze diffs, file paths, and repository structure
- Sentinel does **not** execute code or modify source files

### Pull Request Access
- **Write access limited to pull request comments**
- Used to post PR risk analysis and quality guidance
- No ability to merge, close, or modify PRs

### No Runtime Execution
- Sentinel does **not** run builds, tests, or CI jobs
- No access to secrets, environment variables, or deployment systems

---

## 📦 Data Handling

Sentinel processes the following data:
- Pull request diffs and metadata
- File paths and change history
- Optional repository configuration (`quality.yml`)
- Test and coverage signals (when enabled)

### What We Do NOT Store
- No source code snapshots
- No secrets or credentials
- No environment variables
- No production data

Data is retained only as needed to provide PR analysis, repository intelligence, and historical trends.

---

## 🔒 Infrastructure & AI Usage

- All API communication is encrypted in transit
- AI models are used **only** for analysis and suggestion generation
- Customer repositories are never used to train public models
- Each request is isolated to the requesting repository and organization

---

## 🚨 Reporting Security Issues

If you believe you’ve found a security vulnerability, please **do not open a public issue**.

Instead, report it responsibly via email:

📧 **security@qesentinel.ai**

Please include:
- A description of the issue
- Steps to reproduce (if applicable)
- Potential impact
- Any relevant screenshots or logs

We aim to acknowledge reports within **48 hours**.

---

## 🔄 Updates

This security policy may be updated as the platform evolves.  
Significant changes will be documented in the repository.

---

Thank you for helping keep AI QE Sentinel secure.
