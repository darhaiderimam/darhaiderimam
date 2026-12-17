<p align="center">
  <img src="banner.svg" alt="darhaiderimam: backend developer building tools and APIs with PHP" width="100%">
</p>

<h3 align="center">I build fast, tested, containerized backend systems, APIs and developer tools.</h3>

<p align="center">
  <a href="#-featured-projects"><b>Projects</b></a> &nbsp;•&nbsp;
  <a href="#-architecture"><b>Architecture</b></a> &nbsp;•&nbsp;
  <a href="#-tech-stack"><b>Stack</b></a> &nbsp;•&nbsp;
  <a href="#-how-i-build"><b>How I build</b></a> &nbsp;•&nbsp;
  <a href="#-lets-connect"><b>Contact</b></a>
</p>

---

## 👨‍💻 About me

I'm Haider, a backend developer who turns ideas into production-style software. My focus is **clean APIs, reliable data layers and deployment setups that run the same way on every machine**.

Every project I publish follows one rule: it has to be something another developer can clone, start with one command, and understand in five minutes.

- 🔧 Building APIs, form systems and developer tools in **PHP**
- 🐳 Packaging everything with **Docker Compose** (PHP-FPM, Nginx, MySQL, Redis)
- ✅ Testing with **PHPUnit** and shipping through **GitHub Actions** CI
- 📘 Documenting endpoints with **OpenAPI** so they're easy to try and integrate

---

## 🚀 Featured Projects

### 📧 Email Validator API &nbsp;`🚧 Building`
A validation service that tells you whether an email address is real, risky or disposable before it reaches your database.
- Syntax checks, **MX record lookup** and disposable-domain detection
- JSON **REST API** with documented endpoints and example requests
- **Redis** caching and rate limiting for fast, protected responses
- Web interface for quick manual checks

**Stack:** `PHP` `Redis` `Nginx` `Docker` `PHPUnit` `OpenAPI`

### 📝 Form Builder &nbsp;`🚧 Building`
Create forms from a dashboard, publish them with one link, and collect submissions through a JSON endpoint any website can post to.
- Dashboard for creating and managing forms
- Public form pages and an **API endpoint** for each form
- Submission inbox with search and **CSV export**
- Spam protection and input validation built in

**Stack:** `PHP` `MySQL` `Docker` `GitHub Actions`

### 🧰 Dev Toolbox &nbsp;`🚧 Building`
A multi-page toolkit that brings everyday developer utilities into one clean interface: unit and currency converter, password generator and strength checker, Markdown converter and an image resizer powered by **GD**.

**Stack:** `PHP` `GD Library` `Docker`

### ⏱️ Pomodoro Timer &nbsp;`✅ Live`
A focus timer with a built-in task list, session tracking per task, sound alerts and automatic dark mode.

[**View project →**](https://github.com/darhaiderimam/pomodoro-timer)

---

## 🏗️ Architecture

The setup I use as the base for my backend projects:

```mermaid
flowchart LR
    A[Client / Browser] --> B[Nginx]
    B --> C[PHP-FPM Application]
    C --> D[(MySQL)]
    C --> E[(Redis Cache)]
    F[GitHub Actions] -->|Run PHPUnit tests| C
```

---

## 🛠️ Tech Stack

| Area | Tools |
|---|---|
| **Backend** | ![PHP](https://img.shields.io/badge/PHP-777bb4?style=flat-square&logo=php&logoColor=white) ![Laravel](https://img.shields.io/badge/Laravel-ff2d20?style=flat-square&logo=laravel&logoColor=white) ![Composer](https://img.shields.io/badge/Composer-885630?style=flat-square&logo=composer&logoColor=white) |
| **Databases** | ![MySQL](https://img.shields.io/badge/MySQL-4479a1?style=flat-square&logo=mysql&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-0f80cc?style=flat-square&logo=sqlite&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-dc382d?style=flat-square&logo=redis&logoColor=white) |
| **DevOps** | ![Docker](https://img.shields.io/badge/Docker-2496ed?style=flat-square&logo=docker&logoColor=white) ![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white) ![Linux](https://img.shields.io/badge/Linux-fcc624?style=flat-square&logo=linux&logoColor=black) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-24292f?style=flat-square&logo=githubactions&logoColor=white) ![Git](https://img.shields.io/badge/Git-f05032?style=flat-square&logo=git&logoColor=white) |
| **APIs & Testing** | ![OpenAPI](https://img.shields.io/badge/OpenAPI-6ba539?style=flat-square&logo=openapiinitiative&logoColor=white) ![Postman](https://img.shields.io/badge/Postman-ff6c37?style=flat-square&logo=postman&logoColor=white) ![PHPUnit](https://img.shields.io/badge/PHPUnit-366488?style=flat-square&logoColor=white) |

---

## 🧭 How I Build

- **One-command setup:** `docker compose up` and the project runs
- **Tested:** core logic is covered by automated tests that run on every push
- **Documented:** a clear README, API docs and example requests in every repo
- **Secure by default:** validated input, hashed passwords, no secrets in the code
- **Small commits, clear history:** every change is easy to follow

---

## 📊 GitHub Stats

<p align="center">
  <img height="170" src="https://github-readme-stats.vercel.app/api?username=darhaiderimam&show_icons=true&theme=tokyonight&hide_border=true" alt="GitHub stats">
  <img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=darhaiderimam&layout=compact&theme=tokyonight&hide_border=true" alt="Top languages">
</p>

---

## 🤝 Let's Connect

I'm open to collaborations, freelance work and interesting backend projects.

[![GitHub](https://img.shields.io/badge/GitHub-darhaiderimam-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/darhaiderimam)
[![Email](https://img.shields.io/badge/Email-Contact_me-ea4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:your-email@example.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0a66c2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/your-link)

<p align="center"><sub>⭐ If something here is useful to you, a star on the repo means a lot.</sub></p>
