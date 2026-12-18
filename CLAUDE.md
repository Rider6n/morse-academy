# Morse Academy

Web app to learn Morse code in about 15 minutes: A–Z flashcards with audio (`/learn`), adaptive
letter drill (`/practice`), word decoding at 3 levels (`/word`), timed messages (`/message`),
AI coach (`/coach`), 10-question certification test (`/test`), dashboard with XP, streak and
badges (`/`). Built with Lovable. The owner usually writes in Italian: answer in Italian; the
app's UI text is English.

## Working from two computers

Start a session with `git pull`; at the end, offer to commit and push any change. If the project
is also edited in Lovable, pull first: Lovable commits to this repo too.

## Stack

TanStack Start (React 19, file-based routing in `src/routes/`, SSR), Vite via
`@lovable.dev/vite-tanstack-config`, Tailwind 4, shadcn/ui (`src/components/ui/`), Zod.
Build target is Cloudflare (nitro). Package manager: Bun (`bun.lock`); npm also works.

```
bun install      # or npm install
bun run dev
bun run build
bun run lint
```

## Rules

- `vite.config.ts`: the Lovable config already adds tanstackStart, react, tailwind, path
  aliases, nitro etc. — **don't add those plugins again** (the app breaks).
- Routes follow TanStack conventions (`src/routes/README.md`); `src/routeTree.gen.ts` is
  generated, never edit it.
- Server-only values go in `*.server.ts` and are read inside handlers (Cloudflare binds env per
  request). Never put secrets in `VITE_*` variables.
- AI coach: `src/lib/coach.functions.ts` is a server function calling the Lovable AI gateway with
  `LOVABLE_API_KEY`; without the key it returns a fixed encouraging message. Keep that fallback.
- Learner progress lives in `localStorage` (`src/lib/progress.ts`, key `morse-academy:v1`): if
  you change its shape, migrate old data instead of resetting it.
- Morse tables and timing: `src/lib/morse.ts`; audio: `src/lib/audio.ts`.
- `public/llms.txt`, `robots.txt`, `src/routes/sitemap[.]xml.ts` and the meta tags in
  `src/routes/__root.tsx` describe the pages: update them when pages change.
- No automated tests: check changes in the browser with `bun run dev`.
