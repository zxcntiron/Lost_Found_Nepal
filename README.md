# Lost & Found Network for Nepal

**Working name:** Khoj  
**Author:** lopiy  
**Status:** Week 1 — environment and map prototype  
**Approved:** December 2026 (supervisor review)

A structured, map-based network for recovering lost phones, documents, bags, pets and vehicles in Nepal. This repository is the first week of that project: Docker is set up, and a small web prototype shows reports on a Kathmandu Valley map.

It is a start, not the finished system. Accounts, the API, chat, image matching and verification tiers are still ahead. See [docs/week-1.md](docs/week-1.md) and [docs/architecture.md](docs/architecture.md).

## What works in this build

- Leaflet map on OpenStreetMap, centred on the Valley
- Sample lost and found reports (phones, documents, bags, pets, vehicles)
- Filters by kind, category, status and text
- A report form: click the map to pin a place inside Nepal
- A local “private detail” check (the hidden-detail idea from the proposal)
- English and Nepali labels
- Reports you add stay in the browser only

## What is not built yet

- Sign-up, OTP, JWT
- Node/Express API and MongoDB
- Private messages
- Match alerts and photo matching
- Moderator review and handover codes

## Run with Docker

Docker is the environment for this project. From the repository root:

```bash
docker compose up --build
```

Then open `http://localhost:8080`.

The Compose file runs the web app only. MongoDB is sketched in `docker-compose.yml` and left commented until the API exists.

Stop it with `Ctrl+C`, or `docker compose down`.

## Run without Docker

Needs Node.js 22.

```bash
npm ci
npm run dev
```

The dev server listens on port `8080`.

## Suggested first commit

```bash
git init
git add .
git commit -m "Week 1: Docker setup and Kathmandu map prototype"
```

## Layout

| Path | What it is |
| --- | --- |
| `src/` | The week-1 web app |
| `docs/week-1.md` | Progress note for this week |
| `docs/architecture.md` | Approved stack versus what is actually running |
| `Dockerfile`, `docker-compose.yml` | Environment setup |
| `scripts/`, `server/` | Tooling used by the hosted preview. FYP work is in `src/` and `docs/`. |

## Roadmap (from the approved proposal)

1. **Core platform** — accounts, reports, map search, private messaging
2. **Smart matching** — nearby alerts and photo similarity
3. **Trust and pilot** — verification tiers, moderation, Kathmandu Valley pilot

Match score, once the embedding service exists:

`image similarity + distance + date + category`
