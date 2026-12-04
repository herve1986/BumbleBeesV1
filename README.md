# 🐝 Bumblebees — Official Band Website

![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5.6-3178C6?logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-7-646CFF?logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?logo=tailwindcss&logoColor=white)
![Vercel](https://img.shields.io/badge/Deployed_on-Vercel-000000?logo=vercel&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)

Single-page showcase website for **Bumblebees**, a rock band that plays rock legends.
Visitors can discover the band, check upcoming concerts, browse the repertoire and the photo gallery, and send a message.
Band members manage all of that content from a private admin area — no code, no redeploy.

This repository contains the **frontend** (React + Vite).
The REST API lives in a separate repository: **[BumbleBeesBackEnd](https://github.com/herve1986/BumbleBeesBackEnd)** *(update the link if the repository name differs)*.

---

## Table of contents

- [Goal of the project](#goal-of-the-project)
- [Features](#features)
- [Tech stack](#tech-stack)
- [Architecture](#architecture)
- [Project structure](#project-structure)
- [API consumed by the frontend](#api-consumed-by-the-frontend)
- [Environment variables](#environment-variables)
- [Getting started](#getting-started)
- [Available scripts](#available-scripts)
- [Deployment (100 % free tiers)](#deployment-100--free-tiers)
- [Authentication and admin area](#authentication-and-admin-area)
- [Design system](#design-system)
- [Security notes](#security-notes)
- [Possible improvements](#possible-improvements)
- [Author](#author)
- [License](#license)

---

## Goal of the project

A band needs an online presence that it can **keep up to date by itself**.
The goal of this project is to provide:

1. A **public showcase website** with a strong visual identity (dark, honeycomb, amber gold — inspired by the band's logo).
2. A **private back-office** so the band can publish concert dates, edit its repertoire and manage photos without touching the code.
3. A **realistic full-stack architecture** (SPA + REST API + SQL database + object storage) that runs entirely on **free hosting tiers**.

It is also a personal learning project: typed React frontend, JWT authentication, file upload, API consumption, and deployment of a multi-service application.

---

## Features

### Public website (`/`)

| Section | Description |
|---|---|
| **Hero** | Landing banner with the band's logo and tagline. |
| **The Band** (`#about`) | Presentation of the band and its universe. |
| **Concerts** (`#concerts`) | List of upcoming dates (city, address, date, time), loaded live from the API. |
| **Repertoire** (`#setlist`) | Select a group/artist to display its songs. |
| **Gallery** (`#gallery`) | Photo gallery served from the API (images stored in object storage). |
| **Contact** (`#contact`) | Contact form (name, email, message) that sends an email through EmailJS — no backend call needed. |

Other details: sticky responsive navbar with smooth anchor navigation, mobile menu, fade-in animations (Framer Motion), hexagonal background pattern and grunge overlay, loading and error states on every API call, error boundary, custom 404 page.

### Admin area (`/login` → `/admin`)

- **Login** with username + password (JWT returned by the API).
- **Concerts tab** — create, edit and delete concert dates.
- **Repertoire tab** — create, edit and delete groups and their songs.
- **Gallery tab** — upload several images at once (validation + 10 MB limit per file), rename and delete.
- Automatic redirect to `/login` when no token is present; **Log out** button.

---

## Tech stack

**Frontend (this repository)**

- [React 19](https://react.dev/) + [TypeScript](https://www.typescriptlang.org/)
- [Vite 7](https://vite.dev/) — dev server and build
- [Tailwind CSS 4](https://tailwindcss.com/) + [Radix UI](https://www.radix-ui.com/) primitives (shadcn/ui-style components)
- [Wouter](https://github.com/molefrog/wouter) — lightweight client-side routing
- [Framer Motion](https://www.framer.com/motion/) — animations
- [EmailJS](https://www.emailjs.com/) — contact form emails
- [Lucide](https://lucide.dev/) icons, [Sonner](https://sonner.emilkowal.ski/) toasts,
 [React Hook Form](https://react-hook-form.com/) + [Zod](https://zod.dev/)
- [pnpm](https://pnpm.io/) as package manager

**Backend and infrastructure (separate repository / services)**

- **API:** Python / FastAPI, deployed on **Render** (free tier)
- **Database:** **Turso** (libSQL / SQLite, free tier)
- **Image storage:** **Cloudflare R2** (the image URL is stored in the Turso database)
- **Frontend hosting:** **Vercel** (free Hobby tier)

---

## Architecture

```mermaid
flowchart LR
    V([Visitor / Band member]) -->|HTTPS| FE[Frontend SPA<br/>React + Vite<br/><b>Vercel</b>]
    FE -->|REST + JWT| API[FastAPI API<br/><b>Render</b>]
    API -->|libSQL| DB[(Turso database)]
    API -->|upload / public URLs| R2[(Cloudflare R2<br/>images)]
    FE -.->|contact form| EJS[EmailJS]
```

- The frontend is a **static SPA**: it is built once and served by Vercel's CDN. All dynamic data comes from the API through `VITE_API_URL`.
- Public pages call **read-only** endpoints without authentication.
- Admin pages call the same API with an `Authorization: Bearer <token>` header (see [`client/src/lib/api.tsx`](client/src/lib/api.tsx)).
- Images are uploaded to the API, which stores the file in R2 and saves its URL in Turso.

---

## Project structure

```
BumbleBeesV1/
├── client/
│   ├── index.html                # HTML entry, Google Fonts
│   ├── public/images/            # Logo and static images
│   └── src/
│       ├── App.tsx               # Routes: /, /login, /admin, 404
│       ├── main.tsx
│       ├── const.ts              # API_URL (from VITE_API_URL)
│       ├── lib/api.tsx           # authFetch(): fetch wrapper adding the JWT
│       ├── pages/
│       │   ├── Home.tsx          # Assembles all public sections
│       │   ├── login.tsx         # Admin login form
│       │   ├── admin.tsx         # Admin dashboard (3 tabs, route guard)
│       │   └── NotFound.tsx
│       ├── components/
│       │   ├── hero.tsx · about.tsx · concert.tsx
│       │   ├── setList.tsx · gallery.tsx · contact.tsx
│       │   ├── concertAdmin.tsx · setListAdmin.tsx · galleryAdmin.tsx
│       │   ├── layout/           # navbar, footer
│       │   └── ui/               # button, card, tooltip, FadeIn, HexPattern, GrungeOverlay…
│       └── contexts/ThemeContext.tsx
├── shared/const.ts
├── patches/                      # pnpm patch for wouter
├── vercel.json                   # SPA rewrite (all routes → index.html)
├── vite.config.ts
├── tsconfig.json
└── package.json
```

---

## API consumed by the frontend

Base URL: `VITE_API_URL`. 🔒 = requires `Authorization: Bearer <JWT>`.

| Resource | Endpoint | Access | Used by |
|---|---|---|---|
| Auth | `POST /auth/login` — body `{ "firstname", "password" }` → `{ "access_token" }` | public | Login page |
| Concerts | `GET /concerts/` | public | Concerts section |
| Concerts | create · update `/concerts/{id}` · `DELETE /concerts/{id}` | 🔒 | Concerts admin |
| Groups | `GET /groups/` | public | Repertoire section |
| Groups | create · update `/groups/{id}` · `DELETE /groups/{id}` | 🔒 | Repertoire admin |
| Songs | `GET /musics/group/{group_id}` | public | Repertoire section |
| Songs | create · update `/musics/{id}` · `DELETE /musics/{id}` | 🔒 | Repertoire admin |
| Images | `GET /images/` | public | Gallery section |
| Images | `POST /images/` (multipart: `title`, `file`) · `PUT /images/{id}` · `DELETE /images/{id}` | 🔒 | Gallery admin |

**Data shapes used by the UI**

```ts
Concert { id: number; address: string | null; city: string;
          date_concert: string | null; time_concert: string | null }
Group   { id: number; name: string }
Music   { id: number; title: string; group_id: number }
Image   { id: number; title: string; url: string }
```

---

## Environment variables

Vite only exposes variables prefixed with `VITE_` to the browser — **never put a secret in them**.

| Variable | Required | Description | Example |
|---|---|---|---|
| `VITE_API_URL` | ✅ | Base URL of the backend API, **without trailing slash** | `http://localhost:8000` (dev) · `https://your-api.onrender.com` (prod) |

Create a `.env.local` file at the root for local development:

```env
VITE_API_URL=http://localhost:8000
```

For production, define `VITE_API_URL` in **Vercel → Project → Settings → Environment Variables**.

---

## Getting started

### Prerequisites

- **Node.js** 20.19+ (or 22+)
- **pnpm** (`npm install -g pnpm`, or `corepack enable`)
- The **backend running locally** (see the BumbleBeesBackEnd repository), or the URL of the deployed API

### Installation

```bash
git clone https://github.com/herve1986/BumbleBeesV1.git
cd BumbleBeesV1
pnpm install
```

### Run in development

```bash
echo "VITE_API_URL=http://localhost:8000" > .env.local
pnpm dev
```

The site is available at <http://localhost:3000>.

> The backend must allow the frontend origin in its **CORS** configuration (`http://localhost:3000` in development, your Vercel domain in production).

### Production build

```bash
pnpm build      # outputs static files to dist/public
pnpm preview    # serves the build locally
```

---

## Available scripts

| Script | Description |
|---|---|
| `pnpm dev` | Start the Vite dev server (port 3000) |
| `pnpm build` | Build the static site into `dist/public` |
| `pnpm preview` | Preview the production build locally |
| `pnpm check` | Type-check with TypeScript (`tsc --noEmit`) |
| `pnpm format` | Format the code with Prettier |

---

## Deployment (100 % free tiers)

The whole stack runs on free plans. Deploy in this order: **database → API → frontend**.

### 1. Database — Turso

1. Create a database on [turso.tech](https://turso.tech/) (free plan).
2. Generate an auth token and note the database URL (`libsql://…`).
3. These two values go into the **backend** environment variables (`TURSO_DATABASE_URL`, `TURSO_AUTH_TOKEN`) — never in this frontend.

### 2. Images — Cloudflare R2

1. Create a bucket (e.g. `bumblebees`) and enable public access to it (public development URL or a custom domain).
2. Provide the R2 credentials and the public URL to the backend through its environment variables.

### 3. API — Render

1. Create a **Web Service** on [render.com](https://render.com/) from the backend repository (free instance type).
2. Add the backend environment variables (Turso, R2, JWT secret, allowed CORS origins…).
3. Copy the public URL of the service (`https://….onrender.com`).

> ⏳ Free Render services **spin down when idle**: the first request after a period of inactivity can take a while. The site displays loading states while waiting; a short delay on the first visit is expected.

### 4. Frontend — Vercel

1. Import this GitHub repository on [vercel.com](https://vercel.com/) (Hobby plan).
2. Framework preset: **Vite**. Build command: `pnpm build`. Output directory: `dist/public`.
3. Add the environment variable `VITE_API_URL` = the Render URL (no trailing slash).
4. Deploy. [`vercel.json`](vercel.json) rewrites every route to `index.html`, so `/admin` and `/login` also work on page refresh.
5. Add the Vercel domain (e.g. `https://your-project.vercel.app`) to the **CORS allowed origins** of the backend, then redeploy the API.

Every `git push` to the main branch triggers a new frontend deployment automatically.

> Free-tier quotas and limits change over time — check the current pricing pages of Vercel, Render, Turso and Cloudflare before relying on them.

---

## Authentication and admin area

1. The login form sends `firstname` and `password` to `POST /auth/login`.
2. The API returns a **JWT**, stored in `sessionStorage` under `access_token` (it disappears when the tab is closed).
3. `authFetch()` automatically adds `Authorization: Bearer <token>` to every admin request.
4. `/admin` checks that a token exists and redirects to `/login` otherwise. **This is only a UX guard**: the real protection is on the API, which must verify the token and the user's role on every create / update / delete route.

---

## Design system

The visual identity ("**Dark Honeycombs Rock**", see [`ideas.md`](ideas.md)) is built around the band's logo.

| Token | Value |
|---|---|
| Charcoal background | `#2d2d2d` / `#3d3d3d` |
| Deep black | `#111111` / `#1a1a1a` |
| Signature amber gold | `#e8a820` |
| Off-white text | `#f5f0e8` |
| Rock red accent | `#c0392b` |

Typography: **Playfair Display** (titles), **Oswald** (body), **Special Elite** (typewriter / fanzine accents).
Recurring elements: hexagonal patterns, thin golden lines, ★ separators, grain/grunge texture.

---

## Security notes

- Never commit `.env` / `.env.local` files or any secret. Only `VITE_API_URL` (a public URL) is used by the frontend.
- The JWT is kept in `sessionStorage`: keep the code free of XSS vectors and prefer short token lifetimes on the API side.
- Authorisation must be enforced **server-side**; hiding the admin UI is not a security measure.
- EmailJS identifiers used by the contact form are public by design. Restrict the allowed domains in your EmailJS dashboard to prevent abuse, and consider moving the identifiers to `VITE_` environment variables.

---

## Possible improvements

- Move the EmailJS identifiers to environment variables.
- Automated tests (Vitest is already installed) and a CI workflow (type-check + build on every push).
- Optimised images (resizing / WebP) and lazy loading in the gallery.
- Past concerts archive, ticket or event links on each concert.
- Multi-language support (FR / EN).
- Refresh-token strategy or `HttpOnly` cookie authentication.

---

## Author

**Hervé Vandendrisse** — junior full stack developer
🌐 [hervevandendrisse.com](https://hervevandendrisse.com) · 🐙 [github.com/herve1986](https://github.com/herve1986)

---

## License

Released under the **MIT License** (see `package.json`). Add a `LICENSE` file at the root of the repository if you want GitHub to display it.

The band's name, logo and photos remain the property of Bumblebees.
