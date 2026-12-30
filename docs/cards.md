# Cards and the README editor

- [The editor](#the-editor)
- [Publishing](#publishing)
- [What a card gives away](#what-a-card-gives-away)
- [How fresh a card is](#how-fresh-a-card-is)
- [Card addresses](#card-addresses)

## The editor

Open `/edit` on your site, or press **Edit README** on the dashboard.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/sample-editor-dark.webp">
  <img alt="The README editor: elements on the left, the page in the middle, the inspector on the right" src="images/sample-editor-light.webp">
</picture>

*Sample data.*

- **Elements**, on the left, holds the things you can add: a usage card, contribution graph, usage trend, model mix, model ledger, usage by harness (a harness is one of the four tools) and Markdown text. **Show cards for** picks one tool, or all of them together. Drag an element onto the page or press **+**.
- **The page**, in the middle, is your README. Switch between **GitHub light** and **GitHub dark** to check both. New cards follow the visitor's GitHub theme.
- **Inspector**, on the right, changes the selected card. Depending on the card, you can set its title, style, border, accent, range, metrics, labels, typography, animation and width.

To put cards side by side, drop one on the left or right quarter of another, or press **Beside previous**. **Own row** undoes that. A row is 800 px wide. Cards that don't fit shrink to equal shares, and a card can be 200 to 800 px wide.

Cards show your own usage. A tool with no usage yet shows sample data, and says so.

Your draft is saved only in this browser. The site never receives it.

## Publishing

Press **Preview & publish**. The preview shows your page on desktop and mobile. In the **Publish** panel:

1. Enter your GitHub username.
2. Check **Cards load from**. This must be your site's public `https://` address. On your deployed site, press **Use this website's address**.
3. Publish:
   - **On your deployed site**, a link opens the right page on GitHub, where you paste and save.
   - **In a copy on your own computer**, one button publishes for you. This uses the [GitHub CLI](https://cli.github.com), so run `gh auth login` once first.
   - **By hand**, open **Prefer to publish it yourself?** and copy the Markdown or download `README.md`. Put it in a public repository named exactly like your GitHub username.

GitHub can't load images from your own computer. Addresses such as `localhost`, home network addresses and anything without `https://` are refused.

## What a card gives away

Each tool is switched on or off as a whole. While a tool's cards are on, anyone who knows your site's address can ask for **any** card for that tool, not only the one you published. They can see:

- total tokens, sessions, human requests and estimated cost
- which days you were active in the last 12 months, and roughly how busy each was
- a daily trend of tokens or cost, for up to a year
- model names, with tokens and estimated cost for each
- when your usage was last uploaded, to the minute. This is in the image's description, and shows roughly when your computer was last on

Names that aren't recognised official model names show as "Custom model".

Cards never contain conversations, file or project names, or conversation IDs. The combined card only counts tools whose own cards are on.

### Turning cards off

In Vercel, set any of these to `false`, then redeploy:

| Tool | Setting |
| --- | --- |
| Codex | `PUBLIC_WIDGET` |
| Claude Code | `PUBLIC_CLAUDE_WIDGET` |
| Cursor | `PUBLIC_CURSOR_WIDGET` |
| Antigravity | `PUBLIC_ANTIGRAVITY_WIDGET` |

GitHub may keep showing a saved copy for a while, and copies other people already saved can't be taken back.

On a site you claimed through `/setup`, cards start switched on. On a local copy, or a server you manage with environment variables, they start switched off until you set the tool's setting to `true`.

## How fresh a card is

The uploader checks your history about every 30 seconds. It sends changes at most every two minutes for each tool, and at least every 15 minutes. Cards can be cached for five minutes. [GitHub also keeps its own copy of images](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/about-anonymized-urls), which can add more delay.

## Card addresses

The editor writes these for you. You only need this part to write one by hand.

```md
![My Codex usage](https://your-site.vercel.app/api/card?provider=codex&metrics=tokens,sessions)
![My AI activity](https://your-site.vercel.app/api/card?kind=calendar&provider=all&theme=light)
```

| Parameter | Values (first is the default) | Works with |
| --- | --- | --- |
| `kind` | `usage`, `calendar`, `trend`, `models`, `ledger`, `harnesses` | `harnesses` needs `provider=all` |
| `provider` | `codex`, `claude`, `cursor`, `antigravity`, `all` | every card |
| `theme` | `dark`, `light` | every card |
| `style` | see below | every card |
| `accent` | `lime`, `orange`, `blue`, `violet`, `mono` | every card |
| `border` | `solid`, `none` | every card |
| `font` | `system`, `helvetica`, `geometric`, `humanist`, `verdana`, `rounded`, `serif`, `palatino`, `garamond`, `mono`, `typewriter`, `condensed`, `display`, `handwritten` | every card |
| `animation` | `none`, `fade`, `shimmer`, `pulse` | every card. Stays still for people who ask for less motion |
| `title` | your text, up to 32 characters | every card |
| `metrics` | `tokens,sessions` by default. Up to three of `tokens`, `sessions`, `requests`, `cost`, or all four with `provider=all` | `usage` |
| `label-tokens`, `label-sessions`, `label-requests`, `label-cost` | your text, up to 20 characters | `usage` |
| `days` | `90`, `30`, `365` | `trend` |
| `measure` | `tokens`, `cost` | `trend` |
| `chart` | `bar`, `pie` | `harnesses` |

| Card | Styles (first is the default) |
| --- | --- |
| `usage` | `classic`, `compact`, `spotlight`, `tiles`, `list` |
| `calendar` | `classic`, `compact`, `bars`, `months` |
| `trend` | `classic`, `compact`, `bars`, `spark` |
| `models` | `classic`, `compact`, `donut`, `list` |
| `ledger` | `classic`, `compact`, `bars`, `tiles` |
| `harnesses` | `classic`, `tiles`, `stacked` |

What the answers mean:

- `400`: a value above is misspelled or given twice
- `404`: this tool's cards are switched off
- `503`: nothing has been uploaded yet, or the database can't be reached

A number the tool doesn't record shows as **Unavailable**, never as zero.

`models` names the top five models and `ledger` the top six. The rest are added together as "Other". Calendars are shaded by tokens, except Cursor's, which uses human requests when it has them, because its token history can cover a shorter time.

Older `/api/widget` links keep working.
