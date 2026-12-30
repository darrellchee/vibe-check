# Contributing

Thanks for helping. One rule matters most: **never invent a number.** If a tool doesn't record something, mark it unavailable.

Found a security problem or a data leak? Don't open an issue. See [SECURITY.md](SECURITY.md).

## Get started

You need macOS or Linux, Node.js 24 and git. The tests don't all pass on Windows, because many check file permissions that Windows doesn't have.

```sh
git clone https://github.com/darrellchee/vibe-check
cd vibe-check
npm ci
npm run dev
```

Before you open a pull request, run what CI runs:

```sh
npm run lint
npm run typecheck
npm test
npm run build
```

Next.js here has breaking changes from older versions. Read the matching guide in `node_modules/next/dist/docs/` before you change routing or rendering.

## Ground rules

- **Privacy first.** Collectors may read counts, times, model names and token numbers. They must never copy prompts, replies, file paths, session IDs or logins into a snapshot. Read only the columns you need. Add a test that plants a marker string in the made-up history and checks that it never reaches the snapshot.
- **Tests never touch real history.** Point every tool at a temporary folder: `CODEX_HOME`, `CLAUDE_HOME`, `CLAUDE_DESKTOP_HOME`, `CURSOR_USAGE_DIR`, `CURSOR_DB_PATH` and `ANTIGRAVITY_HOME`. Unset them in your shell before you run the tests.
- **Prices need a source and a date.** Put them in the tool's pricing file with the official link. Leave a model unpriced rather than guess from a similar one.
- **Private formats change.** Check what you rely on, and show a warning when it stops being true.
- **Plain words.** Text in the app is for people who may not be developers.

## Adding a tool

The code calls each supported tool a provider. There is no plugin system, so a new one is added in each of these places. Antigravity is the newest, so searching for `antigravity` shows a full example.

1. **Reading and prices:** `lib/<name>-collector.ts` and `lib/<name>-pricing.ts`.
2. **Names and types:** `lib/types.ts`, `lib/providers.ts`.
3. **Upload checks:** `lib/validation.ts`, including the websites its prices may come from.
4. **Running it:** `lib/usage-source.ts`, `app/api/usage/route.ts`, `scripts/collect.ts`, `scripts/sync.ts`, `scripts/options.ts`, `scripts/collector-service-config.ts`.
5. **Dashboard:** `app/<name>/page.tsx` (like `app/claude/page.tsx`), `components/dashboard.tsx`, `components/provider-navigation.tsx`, `app/globals.css`, and `lib/overview.ts` for the All page.
6. **Cards and editor:** `lib/profile-card.ts`, `lib/sample-snapshot.ts`, `app/api/widget/route.ts`.
7. **Tests:** the collector with made-up history, the command options, and a snapshot that passes validation.
8. **Docs:** `README.md`, `docs/data-sources.md`, `docs/numbers.md` and `.env.example`.

Set a metric's `availability` to `false` when the tool can't tell you the real value.

## Pull requests

Keep each one about one thing, include tests, and say how you checked any numbers against the source. Never commit anything from `data/`, any `.env` file except `.env.example`, or real history. Screenshots must show made-up data only.
