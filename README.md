<img src="./assets/banner.svg" alt="Youssef Abdelwahab — Full-Stack Developer" width="100%" />

### Web, desktop & local-network business systems, built end to end

I build the management systems that small organisations run on every day, and I own them end to end. I sit with the client to understand their real day, then design the screens, roles and database, write the code, install it on site and keep supporting it after launch.

📍 Algeria &nbsp;·&nbsp; 🗣️ Arabic · French · English &nbsp;·&nbsp; 💼 Open to freelance projects and remote roles

---

## 🛠️ Featured work

> Most of my production work is private client code, so those repositories aren't public. Each entry below describes what the system does and how it's built.

### [Clinova](https://clinova.pro): SaaS for speech-therapy & rehab clinics &nbsp;`in production`
I founded Clinova and designed, built, deployed and maintain it on my own. It runs a rehab clinic's whole day: patients, appointments, therapy programs with measurable goals, standardised clinical assessments, finance and HR. An Algerian clinic uses it daily.
- Multi-tenant, with each clinic isolated in its own PostgreSQL schema (django-tenants)
- 26 assessment forms, including 16 auto-scored standardised batteries (CARS-2, Conners-3, Vineland…)
- AI-assisted diagnosis suggestions and therapy-program drafts (Gemini, with Groq as an automatic fallback)
- Interactive therapy activities for children, real-time notifications (SSE + Web Push) and a parent portal that needs no account
- JWT in HttpOnly cookies, 2FA, field-level encryption and a full audit log
- Docker, Nginx, PgBouncer and Redis on a VPS, with every update going through staging first

`Django` `DRF` `PostgreSQL` `React 19` `TypeScript` `Redis` `Docker` `Nginx` &nbsp;→ [clinova.pro](https://clinova.pro)

### NASSIMA: Nursery ERP &nbsp;`in daily use`
An ERP for a children's nursery covering enrolment, attendance, fees, expenses, staff and payroll. It runs **only on the building's local network**, so children's data never leaves it.
- Windows desktop app (Tauri) for reception, plus an Android app (Capacitor) for caregivers
- In-LAN HTTPS through a private certificate authority, and signed self-updates
- An append-only operations log that can restore any deleted record, plus verified daily backups
- PDF receipts sent to parents over WhatsApp; Arabic (RTL) and French interface
- 500+ automated test files (pytest + Vitest), with CI on every push

`Django` `DRF` `React` `TypeScript` `SQLite` `Tauri` `Capacitor` `GitHub Actions`

### Salle des Fêtes: event hall manager &nbsp;`released`
An offline Windows app for event halls. It handles the booking calendar, deposits and balances, food quantities per guest count, staff pay, nine printable reports and Google Calendar sync. All data stays on the owner's machine, and CI builds and publishes the installer.

`Tauri v2` `React` `TypeScript` `SQLite` `Zustand` `i18next`

### Darajat: Android habit tracker &nbsp;`personal`
A fully offline Android app for tracking daily prayers and worship. It includes a prayer-time engine, full-screen alarms over the lock screen, a Quran reader and statistics. Signed APKs ship through GitHub Releases.

`Kotlin` `Jetpack Compose` `Room` `Material 3`

### [DevConnect](https://github.com/youssef-abdelwhab/DevConnect): developer social network &nbsp;`learning project`
A social app for developers with accounts and log-in, posts and comments, a personal portfolio page and light/dark themes. &nbsp;→ [Live demo](https://dev-connect-chi-amber.vercel.app)

`React` `TypeScript` `Redux Toolkit` `MUI` `Vite`

**Also:** client portfolio websites, including a trilingual site for a speech therapist and an executive bilingual site (Next.js · Tailwind).

---

## 🧰 Tech stack

<p>
  <img src="https://skillicons.dev/icons?i=python,django,postgres,sqlite,react,ts,nextjs,tailwind,tauri,kotlin,docker,nginx,redis,githubactions,git&perline=15" alt="Python, Django, PostgreSQL, SQLite, React, TypeScript, Next.js, Tailwind, Tauri, Kotlin, Docker, Nginx, Redis, GitHub Actions, Git" />
</p>

| Area | Tools |
|---|---|
| **Backend** | Python · Django · Django REST Framework · PostgreSQL · SQLite |
| **Frontend** | React · TypeScript · Next.js · Tailwind CSS · Vite |
| **Desktop & mobile** | Tauri · Capacitor · Kotlin · Jetpack Compose |
| **Delivery** | Docker · Nginx · PgBouncer · Redis · GitHub Actions · signed releases & auto-updates |
| **AI** | Gemini · Groq (diagnosis suggestions and therapy-program drafts) |

---

## 🧭 How I work

- **The client's workflow comes first.** I understand the real day before I write any code.
- **Permissions are enforced on the server,** never only in the UI.
- **Nothing is lost for good,** thanks to audit logs, recoverable deletes and verified backups.
- **Automated tests and CI** run on every change.
- **Native Arabic (RTL) and French** interfaces are built in from day one.

---

<p align="center">
  <sub>Have a project for a clinic, nursery, school, hall or shop? Let's talk.</sub>
</p>
