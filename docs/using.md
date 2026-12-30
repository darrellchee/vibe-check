# Using Vibe Check

- [What is uploaded](#what-is-uploaded)
- [Your owner computer](#your-owner-computer)
- [Signing in elsewhere](#signing-in-elsewhere)
- [Another computer](#another-computer)
- [Lost a computer?](#lost-a-computer)
- [Updating](#updating)
- [Run it locally](#run-it-locally)
- [If something goes wrong](#if-something-goes-wrong)

## What is uploaded

- Totals for each day, model and hour: tokens, sessions, requests and estimated cost.
- Your time zone, the times of your first and last activity, and your busiest 24 hours.
- Details about the reading itself, such as how many files were read and any warnings.
- Your computer's name, only when it asks to join a site or be approved.

**What never leaves your computer:** your prompts, the replies, file and project names, conversation IDs, and your logins for these tools.

## Your owner computer

The command on `/setup` installs a small uploader in `~/.vibe-check` that starts when you log in. The page moves on by itself after the first upload. You don't need a password: this computer is now your **owner computer**, and it can sign you in anywhere.

Already running Vibe Check on this computer? Choose **Connect it directly** on the same page. Then use that copy's folder wherever these pages say `~/.vibe-check`.

## Signing in elsewhere

On your phone or another browser, open your site and press **Sign in with my computer**. It shows a short code. On your owner computer, run this with your own code:

```sh
cd ~/.vibe-check && npm run approve -- K7P4-QX9M
```

Only approve codes you can see on your own screen. A sign-in lasts 30 days.

## Another computer

In step 3 of `/setup`, press **Connect another computer** and run the command it shows on the other computer.

Let each computer upload different tools. If two computers upload the same tool, the newer upload replaces the older one. They are not added together.

## Lost a computer?

Sign in to your site, open `/setup` and choose **Lost a computer? Reset access**. This disconnects every computer and signs out every other browser. Your usage and cards stay. Then connect your own computers again, and tick the box that makes one an owner computer.

Lost the only owner computer, and not signed in anywhere? Add `DASHBOARD_PASSWORD` to your project in Vercel, redeploy, and sign in with it.

## Updating

Nothing updates itself, and updating never deletes your usage.

**Your site.** Your copy on GitHub isn't linked to this project, so a normal merge or "Sync fork" won't work. Run this whole block, with your own username and repository name:

```sh
git clone https://github.com/YOUR-USERNAME/vibe-check my-vibe-check &&
cd my-vibe-check &&
git fetch https://github.com/darrellchee/vibe-check main &&
git read-tree -u --reset FETCH_HEAD &&
git commit -m "Update Vibe Check" &&
git push
```

Vercel then redeploys your site. "Nothing to commit" means you already have the latest version. Next time, or if git asks for a password or refuses, see [more about updating](hosting.md#updating-your-site). **If you changed the code yourself**, this replaces your changes; [here is how to bring them back](hosting.md#updating-a-site-you-have-changed).

**The uploader, on every connected computer:**

```sh
cd ~/.vibe-check && git pull && npm ci && npm run collector:install -- --provider all
```

## Run it locally

You can use the dashboard without a site:

```sh
git clone https://github.com/darrellchee/vibe-check
cd vibe-check
npm ci
npm run dev
```

Open <http://localhost:3000/setup> and choose **View on this computer only**, at the bottom of the page. Keep the terminal open while you use it. `/all` shows every tool together, and Codex has its own page at `/codex`.

## If something goes wrong

| Problem | What to do |
| --- | --- |
| No usage found | Use one of the tools on that computer first, then wait a minute. [See where each tool's history is read from](data-sources.md). |
| The code expired | Codes work once, and the install command lasts 15 minutes. Open `/setup` and get a new one. |
| Someone else claimed your site | In Vercel, delete the project **and its database**, because the database remembers the owner. Deploy again and open `/setup` right away. |
| A card on GitHub looks old | GitHub keeps its own copy of images, so changes can take a while. Open the card's address directly to see the current one. |
| "Can't reach your database" | It may be paused. Supabase pauses free databases after a week without use. Open it from your project in Vercel and resume it. Don't connect a new one: your usage is in the old one. |
| Uploads stopped | Run `npm run collector:status` in `~/.vibe-check`. [More about the uploader](hosting.md#the-uploader). |

Still stuck? [Open an issue](https://github.com/darrellchee/vibe-check/issues/new/choose).
