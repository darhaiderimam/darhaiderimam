<p align="center">
  <img src="banner.jpg" alt="darhaiderimam: Creative Operator & Builder — AI automation, operations and digital marketing systems" width="100%">
</p>

<h3 align="center">Creative Operator & Builder · AI Automation, Operations & Digital Marketing</h3>

<p align="center">
  I turn complex operations into working systems, workflows, and digital products — deterministic QA gates, tracking hygiene, lead routing, template compliance, and client reporting.
</p>

<p align="center">
  <a href="#-featured-projects"><b>Projects</b></a> &nbsp;•&nbsp;
  <a href="#-architecture"><b>Architecture</b></a> &nbsp;•&nbsp;
  <a href="#-tech-stack"><b>Stack</b></a> &nbsp;•&nbsp;
  <a href="#-how-i-build"><b>How I build</b></a> &nbsp;•&nbsp;
  <a href="#-lets-connect"><b>Contact</b></a>
</p>

---

## 👨‍💻 About me

I'm Haider — I build **ops tools for performance marketing**: verification layers that run after generation, zero-login auditors on CSV exports, and intake/routing systems agencies can actually ship.

Every project follows one rule: another operator can clone it, start with one command, and understand the workflow in five minutes.

- 🎯 Deterministic gates for briefs, templates and tracking — not fuzzy LLM grading
- 🐳 Packaged with **Docker Compose** (PHP-FPM, Nginx, Redis where needed)
- ✅ Covered by **PHPUnit** and shipped through **GitHub Actions** CI
- 📘 Documented with **OpenAPI** wherever there is an API

---

## 🚀 Featured Projects

### 🛡️ BriefCheck &nbsp;`✅ Live`
Deterministic quality gate for campaign assets against a brief. Returns **Pass / Fix / Block** with line-level findings — word counts, mandatory keywords, forbidden claims, disclaimers, and Meta-style personal-attribute flags.

[**View project →**](https://github.com/darhaiderimam/briefcheck)

**Stack:** `PHP` `Docker` `PHPUnit` `OpenAPI` `GitHub Actions`

### 🔗 UTMKit &nbsp;`✅ Live`
UTM / tracking link builder plus a Meta & Google Ads **CSV hygiene auditor**. Catches missing UTMs, broken naming conventions, empty final URLs and duplicate campaigns — with a prioritized fix list.

[**View project →**](https://github.com/darhaiderimam/utmkit)

**Stack:** `PHP` `Docker` `PHPUnit` `OpenAPI` `GitHub Actions`

### 🚦 LeadRoute &nbsp;`✅ Live`
Spam-safe lead intake that routes to CRM / webhook destinations. Honeypot, Redis rate limits, disposable-email blocklist, duplicate fingerprints, multi-destination routing and HMAC-signed deliveries.

[**View project →**](https://github.com/darhaiderimam/leadroute)

**Stack:** `PHP` `Redis` `Nginx` `Docker` `PHPUnit` `OpenAPI`

### 📨 Template Guard &nbsp;`✅ Live`
WhatsApp and email template compliance checker before you submit to Meta / ESP. Placeholder balance, spam phrases, CAPS ratio, opt-out language, length limits — verdict **Approve / Revise / Reject**.

[**View project →**](https://github.com/darhaiderimam/template-guard)

**Stack:** `PHP` `Docker` `PHPUnit` `OpenAPI` `GitHub Actions`

### 📊 ReportPack &nbsp;`🚧 Shipping`
Agency client reporting packager: drop in a performance CSV, get KPIs (CTR, CPC, CPA, ROAS), top/bottom campaigns and a downloadable **Markdown + HTML** report. Optional target CPA/ROAS flags.

[**View project →**](https://github.com/darhaiderimam/reportpack)

**Stack:** `PHP` `Docker` `PHPUnit` `OpenAPI` `GitHub Actions`

### 📧 Email Validator API &nbsp;`✅ Live`
Validates whether an email is real, risky or disposable before it hits your database — syntax, MX, disposable detection, Redis cache and rate limits.

[**View project →**](https://github.com/darhaiderimam/email-validator)

**Stack:** `PHP` `Redis` `Nginx` `Docker` `PHPUnit` `OpenAPI`

### ⏱️ Pomodoro Timer &nbsp;`✅ Live`
Focus timer with task list, session tracking, sound alerts and automatic dark mode.

[**View project →**](https://github.com/darhaiderimam/pomodoro-timer)

---

## 🏗️ Architecture

The setup I use as the base for these ops tools:

```mermaid
flowchart LR
  A[Operator / Agency tool] --> B[Nginx]
  B --> C[PHP-FPM Application]
  C --> D[(Redis / Files)]
  F[GitHub Actions] -->|Run PHPUnit tests| C
```

---

## 🛠️ Tech Stack

| Area | Tools |
|---|---|
| **Backend** | ![PHP](https://img.shields.io/badge/PHP-777bb4?style=flat-square&logo=php&logoColor=white) ![Composer](https://img.shields.io/badge/Composer-885630?style=flat-square&logo=composer&logoColor=white) |
| **Data** | ![Redis](https://img.shields.io/badge/Redis-dc382d?style=flat-square&logo=redis&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-4479a1?style=flat-square&logo=mysql&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-0f80cc?style=flat-square&logo=sqlite&logoColor=white) |
| **DevOps** | ![Docker](https://img.shields.io/badge/Docker-2496ed?style=flat-square&logo=docker&logoColor=white) ![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-24292f?style=flat-square&logo=githubactions&logoColor=white) ![Git](https://img.shields.io/badge/Git-f05032?style=flat-square&logo=git&logoColor=white) |
| **APIs & Testing** | ![OpenAPI](https://img.shields.io/badge/OpenAPI-6ba539?style=flat-square&logo=openapiinitiative&logoColor=white) ![PHPUnit](https://img.shields.io/badge/PHPUnit-366488?style=flat-square&logoColor=white) |

---

## 🧭 How I Build

- **One-command setup:** `docker compose up` and the project runs
- **Tested:** core logic covered by automated tests on every push
- **Documented:** clear README, OpenAPI and example inputs in every repo
- **Ops-first:** tools that verify, route and report — not demos for demos' sake
- **Small commits, clear history:** every change is easy to follow

---

## 📊 GitHub Stats

<p align="center">
  <img height="170" src="https://github-readme-stats.vercel.app/api?username=darhaiderimam&show_icons=true&theme=tokyonight&hide_border=true" alt="GitHub stats">
  <img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=darhaiderimam&layout=compact&theme=tokyonight&hide_border=true" alt="Top languages">
</p>

---

## 🤝 Let's Connect

Open to collaborations, agency tooling work and interesting marketing-ops systems.

[![GitHub](https://img.shields.io/badge/GitHub-darhaiderimam-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/darhaiderimam)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-darhaiderimam-0a66c2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/darhaiderimam)

<p align="center"><sub>⭐ If something here is useful to you, a star on a repo means a lot.</sub></p>
