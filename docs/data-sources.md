# Where the data comes from

Vibe Check only reads what each tool already saves on your computer. If a tool deleted its history, or you used it on another computer or only in the cloud, that usage is missing. The first and last dates you see are the history that was found, not the age of your account.

- [Codex](#codex)
- [Claude Code](#claude-code)
- [Cursor](#cursor)
- [Antigravity](#antigravity)
- [Time zone](#time-zone)
- [Files Vibe Check writes](#files-vibe-check-writes)

The settings below go in the `.env.local` file of the copy that reads your history. That is `~/.vibe-check/.env.local` if you used the install command. After a change, run `npm run collector:install -- --provider all` in that folder. [`.env.example`](../.env.example) lists every setting.

## Codex

Reads `~/.codex/sessions` and `~/.codex/archived_sessions`, including compressed files. Set `CODEX_HOME` to use another folder.

## Claude Code

Reads `~/.claude/projects`, including work done by subagents. Set `CLAUDE_HOME` to use another folder that contains `projects/`.

It also reads agent-mode (Cowork) sessions from the Claude desktop app, in the `local-agent-mode-sessions` folder inside:

| System | Folder |
| --- | --- |
| macOS | `~/Library/Application Support/Claude` |
| Linux | `~/.config/Claude` |
| Windows | `%APPDATA%\Claude` |

Set `CLAUDE_DESKTOP_HOME` to use another folder. If you set `CLAUDE_HOME`, the desktop app is skipped unless you set `CLAUDE_DESKTOP_HOME` too.

**Keeping your history.** Claude Code deletes its own transcripts after 30 days unless you change that. So Vibe Check keeps a small private record in `data/claude-ledger-<id>.jsonl`. It holds scrambled (hashed) IDs, times, model names and token counts. It never holds prompts, replies or project names, and it is never uploaded. It can't bring back anything deleted before Vibe Check first ran.

To make Claude Code keep its transcripts longer, set `"cleanupPeriodDays": 3650` in `~/.claude/settings.json`. `CLAUDE_LEDGER=false` turns the record off, and `CLAUDE_LEDGER_PATH` moves it.

## Cursor

Sessions, human requests and the activity calendar come from Cursor's local database, opened read-only. Set `CURSOR_DB_PATH` if yours is somewhere else.

That database does not hold reliable token counts. Until you add one of the two sources below, tokens, models and cost show as unavailable.

**Automatic sync, off by default.** Set `CURSOR_AUTO_SYNC=true`. The uploader then uses the login saved by the Cursor desktop app to ask cursor.com for your own usage events, at most every ten minutes.

- The login is only held in memory. It is never saved, logged or uploaded, and it is only sent to cursor.com.
- This uses an address that Cursor does not document, so it can stop working at any time. If it does, you keep what was already synced and see a warning.
- Synced events are saved in `data/cursor-events-<id>.json`: times, models, token counts and hashed conversation IDs. Signing in to a different Cursor account starts a new history.
- Cursor only returns the events it has kept.

**CSV export.** Export your usage events from Cursor. Put the files in `data/cursor-imports`, set `CURSOR_USAGE_DIR` to another folder, or set `CURSOR_USAGE_CSV` to a single file. Numbers change only when you export again.

You can use both. Synced events win for the dates they cover, and CSV rows fill in earlier dates.

## Antigravity

Reads the conversation databases in `~/.gemini/antigravity` and `~/.gemini/antigravity-cli`, opened read-only. Set `ANTIGRAVITY_HOME` to use a folder other than `~/.gemini`.

One conversation counts as one session. Antigravity does not record cache-write tokens, bills or plan limits, so those show as unavailable. Older encrypted conversations and its own background clean-up calls can't be read.

This format is private and undocumented. Vibe Check checks that it still makes sense and warns you if it stops.

## Time zone

Days and hours use your computer's own time zone. Set `USAGE_TIMEZONE`, for example `America/New_York`, to use another.

## Files Vibe Check writes

Everything is saved in the `data` folder of your copy. Your user account is the only one allowed to read the usage files, and git ignores the folder.

| File | What it holds |
| --- | --- |
| `snapshot.json` | Codex totals |
| `claude-snapshot.json`, `cursor-snapshot.json`, `antigravity-snapshot.json` | Totals for the other tools |
| `claude-ledger-<id>.jsonl` | The Claude Code record described above |
| `cursor-events-<id>.json` | Synced Cursor events |
| `cursor-imports/` | CSV files you put there |
| `dashboard-cache/` | A saved copy that makes the local dashboard open faster |

These are totals, not conversations, but they are still personal. Don't share or publish them.

To write the totals once without uploading anything:

```sh
npm run collect -- --provider all
```

`--provider` also takes `codex`, `claude`, `cursor` or `antigravity`. Without it, only Codex is read.
