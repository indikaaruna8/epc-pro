# EPC Pro – Energy Performance Platform

![PHP](https://img.shields.io/badge/PHP-8.5-777BB4?style=flat-square&logo=php)
![Symfony](https://img.shields.io/badge/Symfony-8.1-black?style=flat-square&logo=symfony)
![React](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=flat-square&logo=typescript)
![Docker](https://img.shields.io/badge/Docker-Containerized-2496ED?style=flat-square&logo=docker)

A modern full-stack platform designed for managing **Energy Performance services** with a scalable architecture and clean developer experience.

This repository acts as the **public showcase and documentation layer** of the project.

> Frontend and Backend implementation repositories remain private.

---

## Overview

EPC Pro is built to support energy performance workflows with a modern architecture focused on:

- High performance user experience
- Modular backend services
- Secure API communication
- Internationalization support
- Scalable deployment architecture
- Maintainable codebase for long-term growth

---

## Architecture

```text
                    ┌──────────────────┐
                    │   Public Client  │
                    └────────┬─────────┘
                             │
                             ▼
                ┌─────────────────────────┐
                │ React + TypeScript SPA  │
                │ (Private Repository)    │
                └────────┬────────────────┘
                         │ REST API
                         ▼
                ┌─────────────────────────┐
                │ Symfony Backend API     │
                │ (Private Repository)    │
                └────────┬────────────────┘
                         │
          ┌──────────────┼──────────────┐
          ▼              ▼              ▼
    PostgreSQL      Queue Workers    Email Services
```

---

## Tech Stack

### Frontend (Private)

| Technology | Purpose |
|------------|---------|
| React | UI |
| TypeScript | Type Safety |
| TanStack Router | Routing |
| React Hook Form | Forms |
| Tailwind CSS | Styling |
| i18next | Internationalization |
| Axios | API Communication |

---

### Backend (Private)

| Technology | Purpose |
|------------|---------|
| Symfony | API Framework |
| PHP | Backend Runtime |
| Doctrine ORM | Data Layer |
| Messenger | Async Processing |
| Mailer | Notifications |
| Validator | Request Validation |
| Docker | Local Development |

---

## Core Features

### Public Website
- Service information
- Contact system
- SEO optimized pages
- Responsive UI

### Administration
- Secure authentication
- User management
- Content management
- System configuration

### Platform Capabilities
- REST API architecture
- Form validation
- Email notifications
- Multi-language support
- Background processing
- Containerized development

---

## Repository Structure

```text
epc-pro-public/
│
├── docs/
│   ├── architecture/
│   ├── screenshots/
│   └── api-overview/
│
├── README.md
└── LICENSE
```

---

## Screenshots

> Screenshots and demos can be added here.

### Homepage
![Homepage](docs/screenshots/homepage.png)
### Admin Dashboard
![Coming Soon](docs/screenshots/admin.jpg)

---

## Development Philosophy

This project follows:

- Clean Architecture principles
- Separation of concerns
- API-first design
- Strong typing
- Reusable UI patterns
- Scalable deployment workflows

---

## Why This Project Exists

This project demonstrates practical experience in:

- Designing full-stack systems
- Building maintainable APIs
- Creating production-ready frontend applications
- Structuring scalable applications
- Delivering business-oriented solutions

---

## About Me

Full Stack Developer specializing in:

- PHP
- Symfony
- Laravel
- React
- Vue.js
- TypeScript
- Docker
- API Architecture

With **20+ years of software engineering experience** building scalable web applications and business platforms.

---

## Contact

If you're interested in collaboration, consulting, or opportunities:

📧 hr.indikaaruna@gmail.com
<!-- 🌍 your-portfolio.com   -->
💼 [LinkedIn Profile](https://www.linkedin.com/in/indika-aruna/)  

---

## License

This repository is published for portfolio and demonstration purposes.

All implementation details remain private.

git submodule add git@github.com:indikaaruna8/epc-admin.git symfony

git submodule add git@github.com:indikaaruna8/epc.git react