# QE Sentinel

**QE Sentinel** is an AI-powered Quality Engineering assistant for GitHub pull requests.

It reviews every PR like a senior QE: explaining **why** a change is risky, surfacing concrete evidence from your codebase, and guiding what to test *before* merge — directly inside the PR.

> Fewer surprises. Less noise. Better decisions where reviews actually happen.

---

## What QE Sentinel Does

* **PR Risk Analysis**
  Assigns clear **LOW / MEDIUM / HIGH** risk with human-readable reasoning.

* **Evidence-Backed Explanations**
  Shows *which files, paths, and behaviors* drive risk — not vague warnings.

* **Quality Rules (quality.yml)**
  Teach Sentinel what’s critical, where tests live, and when to comment — so alerts stay relevant.

* **Risk-to-Test Guidance**
  Turn hotspots and risky changes into targeted test suggestions.

* **Slack Alerts (Optional)**
  Notify your team only when risk actually matters.

---

## Quick Start

1. Install the **QE Sentinel GitHub App**
2. Choose the repositories you want analyzed
3. Open a pull request
4. (Optional) Configure **Quality Rules** to reduce noise and sharpen signal

No demos. No dashboards to babysit. Uninstall anytime.

---

## How It Fits Your Workflow

* Works natively with GitHub pull requests
* Posts a single evolving comment per PR
* No code execution, no CI changes required
* Designed for developers, QEs, and engineering leads

QE Sentinel behaves like a consistent, explainable QE reviewer — not a generic AI chatbot.

---

## Security & Permissions

QE Sentinel follows a least-privilege model:

* **Read-only** access to repository contents
* **Write** access only to post PR comments
* No code execution
* No repository modifications without explicit user action

See [SECURITY.md](./SECURITY.md) for details.

---

## Pricing

* **Free**: 1 repository with core PR risk analysis
* **Pro**: Unlimited repos with coverage maps, test gaps, timelines, and Risk-to-Test generation

Upgrade only when it’s saving you time.

---

## Documentation

* How QE Sentinel Thinks About Risk
* Quality Rules & Configuration
* Risk-to-Test: Generating Tests Where It Matters

(Full docs available in the `/docs` directory.)

---

## Support & Feedback

* Open an issue in this repository
* Or contact us via the QE Sentinel website

We’re actively building — thoughtful feedback is welcome.

---

© QE Sentinel
