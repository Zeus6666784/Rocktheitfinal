# Learnify

![React + Vite](https://img.shields.io/badge/React%20%2B%20Vite-305B86?style=flat-square) ![Express + MongoDB](https://img.shields.io/badge/Express%20%2B%20MongoDB-397251?style=flat-square)

A learning management system that takes a student from choosing a course to earning a downloadable certificate. The full-stack versions connect video lessons and progress tracking to a persistent student record.

```mermaid
flowchart LR
    A[Browse courses] --> B[Enroll]
    B --> C[Watch lessons]
    C --> D[Track progress]
    D --> E[Download certificate]
```

## Which version am I looking at?

| In your checkout | What you can explore |
| --- | --- |
| `client/` and `docs/` | Early React interface with demonstration pages, lesson navigation, and shared components |
| `client/`, `server/`, and `docs/` | Full-stack system with an Express API and MongoDB persistence |

## Run locally

Use Node.js and npm. For a full-stack checkout, start a MongoDB database first.

1. In `client/`, copy `.env.example` to `.env`. Set `VITE_API_URL` to the backend address, normally `http://localhost:5000/api`.
2. If your checkout includes `server/`, copy its environment example to `.env`, configure `MONGODB_URI` and `JWT_SECRET`, then run `npm install` and `npm run dev` there.
3. In a second terminal, run `npm install` and `npm run dev` in `client/`. Open the URL printed by Vite.

**Explore the code** · [System overview](docs/SYSTEM.md) · [API contract](docs/API.md) · [Database design](docs/DATABASE.md)

Run `npm run build` in `client/` to build the interface. Server test commands are listed in the server package manifest in versions that provide them.
