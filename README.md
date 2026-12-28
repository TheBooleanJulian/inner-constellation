<p align="center"><img src=".github/assets/hero.png" alt="Inner Constellation: A single-page interview app that builds a personal &quot;second brain&quot; document across ten life domains, visualized as a constellation" width="100%"></p>

<div align="center">

# Inner Constellation

**A private, multi-user interview app that builds a personal "inner constellation" document across ten life domains.**

![Node.js](https://img.shields.io/badge/-Node.js-339933?logo=node.js&logoColor=white)
![Express](https://img.shields.io/badge/-Express-000000?logo=express&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/-PostgreSQL-4169E1?logo=postgresql&logoColor=white)

<!-- tbj:badges:start · managed by thebooleanjulian-brand — edits inside are overwritten -->
[![License](https://img.shields.io/badge/license-AGPLv3%20%2F%20Commercial-00E5FF)](LICENSE)
[![thebooleanjulian.dev](https://img.shields.io/badge/by-thebooleanjulian.dev-05060D)](https://thebooleanjulian.dev)
<!-- tbj:badges:end -->

</div>

---

## What it does

Inner Constellation is a private, multi-user interview app: it asks you structured questions across ten life domains and builds up a personal document, visualized as a constellation. Each user's document is private to their account — it lives in Postgres, not on disk, and is only ever served to a logged-in session. An Anthropic-powered proxy drives the interview engine server-side, so the API key never reaches the client.

## Features

- Email + password signup/login/logout with JWT cookie sessions
- Per-user document state stored as JSONB in Postgres, isolated per account
- Constellation-style visualization of the inner-constellation document across ten life domains
- Server-side Anthropic proxy for the interview engine — API key never exposed to the client
- Database schema (`users`, `profiles`) applied automatically on boot

## Tech Stack

| Layer | Choice |
|---|---|
| Backend | Node.js + Express |
| Auth | bcrypt + JWT (cookie session) |
| Database | PostgreSQL (JSONB per-user document state) |
| AI | Claude API (Anthropic), server-side proxy |
| Frontend | Single-file HTML (`public/inner-constellation.html`) |

## Screenshots

Shown with a demo profile.

![Ten life domains arranged around the centre, brighter where more has been recorded](docs/screenshots/constellation.png)

![The compiled document open beside the constellation](docs/screenshots/document.png)

## Quick Start

```bash
git clone https://github.com/TheBooleanJulian/inner-constellation
cd inner-constellation
npm install
cp .env.example .env   # fill in DATABASE_URL, JWT_SECRET, ANTHROPIC_API_KEY
npm start
```

Requires a Postgres database reachable at `DATABASE_URL`.

## Configuration

| Variable | Required | Description |
|---|---|---|
| `DATABASE_URL` | Yes | Postgres connection string |
| `JWT_SECRET` | Yes | Any long random string, used to sign session JWTs |
| `ANTHROPIC_API_KEY` | Yes | Anthropic Claude API key for the interview engine |

## Project Structure

```
inner-constellation/
|-- server.js               # Express app: auth, per-user state API, Anthropic proxy
|-- db/init.sql              # users + profiles (per-user JSONB) tables, applied on boot
|-- public/inner-constellation.html # frontend: login/signup + the constellation app
|-- package.json
`-- .env.example
```

## Hosting on Zeabur

1. Attach a **Postgres** plugin to the project; Zeabur will provide a `DATABASE_URL` — wire it into this service's environment variables.
2. Set `JWT_SECRET` (any long random string) and `ANTHROPIC_API_KEY` in the service's environment variables.
3. Zeabur detects the Node app via `package.json` and runs `npm start`.

No static hosting / GitHub Pages — this needs a real backend process to keep documents private per-user.

## Status / Roadmap

- [x] Email/password auth with JWT cookie sessions
- [x] Per-user, Postgres-backed document storage
- [x] Constellation-style visualization
- [x] Server-side Anthropic proxy for the interview engine
- [ ] Password reset flow
- [ ] Export/download of a user's own document

## Changelog

- **2026-10-27** — Renamed from Second Brain to Inner Constellation (repo, package, page and prompt wording).
- **2026-07-04** — Converted to a multi-user app with private, per-account storage
- **2026-07-04** — Initial release: second-brain constellation app

<!-- tbj:license:start · managed by tbj-brand — edits inside are overwritten -->
## License

This project is dual licensed.

- **Community Edition** — [GNU Affero General Public License v3 (AGPLv3)](LICENSE). Free to use, modify, and self-host. If you distribute a modified version or run it as a network service, you must make the corresponding source available.
- **Commercial License** — for organisations that want to embed, modify, or distribute this software without AGPLv3's obligations. See [COMMERCIAL-LICENSE.md](COMMERCIAL-LICENSE.md).
<!-- tbj:license:end -->

<!-- tbj:footer:start · managed by thebooleanjulian-brand — edits inside are overwritten -->
---

<div align="center">
<sub>Built by <a href="https://github.com/TheBooleanJulian">@TheBooleanJulian</a> · <a href="https://thebooleanjulian.dev">thebooleanjulian.dev</a></sub>
</div>
<!-- tbj:footer:end -->
