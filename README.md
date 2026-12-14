# 📺 Episodle

**A daily TV-show guessing game.** Every day, everyone gets the same mystery episode. Guess the show from its screenshots in 6 tries or fewer.

🎮 **Play it:** [episodle.me](https://episodle.me)

![Next.js](https://img.shields.io/badge/Next.js-16-black?logo=next.js)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind-4-06B6D4?logo=tailwindcss&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Deploy-Cloudflare%20Pages-F38020?logo=cloudflare&logoColor=white)

---

## How to play

1. You see a still frame from a random episode of a popular TV series.
2. Type a show name. The search box autocompletes from TMDb.
3. A wrong guess unlocks another frame from the same episode, plus a hint: the air year after your 1st guess, the genre after your 3rd.
4. You get **6 guesses**. Share your result grid, keep your streak alive, and come back tomorrow.

## Features

- 🗓️ **Daily puzzle.** Seeded RNG means everyone gets the same puzzle each day. No database needed.
- 📚 **Archive.** Replay any past day at `/archive`.
- 🔥 **Streaks & stats.** Win distribution, current and best streak, kept in `localStorage`.
- 📤 **Share card.** A spoiler-free emoji grid, Wordle style.
- 🎞️ **~250 curated shows.** Each one checked to have enough episode stills.
- 🍪 **GDPR-friendly.** Cookie banner and privacy, terms and cookie pages.

## Tech stack

| Layer      | Choice                                                         |
| ---------- | -------------------------------------------------------------- |
| Framework  | [Next.js 16](https://nextjs.org) (App Router) + React 19       |
| Styling    | Tailwind CSS 4, Framer Motion, canvas-confetti, lucide-react   |
| Data       | [TMDb API](https://developer.themoviedb.org/), called **server-side only** |
| Hosting    | Cloudflare Pages via [OpenNext](https://opennext.js.org/cloudflare) |
| Quality    | ESLint (+ `eslint-plugin-security`), gitleaks pre-commit hook  |

## Project structure

```
app/
  page.tsx              # The game
  archive/              # Past puzzles
  api/puzzle/route.ts   # GET /api/puzzle?date=YYYY-MM-DD → daily puzzle
  api/search/route.ts   # GET /api/search?q=... → show autocomplete
  privacy/ terms/ cookies/ contact/
components/             # UI: GuessGrid, SearchBar, StatsModal, ShareModal, streaks…
lib/
  gameLogic.ts          # Picks the show, season, episode and 6 stills for a date
  rng.ts                # Deterministic seeded RNG (date → seed)
  seriesPool.ts         # Curated list of TMDb show IDs
  storage.ts            # localStorage stats, streaks and saved game state
  tmdb.ts               # TMDb client (reads TMDB_API_KEY from env)
scripts/
  generatePool.js       # Rebuilds lib/seriesPool.ts from TMDb
  prepare-cloudflare.js # Post-build step for Cloudflare Pages
  test-puzzle.ts        # Prints the puzzle for a given date
```

## Getting started

### Prerequisites

- Node.js **20+**
- A free **TMDb API key**: [themoviedb.org/settings/api](https://www.themoviedb.org/settings/api)

### Setup

```bash
git clone https://github.com/MohamedAmineBayar1/episodle.git
cd episodle
npm install

cp .env.example .env.local   # then put your TMDB_API_KEY in .env.local
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

### Scripts

| Command               | What it does                                     |
| --------------------- | ------------------------------------------------ |
| `npm run dev`         | Start the dev server                             |
| `npm run build`       | Production build (Node)                          |
| `npm run build:cf`    | Build for Cloudflare Pages (`.open-next/`)       |
| `npm run lint`        | Run ESLint                                       |
| `npm run pool`        | Regenerate `lib/seriesPool.ts` from TMDb         |
| `npm run test:puzzle` | Print the puzzle for a fixed date (smoke test)   |

## Environment variables

| Variable       | Required | Where it is used                       |
| -------------- | :------: | -------------------------------------- |
| `TMDB_API_KEY` | ✅        | Server only (`lib/tmdb.ts`, scripts)   |

- **Local:** `.env.local` (copy from [`.env.example`](.env.example)). For `wrangler pages dev`, use `.dev.vars` (copy from [`.dev.vars.example`](.dev.vars.example)).
- **Production:** set it in Cloudflare under **Pages → Settings → Variables and Secrets**, encrypted.
- All `.env*` and `.dev.vars*` files are git-ignored, except the `*.example` templates.

> The key is never sent to the browser. The client only calls `/api/puzzle` and `/api/search`, and those routes talk to TMDb on the server.

## Deployment (Cloudflare Pages)

```bash
npm run build:cf
```

Cloudflare Pages settings:

- **Build command:** `npm run build:cf`
- **Output directory:** `.open-next/assets` (also set in `wrangler.toml`)
- **Compatibility flag:** `nodejs_compat`
- **Env var:** `TMDB_API_KEY` (secret)

## Security

- Secrets live only in env vars. Nothing sensitive is committed.
- [`.pre-commit-config.yaml`](.pre-commit-config.yaml) runs **gitleaks**, private-key detection and ESLint security rules before each commit:

  ```bash
  pip install pre-commit
  pre-commit install
  ```

- Found a vulnerability? Please use the email on the [contact page](https://episodle.me/contact) instead of opening a public issue.

## Credits

- Show data and images: [The Movie Database (TMDb)](https://www.themoviedb.org/).
  *This product uses the TMDb API but is not endorsed or certified by TMDb.*
- Inspired by [Wordle](https://www.nytimes.com/games/wordle) and the daily-puzzle genre.

## License

All rights reserved © Mohamed Amine Bayar. Contact the author to reuse this code.
