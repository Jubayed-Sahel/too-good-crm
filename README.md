# Too Good CRM

One CRM, three experiences: a React web workspace, a native Android app, and a Django REST API for vendors, employees, and clients.

> **Fork notice:** This is a personal fork of [prosk67/too-good-crm](https://github.com/prosk67/too-good-crm). Credit for the original application and history belongs to the upstream project and its contributors.

## What is inside?

- Customer, lead, deal, pipeline, employee, vendor, order, payment, activity, and issue management
- Multi-organization accounts with role-based permissions and audit logs
- Client, employee, and vendor dashboards
- Real-time messaging and presence with Pusher
- Jitsi/8x8 video calls, Telegram linking, Linear issue sync, and Gemini-assisted chat
- Matching web and Android clients backed by the same API

## Architecture

```mermaid
flowchart LR
    W[React + TypeScript\nWeb App] -->|REST / JWT| API[Django REST Framework]
    A[Kotlin + Compose\nAndroid App] -->|Retrofit / JWT| API
    API --> DB[(SQLite development DB)]
    API --> R[RBAC + Organizations]
    API --> P[Pusher Realtime]
    API --> J[Jitsi / 8x8 Calls]
    API --> I[Linear + Telegram + Gemini]
    R --> C[Vendor / Employee / Client views]
```

## Stack

| Layer | Main technologies |
| --- | --- |
| Web | React 19, TypeScript, Vite, Chakra UI, Tailwind, React Query, Zod |
| Mobile | Kotlin, Jetpack Compose, Retrofit, Coroutines, Pusher, Jitsi SDK |
| Backend | Django 5, Django REST Framework, JWT, Channels |
| Data | SQLite in the current development configuration |

## Run locally

### 1. Backend

```bash
cd shared-backend
python -m venv .venv
# Windows: .venv\Scripts\activate
# Linux/macOS: source .venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
python scripts/seed/comprehensive_seed_data.py   # optional demo data
python manage.py runserver
```

API: `http://127.0.0.1:8000/api/`

### 2. Web app

```bash
cd web-frontend
cp .env.example .env
npm install
npm run dev
```

Web app: `http://localhost:5173`

### 3. Android app

Open `app-frontend/` in Android Studio, set `BACKEND_URL` in `gradle.properties`, sync Gradle, and run on Android 7.0+ (API 24). Use `10.0.2.2` for a backend running on the emulator host, or your computer's LAN address for a physical phone.

## Repository map

```text
shared-backend/   Django models, serializers, viewsets, services and tests
web-frontend/     React pages, feature modules, API services and design system
app-frontend/     Compose screens, ViewModels, repositories and API clients
PRD.pdf           Product requirements
database_schema.sql
```

## Before production

This repository contains development defaults and third-party integration settings. Move every secret to environment variables, rotate any committed development credential, restrict CORS/network-security rules, use a production database and Channels backend, and review the authentication/RBAC paths before deployment.

Fork maintained for study and experimentation by [Jubayed Ahmed Sahel](https://github.com/Jubayed-Sahel).
