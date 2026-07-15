# Sleep — Circadian Reset (MVP)

Browser-based sleep tracker focused on **shifting late schedules earlier**, not just logging hours.

Stack: **React + TypeScript + Vite**, local-first (`localStorage`), no backend.

## Docs

- [../MRD.md](../MRD.md) — market / product framing  
- [../PRD.md](../PRD.md) — requirements for this MVP  

## Develop

```bash
cd web
npm install
npm run dev
```

Open the URL Vite prints (usually `http://localhost:5173`).

## Scripts

| Command | Purpose |
| ------- | ------- |
| `npm run dev` | Local dev server |
| `npm run build` | Typecheck + production build |
| `npm run preview` | Serve production build |
| `npm test` | Plan-engine unit tests |

## Features (MVP)

- Onboarding: baseline schedule → goal → pace
- Home: tonight’s bed target, wind-down, wake target
- **Wind down** (log planned bedtime, then put phone away) / **Just woke up**
- Phase plan: advance earlier after consecutive on-plan nights; hold after late nights
- History: 7/14-day chart, summary, session list
- Settings: pace, windows, goals, export JSON/CSV, reset

## Data

All data stays in this browser under `localStorage` key `sleep-tracker:v1`. Export from Settings before clearing site data.
