# Hosting

Most people only need the button in the [README](../README.md#set-it-up). This page covers everything else.

- [Choose a database](#choose-a-database)
- [Updating your site](#updating-your-site)
- [Updating a site you have changed](#updating-a-site-you-have-changed)
- [The uploader](#the-uploader)
- [Local copies](#local-copies)
- [Setting your own secrets](#setting-your-own-secrets)
- [Docker](#docker)
- [Deleting your data](#deleting-your-data)

## Choose a database

Each button deploys the same site with a different free database. When Vercel asks, create a new database. One that another Vibe Check site has used brings along that site's owner and usage.

| Database | Free plan | |
| --- | --- | --- |
| Upstash Redis | 1 free database, 500K commands a month | [![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https%3A%2F%2Fgithub.com%2Fdarrellchee%2Fvibe-check&project-name=vibe-check&repository-name=vibe-check&stores=%5B%7B%22type%22%3A%22integration%22%2C%22integrationSlug%22%3A%22upstash%22%2C%22productSlug%22%3A%22upstash-kv%22%2C%22protocol%22%3A%22storage%22%2C%22allowConnectExistingProduct%22%3Atrue%7D%5D) |
| Neon Postgres | Up to 100 free projects | [![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https%3A%2F%2Fgithub.com%2Fdarrellchee%2Fvibe-check&project-name=vibe-check&repository-name=vibe-check&stores=%5B%7B%22type%22%3A%22integration%22%2C%22integrationSlug%22%3A%22neon%22%2C%22productSlug%22%3A%22neon%22%2C%22protocol%22%3A%22storage%22%2C%22allowConnectExistingProduct%22%3Atrue%7D%5D) |
| Turso | Hundreds of free databases | [![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https%3A%2F%2Fgithub.com%2Fdarrellchee%2Fvibe-check&project-name=vibe-check&repository-name=vibe-check&stores=%5B%7B%22type%22%3A%22integration%22%2C%22integrationSlug%22%3A%22tursocloud%22%2C%22productSlug%22%3A%22database%22%2C%22protocol%22%3A%22storage%22%2C%22allowConnectExistingProduct%22%3Atrue%7D%5D) |
| Redis Cloud | 1 free 30 MB database | [![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https%3A%2F%2Fgithub.com%2Fdarrellchee%2Fvibe-check&project-name=vibe-check&repository-name=vibe-check&stores=%5B%7B%22type%22%3A%22integration%22%2C%22integrationSlug%22%3A%22redis%22%2C%22productSlug%22%3A%22redis%22%2C%22protocol%22%3A%22storage%22%2C%22allowConnectExistingProduct%22%3Atrue%7D%5D) |
| Supabase | 2 free projects, paused after a week idle | [![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https%3A%2F%2Fgithub.com%2Fdarrellchee%2Fvibe-check&project-name=vibe-check&repository-name=vibe-check&stores=%5B%7B%22type%22%3A%22integration%22%2C%22integrationSlug%22%3A%22supabase%22%2C%22productSlug%22%3A%22supabase%22%2C%22protocol%22%3A%22storage%22%2C%22allowConnectExistingProduct%22%3Atrue%7D%5D) |

Free plans can change, so check the database's own site.

Redis Cloud's free plan does not encrypt traffic between your site and the database. Pick another one if that matters to you. Supabase's connection is encrypted, but its certificate can't be checked.

**Switching later.** In Vercel, add a new database under **Storage**, remove the old one and redeploy. Your data is not copied, so claim the site and connect your computer again.

**Using your own.** The site looks for these settings in this order and uses the first it finds:

| Database | Settings |
| --- | --- |
| Upstash Redis | `UPSTASH_REDIS_REST_URL` and `UPSTASH_REDIS_REST_TOKEN`, or `KV_REST_API_URL` and `KV_REST_API_TOKEN` |
| Redis 6.2 or newer, including Redis Cloud and Aiven for Valkey | `REDIS_URL` |
| Turso | `TURSO_DATABASE_URL` and `TURSO_AUTH_TOKEN` |
| Neon, Supabase or another Postgres | `DATABASE_URL`, or `POSTGRES_URL` |

Aiven isn't in Vercel's marketplace. Create a free Valkey service on [aiven.io](https://aiven.io) and set `REDIS_URL` to its `rediss://` address.

Sharing a database with another app is safe, but don't share it with another Vibe Check site. Postgres data goes in its own `vibe_check` schema, and Turso data in tables that start with `vibe_check_`.

## Updating your site

The first time, use the [first-time steps](using.md#updating). Keep the `&&` at the end of each line. It stops the update if a step fails, so nothing changes in the wrong folder. On Windows, run them in Git Bash, which comes with git.

**Later updates.** Go to the folder you made the first time and run:

```sh
git pull &&
git fetch https://github.com/darrellchee/vibe-check main &&
git read-tree -u --reset FETCH_HEAD &&
git commit -m "Update Vibe Check" &&
git push
```

**If git asks for a password**, your GitHub password won't work. Install the [GitHub CLI](https://cli.github.com), run `gh auth login`, choose HTTPS and let it sign git in. If the clone was what failed, start again. If only the push failed, run `git push` in the new folder.

**If git says "Please tell me who you are"**, run the two commands it shows, with your own name and email. They become part of the repository's history. Then go to the new folder and run the block for later updates.

**If GitHub refuses the push** and mentions the `workflow` scope, your login isn't allowed to change files in `.github/workflows`. With the GitHub CLI, run `gh auth refresh -s workflow` and push again.

**If the push is rejected** because GitHub has newer changes, delete the folder and start again with the [first-time steps](using.md#updating).

**To undo an update**, run `git revert --no-edit HEAD` and `git push`. In Vercel you can also go back to an earlier deployment.

Your copy also contains this project's Dependabot settings, so GitHub may open pull requests about new package versions. You can close them. Updating from this project brings tested versions.

## Updating a site you have changed

The [update steps](using.md#updating) make your copy identical to the latest version of this project. Your own changes disappear from the files, but they stay in your copy's history. Edits you haven't committed are lost for good, so commit them first.

To bring a change back after updating, find it and apply it again:

```sh
git log --oneline
git cherry-pick <the id of your change>
git push
```

If git reports a conflict, the update touched the same lines. Fix the file, then run `git add -A` and `git cherry-pick --continue`.

## The uploader

The install command sets up a small background service on macOS or Linux. It starts when you log in and restarts if it crashes. You can read the script first:

```sh
curl -fsSL https://your-site.vercel.app/api/install
```

The script downloads this project to `~/.vibe-check`, installs its packages, swaps your code for an upload key, saves that in `.env.local` so only you can read it, and starts the service. Set `VIBE_CHECK_DIR` to use another folder.

Run these in `~/.vibe-check`:

```sh
npm run collector:status
npm run collector:install -- --provider all
npm run collector:uninstall
```

`collector:install` also repairs the service after you move the folder or Node.js. `collector:uninstall` keeps your settings and saved history. Use `--provider claude`, for example, to upload one tool only.

| | Service file | Logs |
| --- | --- | --- |
| macOS | `~/Library/LaunchAgents/dev.vibe-check.collector.plist` | `~/Library/Logs/VibeCheck/` |
| Linux | `~/.config/systemd/user/dev.vibe-check.collector.service` | `journalctl --user -u dev.vibe-check.collector.service` |

Linux needs systemd. The computer has to be awake and online to upload. When it isn't, your site keeps showing the last upload and how old it is.

There is one service per user. Installing it from another folder moves it there, along with its history and settings.

To upload without the service, run `npm run sync -- --provider all`. Add `--watch` to keep it going until you press Ctrl+C.

## Local copies

A copy started with `npm run dev` only answers on your own computer. Don't open it to your network, because its setup pages act as you.

If the computer is connected to a site, the copy points you to that site first. There you can:

- press **Open my site** to open your site already signed in
- press **View on this computer only** to see the dashboard on this computer
- approve another computer or browser, on the owner computer
- **unlink this computer**. This stops the uploader and deletes this computer's keys. Usage already uploaded stays on the site.

A connected computer never moves to another site by itself. Unlink it first.

To join a site from a local copy, open its `/setup`, choose **Already set up a site? Join it from this computer** and enter the site's address. Then approve the code it shows. To let the new computer sign in and approve others too, tick the owner box, or add `--owner` to `npm run approve`.

To run the production build locally, set `DASHBOARD_PASSWORD`, then run `npm run build` and `npm start`.

## Setting your own secrets

For scripted deploys, you can set everything as environment variables. They win over anything made during setup.

| Setting | Value |
| --- | --- |
| `VIBE_CHECK_MODE` | `cloud`. Not needed on Vercel |
| A database | From the table above |
| `SYNC_TOKEN` | A random secret of at least 32 characters |
| `DASHBOARD_PASSWORD` | A different, strong password |
| `PUBLIC_WIDGET`, `PUBLIC_CLAUDE_WIDGET`, `PUBLIC_CURSOR_WIDGET`, `PUBLIC_ANTIGRAVITY_WIDGET` | `true` or `false` |

With `DASHBOARD_PASSWORD` set before anyone claims the site, it can't be claimed through `/setup`. On the computer that uploads, put `SYNC_URL` (your site's address) and the same `SYNC_TOKEN` in `.env.local`, then run `npm run collector:install -- --provider all`.

This makes a random secret:

```sh
node -e "console.log(require('node:crypto').randomBytes(32).toString('hex'))"
```

Never put a secret in a command, a README or a setting that starts with `NEXT_PUBLIC_`.

## Docker

Put the settings from the last section in a file called `.env.cloud`, then:

```sh
docker build -t vibe-check .
docker run --rm -p 3000:3000 --env-file .env.cloud vibe-check
```

Put it behind a server that provides HTTPS. Have that server set `X-Real-IP` to the visitor's address, and set `CLIENT_IP_HEADER=X-Real-IP`, so password guesses are limited for each visitor.

A container can't see the history on your computer, so you still need the uploader there.

## Deleting your data

Deleting the Vercel project and its database removes everything your site holds. To remove one tool only, delete its entry from the database:

| Tool | Entry |
| --- | --- |
| Codex | `codex-vibe-check:snapshot:v1` |
| Claude Code | `claude-vibe-check:snapshot:v1` |
| Cursor | `cursor-vibe-check:snapshot:v1` |
| Antigravity | `antigravity-vibe-check:snapshot:v1` |

In Redis this is a key, in Postgres a row in `vibe_check.kv`, and in Turso a row in `vibe_check_kv`. Sites made when the project was called Atlas can also have entries with `atlas` in place of `vibe-check`. Delete those too, or they are copied back.

Stop the uploader first, or it uploads the totals again. Your database may keep its own backups.
