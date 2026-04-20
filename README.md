# GigSeva

> **Your skills. Their need. One tap.**

GigSeva is an on-demand gig marketplace that connects college and school students with anyone who needs help — from home chores and tutoring to errands, tech help, elder care, creative work, and more. Students list their skills, set their availability, and earn part-time income. Service receivers book a verified student helper in minutes, track them in real time, and pay securely through the platform.

<br />

![Status](https://img.shields.io/badge/Status-In%20Development-orange?style=flat-square)
![Phase](https://img.shields.io/badge/Phase-Documentation-blue?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)
![PRs Welcome](https://img.shields.io/badge/PRs-Welcome-brightgreen?style=flat-square)

---

## Table of Contents

- [Problem Statement](#problem-statement)
- [Solution](#solution)
- [Tech Stack](#tech-stack)
- [Key Features](#key-features)
- [Documentation](#documentation)
- [Project Phases](#project-phases)
- [Contributing](#contributing)
- [License](#license)

---

## Problem Statement

India has **140M+ senior citizens**, millions of working families, and busy professionals who need flexible, trusted, local help — for home chores, tutoring, errands, elder care, tech assistance, and more.

At the same time, **60%+ of college students** need part-time income but cannot find flexible work that fits around their class schedules.

Existing platforms like Urban Company only offer professional full-time workers. Fiverr is online-only. No platform in India is purpose-built to connect local student helpers with people who need flexible, affordable, on-demand help nearby.

**GigSeva closes that gap.**

---

## Solution

A two-sided gig marketplace where:

- **Students (Helpers)** create a verified profile, list their skills, set availability, and accept local bookings as part-time work
- **Service Receivers** browse nearby verified helpers, book by skill and location, track in real time, and pay securely
- **Platform** earns a commission on every completed booking — just like Uber

**Any legal service. Any student skill. Anyone who needs help.**

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | Next.js 14 (App Router) + Tailwind CSS + Shadcn/ui |
| State Management | Redux Toolkit + RTK Query |
| Backend | Node.js + NestJS |
| Database | PostgreSQL (PostGIS) |
| ORM | Prisma |
| Cache | Redis (Upstash) |
| Auth | JWT (access + refresh) + bcrypt |
| OTP / SMS | MSG91 |
| File Storage | Cloudinary |
| Real-time | Socket.io |
| Push Notifications | Firebase Cloud Messaging (FCM) |
| Maps | Google Maps JavaScript API |
| Payments | Razorpay |
| AI | Anthropic Claude API |
| API Docs | Swagger (via @nestjs/swagger) |
| Logging | Pino (via nestjs-pino) |
| Containerisation | Docker + docker-compose |
| Container Registry | Azure Container Registry |
| Backend Hosting | Azure App Service (B1) |
| Frontend Hosting | Azure Static Web Apps |
| Database Hosting | Neon (PostgreSQL) |
| CI/CD | GitHub Actions |
| Monitoring | Azure Application Insights |

---

## Key Features

### For Service Receivers
- Browse verified student helpers by skill, location, and rating
- Book instantly or schedule in advance
- Track helper location in real time on Google Maps
- Pay securely via Razorpay with escrow protection
- Review and rate after every completed job

### For Student Helpers
- Create a verified profile with skills, availability, and portfolio
- AI-generated bio writer — type 2 lines, get a professional profile
- Accept or decline incoming booking requests
- Navigate to receiver location with live directions
- Get paid automatically after job completion

### Platform
- Uber-style matching engine using geohashing and PostGIS
- Booking state machine (REQUESTED → ASSIGNED → EN_ROUTE → IN_PROGRESS → COMPLETED)
- Escrow payment model — funds held until job is complete
- KYC verification for all student helpers
- AI-powered review sentiment filter to protect platform trust
- Admin dashboard for KYC approval, disputes, and analytics

---

## Documentation

| Document | Description |
|---|---|
| [Problem Statement](docs/PROBLEM_STATEMENT.md) | Why GigSeva exists and the gap it fills |
| [Market Sizing](docs/MARKET_SIZING.md) | TAM/SAM/SOM for the India gig market |
| [User Personas](docs/USER_PERSONAS.md) | Student helper, service receiver, admin |


## Project Phases

| Phase | Description | Status |
|---|---|---|
| Phase 0 | Ideation, problem definition, market research | ✅ Complete |
| Phase 1 | Requirements — PRD, user stories, NFR, use cases | ✅ In Progress |
| Phase 2 | HLD — architecture, capacity estimation, ADRs | ⏳ Pending |
| Phase 3 | LLD — matching engine, FSM, payment flow, sequence diagrams | ⏳ Pending |
| Phase 4 | Database design — ER diagram, Prisma schema | ⏳ Pending |
| Phase 5 | Scaffolding — Docker, GitHub Actions, DevOps setup | ⏳ Pending |
| Phase 6 | Backend development — all NestJS modules | ⏳ Pending |
| Phase 7 | Frontend development — Next.js 14 | ⏳ Pending |
| Phase 8 | Testing — unit, integration, E2E, load | ⏳ Pending |
| Phase 9 | Deployment — Azure production setup | ⏳ Pending |
| Phase 10 | AI features integration | ⏳ Pending |
| Phase 11 | Repo polish — final documentation | ⏳ Pending |

---

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for branch naming conventions, commit format, PR process, and code style guide.

This project uses conventional commits:
```
feat:     new feature
fix:      bug fix
docs:     documentation changes
chore:    tooling, config, dependencies
test:     adding or updating tests
refactor: code restructure without behaviour change
```

---

## License

MIT License — see [LICENSE](LICENSE) for details.

---

<div align="center">

**Built in public · Follow the journey**

[LinkedIn](https://linkedin.com/in/amirrazvi8) · [GitHub](https://github.com/amirrazvi/gigseva)

*Currently in active development — star the repo to follow along*

</div>
