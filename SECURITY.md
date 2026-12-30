# Security and privacy

Vibe Check handles personal usage data. Reports about leaks come first.

## Report a problem privately

Use [GitHub's private report form](https://github.com/darrellchee/vibe-check/security/advisories/new). You need to be signed in to GitHub.

If that page isn't available, [open an issue](https://github.com/darrellchee/vibe-check/issues/new) that says only "I have a security report, please open a private channel". **Don't put any details in it**: not what is affected, not how, and no links. Wait for a private channel before you share more.

In the private report, include the version or commit, what leaked or could be reached, and how to repeat it with made-up data. Never attach real usage history.

## If you lost a computer or think someone got in

1. Sign in to your site, open `/setup` and choose **Lost a computer? Reset access**. It disconnects every computer, signs out every other browser and cancels unused codes. Usage and cards stay.
2. If you set `SYNC_TOKEN` or `DASHBOARD_PASSWORD` in Vercel, change them there and redeploy. The reset can't change those.
3. Connect your own computers again. Tick the box that makes one an owner computer, or none can approve sign-ins.

Can't sign in? Add `DASHBOARD_PASSWORD` in Vercel, redeploy, sign in with it, and do the steps above. Adding or changing it also signs out every browser.

## What must never leave your computer

Prompts, replies, file paths, session or conversation IDs, cookies, API keys, login tokens, and the tools' own databases and logs. Uploads hold only totals for each day, model and hour, plus the details listed in [What is uploaded](docs/using.md#what-is-uploaded). A site refuses an upload with any field it doesn't know.

The one login Vibe Check can use is Cursor's, and only if you turn on [automatic sync](docs/data-sources.md#cursor). It is sent only to cursor.com.

## What is public

While a tool's cards are on, anyone who knows your site's address can ask for any card for that tool: totals, active days, daily trends, model names, estimated cost and the time of the last upload. [What a card gives away](docs/cards.md#what-a-card-gives-away) has the full list and how to turn cards off. The site also tells anyone whether it has been claimed yet and whether it has a password.

## How connecting and signing in work

**Install command.** **Get my install command** claims the site and shows a command with a one-time code. The code lasts 15 minutes and works once. The first computer to use it gets two secrets: an upload token, and an **owner key** that can sign in to the site. Until the first upload arrives, each new code is also an owner code. The command stays in your terminal's history, but the code in it is useless once used.

**Where secrets are kept.** Both secrets are in the `.env.local` file on that computer, readable only by your user account. The site keeps only their SHA-256 hashes. Anyone who can read that file can sign in to your site, so treat it like a password. The owner key is only ever sent from that computer's own server, never from a browser. Unlinking a computer deletes its secrets and cancels them on the site. If the site can't be reached at that moment, they keep working there until you reset access.

**Connecting directly.** This happens only if you choose **Connect my computer**. It opens `http://localhost:<port>/setup` with your site's address and a one-time code after the `#`. That part of an address isn't sent to servers, and the page removes it straight away. The code lasts 2 minutes.

- The site can't tell which app is using that port. If it is a different app, its scripts could read the code during those 2 minutes. Check that the port is the one Vibe Check uses.
- Your computer asks you to confirm before it connects.
- A connected computer refuses to switch to another site until you unlink it.
- The check that an address is a Vibe Check site only catches typing mistakes. It doesn't prove who runs the site.

**Approval codes.** A new computer or browser shows an 8-character code that lasts 10 minutes and works once. Nothing happens until someone who is signed in, or an owner computer, enters it. The device also holds a long secret, and only that device can collect the result. The name you see before approving was chosen by the device asking. **Only enter codes you can see on your own screens.** Approving a code that someone sent you lets them in. A site gives out about 100 codes a minute at most.

**Sign-in.** An owner computer opens your site with a link that lasts 60 seconds and works once. A sign-in lasts 30 days. Every signed-in browser has the owner's rights.

**Passwords.** Sites don't have a password unless you set `DASHBOARD_PASSWORD`, or claimed the site with an older version. Guesses are limited to 10 per visitor and about 500 for the whole site every 15 minutes.

## If you host it yourself

- Use long, random and different values for `SYNC_TOKEN` and `DASHBOARD_PASSWORD`.
- Behind your own reverse proxy, set `CLIENT_IP_HEADER` to the header it overwrites with the visitor's address. Without it, everyone behind the proxy can end up sharing about 50 password guesses, so a stranger could lock you out for up to 15 minutes. Vercel doesn't need this.
- A local copy only answers on your own computer (`127.0.0.1`), because its setup pages act as you. Don't open it to a network with `--hostname 0.0.0.0` or a tunnel. Other people with an account on the same computer can reach it too, so don't run one on a shared computer.
