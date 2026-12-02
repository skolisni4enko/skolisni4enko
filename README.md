# 🚀 Serhii Kolisnichenko

### **Backend Engineer (PHP / Laravel / Yii2)**

---

## 👨‍💻 About me
Backend engineer with **3 years of commercial experience** building and scaling multi-service **Laravel** and **Yii2** platforms in the **Industrial IoT** domain (10+ repositories: APIs, SSO service, legacy services, internal Composer packages).
- Strictly backend-focused: I build **predictable systems**, value **clean architecture**, and prefer **clarity** over overengineering.
- Strong emphasis on **automated testing**, **database reliability**, and **static analysis** (Larastan / Pint / Pest Arch tests).

---

## 💼 Commercial Highlights (Industrial IoT, 2023–2026)

- **🧪 Testing & CI Speed:** Built Feature and Unit test suites for the SSO service from scratch; accelerated test execution **3×** using **Paratest** (isolated parallel test users, transaction isolation tuning, service stubbing) and maintained **~90% coverage** on the core API.
- **🗄 DB Reliability & High-Volume Exports:** Eliminated production **MariaDB deadlocks** during bulk operations via deterministic record ordering and atomic DB/storage transactions; refactored large Excel exports to streaming **PHP Generators** (`Maatwebsite Excel` / `PhpSpreadsheet`).
- **☁️ Multi-Cloud Media Pipeline:** Offloaded image rotation to async jobs (`Laravel Queues` / Google Cloud Tasks) and `app()->terminating()`, implemented HEIC/HDR conversion (`Imagick`), and added cross-bucket read fallback across **AWS S3** and **Azure Blob Storage**.
- **🔄 Legacy Migration & Internal Tooling:** Migrated legacy **Yii2** APIs (mobile & user management → SSO) to **Laravel** against a shared production database without breaking changes; co-designed the schema and built an internal monitoring admin panel (**Laravel 12 + Filament 5**) with automated **Jira REST API** routing via an internal Composer package.

---

## 🛠 Tech Stack

| Category | Technologies |
|---|---|
| **Backend** | ![PHP](https://img.shields.io/badge/PHP_8.2--8.5-777BB4?style=flat-square&logo=php&logoColor=white) ![Laravel](https://img.shields.io/badge/Laravel_10--13-FF2D20?style=flat-square&logo=laravel&logoColor=white) ![Yii2](https://img.shields.io/badge/Yii2-0081C4?style=flat-square&logo=yii&logoColor=white) ![Filament](https://img.shields.io/badge/Filament_5-FDAE4B?style=flat-square&logoColor=black) ![REST API](https://img.shields.io/badge/REST_%2F_JSON_API-1F2937?style=flat-square) ![Go](https://img.shields.io/badge/Go_(side)-00ADD8?style=flat-square&logo=go&logoColor=white) |
| **Databases & Cache** | ![MySQL](https://img.shields.io/badge/MySQL_8-4479A1?style=flat-square&logo=mysql&logoColor=white) ![MariaDB](https://img.shields.io/badge/MariaDB-003545?style=flat-square&logo=mariadb&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white) |
| **Cloud & Infra** | ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black) ![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white) ![AWS S3](https://img.shields.io/badge/AWS_S3-232F3E?style=flat-square) ![Azure Blob](https://img.shields.io/badge/Azure_Blob-0078D4?style=flat-square) ![Horizon](https://img.shields.io/badge/Queues_%2F_Horizon-FF2D20?style=flat-square&logo=laravel&logoColor=white) |
| **Testing & Quality** | ![PHPUnit](https://img.shields.io/badge/PHPUnit-3C9CD7?style=flat-square) ![Paratest](https://img.shields.io/badge/Paratest-2563EB?style=flat-square) ![Pest](https://img.shields.io/badge/Pest_%2B_Arch-F43F5E?style=flat-square) ![Larastan](https://img.shields.io/badge/Larastan_(PHPStan)-1E293B?style=flat-square) ![Pint](https://img.shields.io/badge/Laravel_Pint-FF2D20?style=flat-square&logo=laravel&logoColor=white) |
| **Tools & Integrations** | ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=github-actions&logoColor=white) ![Composer](https://img.shields.io/badge/Composer-885630?style=flat-square&logo=composer&logoColor=white) ![Swagger](https://img.shields.io/badge/OpenAPI_%2F_Swagger-85EA2D?style=flat-square&logo=swagger&logoColor=black) ![Jira](https://img.shields.io/badge/Jira_REST_API-0052CC?style=flat-square&logo=jira&logoColor=white) ![Postman](https://img.shields.io/badge/Postman-FF6C37?style=flat-square&logo=postman&logoColor=white) |
| **AI Workflow** | Spec → plan → implementation with AI agents, review loops, automated quality gates (`Claude Code`, `OpenCode`, `Google Antigravity`, `MCP`) |

---

## 🌟 Featured Projects

### 🔒 Lumora — Memorial Platform (Private)
*Full-stack platform for memorial pages. Code is private, demo/video on request.*

- 🛠 **Tech:** ![Laravel](https://img.shields.io/badge/Laravel_13-FF2D20?style=flat-square&logo=laravel&logoColor=white) ![PHP](https://img.shields.io/badge/PHP_8.5-777BB4?style=flat-square&logo=php&logoColor=white) ![React](https://img.shields.io/badge/Inertia_%2B_React_19-61DAFB?style=flat-square&logo=react&logoColor=black) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) PostgreSQL 17, Redis, Horizon, Sanctum, S3/MinIO, Docker
- ⚙️ **Built:** auth (register/login/Google OAuth, email + phone verification, password reset), memorial CRUD with draft/published flow, gallery and media uploads, public pages + no-login demo, admin moderation (users/memorials), legal consents, health checks
- 🏗 **Architecture:** thin controllers, `FormRequest` → readonly DTO → Action → `JsonResource`, integrations in Services, two-tier Policies/RBAC, private S3 presigned URLs
- 📈 **Scale & Quality:** 47 Actions, 100+ Pest test files incl. architecture tests, Larastan v3, Laravel Pint, multi-service Docker Compose (`app`, `horizon`, `scheduler`, `nginx`, `node`, `postgres`, `redis`, `minio`, `mailpit`)

### 📢 [Visnyk — Multi-Messenger Broadcast](https://github.com/skolisni4enko/visnyk) *(Go, Side Project)*
*Desktop app that checks number availability across WhatsApp and Telegram and delivers messages across available channels. Side Go project built with an AI-assisted workflow.*

- 🛠 **Tech:** ![Go](https://img.shields.io/badge/Go_1.26-00ADD8?style=flat-square&logo=go&logoColor=white) Wails v2 (Go + Vite → single binary), `whatsmeow`, `gotd/td`, SQLite, `phonenumbers`
- ⚙️ **Built:** parallel broadcast WA + TG, resolve-first Telegram checks, flood protection + circuit breaker, per-channel pacing, bulk import (paste/file/XLSX), delivery history + logs, `.deb`/Windows/macOS packaging
- 🤖 **AI workflow:** spec-driven development with agents — architecture rules in `AGENTS.md`, `go vet` / `go test` / `golangci-lint` gates on every change
- 🔗 **Repo:** [github.com/skolisni4enko/visnyk](https://github.com/skolisni4enko/visnyk)

> **Other:** [Single Page Digital Resume](https://github.com/skolisni4enko/single-page-digital-resume) — Laravel + Tailwind CSS project for practicing CI/CD pipelines and automated deployment.

---

## 📞 Contacts

- 📧 **Email:** [serhiy.kolisnichenko@gmail.com](mailto:serhiy.kolisnichenko@gmail.com)

---

## 🌐 Socials

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/skolisnichenko/)
[![Facebook](https://img.shields.io/badge/Facebook-1877F2?style=flat-square&logo=facebook&logoColor=white)](https://facebook.com/sergei.kolisni4enko)
[![Instagram](https://img.shields.io/badge/Instagram-E4405F?style=flat-square&logo=instagram&logoColor=white)](https://instagram.com/skolisni4enko)
