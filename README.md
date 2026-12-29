<h1 align="center">Vertical Reel Hub</h1>

<p align="center">An open-source vertical micro-drama distribution platform: drama CMS, H5 web app, and Flutter app on one FastAPI backend.</p>

<p align="center">
  <a href="https://github.com/mukeshkumarpatel108/vertical-reel-hub"><img src="https://img.shields.io/github/stars/mukeshkumarpatel108/vertical-reel-hub?style=social" alt="GitHub stars"></a>
  <a href="https://github.com/mukeshkumarpatel108/vertical-reel-hub"><img src="https://img.shields.io/github/last-commit/mukeshkumarpatel108/vertical-reel-hub" alt="Last commit"></a>
  <a href="https://github.com/mukeshkumarpatel108/vertical-reel-hub/issues"><img src="https://img.shields.io/github/issues/mukeshkumarpatel108/vertical-reel-hub" alt="Open issues"></a>
  <a href="https://github.com/mukeshkumarpatel108/vertical-reel-hub"><img src="https://img.shields.io/github/languages/top/mukeshkumarpatel108/vertical-reel-hub" alt="Top language"></a>
</p>

---

## Table of Contents

- [Introduction](#introduction)
- [What it does](#what-it-does)
- [Features](#features)
- [Tech stack](#tech-stack)
- [Quick start / Installation](#quick-start--installation)
- [Usage](#usage)
- [Configuration](#configuration)
- [Project structure](#project-structure)
- [Development](#development)
- [Contributing](#contributing)
- [License](#license)
- [Provenance and credits](#provenance-and-credits)

## Introduction

Vertical Reel Hub is a source-available repository for running a short-drama (vertical micro-drama) distribution service. Content providers upload series, the platform reviews and publishes them, and viewers unlock episodes through free episodes, coin balances, or memberships. The codebase includes a FastAPI backend, a React admin console, a Flutter mobile app, and a single-file command-line tool.

The repository is a mirror of [`xuliang2024/minitv`](#provenance-and-credits). Its git history has been re-authored under this owner; see [Provenance and credits](#provenance-and-credits).

## What it does

- Lets operators manage series, episodes, tags, and home-page layout from an admin console.
- Lets content suppliers (a separate role) create series, upload episodes, and submit them for review, with a read-only settlement statement.
- Serves playback through Bunny Stream HLS with signed URLs, or a local stub mode for development.
- Handles payments through Stripe Checkout and webhooks, and tracks a coin ledger for episode unlocks.
- Exposes a public API used by the H5 and Flutter clients, with interactive API docs served at `/docs`.

## Features

**Content and playback**

- Series, episode, tag, and home-page layout management, including scheduled publishing and batch upload
- Bunny Stream transcoding with HLS playback, multiple quality levels, and resume-from-position
- Episode access control: free episodes, per-episode coin prices, and membership benefits

**Monetization and growth**

- Stripe Checkout memberships, supporting auto-renewing subscriptions and one-time time packs, switchable in the admin console
- Append-only coin ledger with a materialized balance; spending endpoints are idempotent
- 7-day check-in ladder, daily tasks, and binding rewards, configurable in the admin console and effective from a set date

**Operations and collaboration**

- Episode comments with asynchronous AI moderation through an OpenAI-compatible endpoint (keys stored encrypted in the admin console)
- Role-based access control for admin console staff (operations, finance, administrator)
- API keys and a command-line tool, plus an audit log
- Dashboard metrics, finance orders, and monthly settlement statements

## Tech stack

| Layer | Choice |
| --- | --- |
| Backend | FastAPI, SQLAlchemy 2, Alembic, psycopg3, PyJWT |
| Data | PostgreSQL 16, Redis 7 |
| Admin console | React 18, TypeScript 5, Vite 5, Ant Design 5 |
| Mobile app | Flutter (Dart SDK 3.13+), iOS and Android |
| Media | Bunny Stream (HLS), Bunny Storage and Optimizer (covers, subtitles) |
| Payments | Stripe Checkout and Webhooks |
| Email | Resend |

## Quick start / Installation

### Prerequisites

- Python **3.11+**
- Node.js **18+**
- PostgreSQL and Redis, either locally or in containers
- Optional: Flutter 3.x (only needed for the mobile app)

### 1. Clone and prepare the environment file

```bash
git clone https://github.com/mukeshkumarpatel108/vertical-reel-hub.git
cd vertical-reel-hub
cp .env.example .env
```

`.env.example` sets `BUNNY_MODE=fake` by default, so playback and covers use local stubs and the API and admin console run without any external keys.

### 2. Start PostgreSQL and Redis

The upstream project ships a `docker-compose.yml` for local PostgreSQL and Redis. That file is not among this mirror's tracked files, so start your own PostgreSQL 16 and Redis 7 instances and point `.env` at them.

### 3. Install backend dependencies and create the schema

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r backend/requirements.txt

cd backend && alembic upgrade head && cd ..
```

### 4. Start the API

```bash
.venv/bin/uvicorn app.main:app --app-dir backend --host 127.0.0.1 --port 18110
```

Health check:

```bash
curl http://127.0.0.1:18110/health
```

### 5. Start the admin console

```bash
cd admin
npm install
npm run dev        # serves on http://127

<!-- opensourceads:start -->
<a href="https://opensourceads.com/go/mukeshkumarpatel108/vertical-reel-hub"><picture><source media="(max-width: 1011px)" srcset="https://opensourceads.com/api/widget/mukeshkumarpatel108/vertical-reel-hub/card.svg?theme=light&part=stats&layout=mobile&strip=1" width="480"><source media="(max-width: 1199px)" srcset="https://opensourceads.com/api/widget/mukeshkumarpatel108/vertical-reel-hub/card.svg?theme=light&part=stats&layout=wide&strip=1" width="100%"><img align="top" width="70.93%" alt="mukeshkumarpatel108/vertical-reel-hub star, fork and clone history" src="https://opensourceads.com/api/widget/mukeshkumarpatel108/vertical-reel-hub/card.svg?theme=light&part=stats&layout=side&strip=1"></picture></a><a href="https://opensourceads.com/go/mukeshkumarpatel108/vertical-reel-hub"><picture><source media="(max-width: 1011px)" srcset="https://opensourceads.com/api/widget/mukeshkumarpatel108/vertical-reel-hub/card.svg?theme=light&part=ad&layout=mobile&strip=1" width="480"><source media="(max-width: 1199px)" srcset="https://opensourceads.com/api/widget/mukeshkumarpatel108/vertical-reel-hub/card.svg?theme=light&part=ad&layout=wide&strip=1" width="100%"><img align="top" width="29.06%" alt="mukeshkumarpatel108/vertical-reel-hub sponsor" src="https://opensourceads.com/api/widget/mukeshkumarpatel108/vertical-reel-hub/card.svg?theme=light&part=ad&layout=side&strip=1"></picture></a><a href="https://opensourceads.com"><picture><source media="(max-width: 1011px)" srcset="https://opensourceads.com/api/widget/mukeshkumarpatel108/vertical-reel-hub/card.svg?theme=light&part=footer&layout=mobile&strip=1" width="480"><source media="(max-width: 1199px)" srcset="https://opensourceads.com/api/widget/mukeshkumarpatel108/vertical-reel-hub/card.svg?theme=light&part=footer&layout=wide&strip=1" width="100%"><img align="top" width="100%" alt="Powered by OpenSourceAds" src="https://opensourceads.com/api/widget/mukeshkumarpatel108/vertical-reel-hub/card.svg?theme=light&part=footer&layout=side&strip=1"></picture></a>
<!-- opensourceads:end -->
