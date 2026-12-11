# Brief: ClaudeUsage reads every account through the year-long tokens; the app's own sign-ins go (d.640, d.642)

For a Claude Code session on Andres's Mac (role client), in `~/tmp/claude_usage_widget`, with Andres there. Written on
dev-andres on 2026-12-11 by the rex-phone session, which cannot build Swift. Read this whole file, then
`~/.claude/CLAUDE.md`. Its hard limits hold: **never read Keychain items or `~/.claude-tokens`; never print account
e-mails** (in logs, commit messages, PR text or your replies; the app's own UI may show them, it is Andres's screen).

## Andres's words
- d.640: "migrate the app completely to use the tokens, dont leave any sign of the sign ins thing, it's dangerous. using
  the tokens to drive claude code and get usage is within the allowed uses of the token"
- d.642: "that makes no sense i dont even have 5hr limits on my account, go check again using a real token what usage
  responds" (answered below: no 5-hour window exists for his accounts).
- d.639 (the report that started this): "in my mac the claude app no longer shows the overall weekly limit ... Also some
  subs keep getting disconnected [All subs: one account 'Signed out by a ne…', stale 17 hr] will the usage token help?"

## Facts (checked 2026-12-11 on dev-andres with his real tokens, through claude-acct; nothing secret was printed)
- His 5 accounts each have a year-long token (`claude setup-token`). The 5 roster accounts are exactly these 5, and the
  Mac's own Claude login is one of them.
- Through a token, `claude -p /usage` prints only a cost summary ("Estimated cost … Usage: 0 input…"), no limits.
- Through a token, a tiny turn's `rate_limit_event` carries exactly one window per account: `seven_day`, the weekly
  all-models limit (`utilization` as a fraction, `resetsAt` in epoch seconds, `status`). No `five_hour` (he has no 5-hour
  limit), no per-model window (no "Fable"), no plan name. Every other event was checked: no other limit field.
- The "Weekly · Fable" line exists only in `/usage` of an account's own login (the Mac's plain `claude`), never through a
  token.
- `claude-acct --probe LABEL` (dotfiles; Andres's label = the account's e-mail address) writes
  `~/tmp/usage_claude_<LABEL>.json`, mode 600, atomically. Shape (values made up):
  ```json
  {"fetchedAt": "2026-12-11T20:42:36Z", "planLabel": "Claude",
   "weeklyAll": {"percent": 13.0, "resetsAt": "2026-12-18T14:00:00Z", "severity": "normal"},
   "stale": false, "source": "rate_limit_event", "probeCostUsd": 0.0003, "host": "andres-work-macbook",
   "account": "<the label>", "accountHash": "<8 hex: sha256(label)[:8]>"}
  ```
  On a failed read it keeps the previous values with `"stale": true` and `"error": "Usage could not be read for this
  account. Try again."`. `claude-acct --probe-all` probes every label, one after another, under a lock. On the server a
  timer runs it every 10 minutes.
- On the Mac these files exist only after: dotfiles PR #36 applied (claude-acct on the Mac), the 5 tokens copied
  (`~/wrkdir/personal/rex-android/.dev-cache/TOKENS-COPY-STEPS.md` on dev-andres), and the Mac probe job (a launchd job
  running `claude-acct --probe-all` every 10 minutes; a dotfiles PR the rex-phone session is making). Until the job is
  there, `claude-acct --probe-all` by hand makes the files for testing.
- Today the app's main path runs `claude -p /usage` for the Mac's login; the "Weekly" bar vanished because Claude added
  "· day 1 of 7" to that line (fixed in PR #16, which this branch builds on). The roster ("All subs") signs in to each
  extra account in a browser and keeps its own logins in the Keychain under service `com.claudeusage.app.roster`
  (`ClaudeUsageApp/RosterSessionStore.swift`); a new log-in to an account (for example `claude setup-token`) rotates its
  login and signs the app's copy out, which is the "Signed out by a new login" he saw.
- The credits row (PR #13, `Shared/CreditsClient.swift`) reads Claude Code's own login from the Keychain
  (`security find-generic-password -s "Claude Code-credentials" -w`) to call an API.
- rex-phone (dev-andres) reads `~/tmp/usage_claude.json` (the app's `usage.json`) and maps the app's `roster.json` to
  `usage_claude_roster.json` (`internal/usage/usage.go` in rex-android); the server's nightly run reads usage files too.

## What to build (branch `token-migration`, on top of PR #16)
1. **Data.** The app reads `~/tmp/usage_claude_<LABEL>.json` for every account: plain files only (no links, no
   folders), a valid label (claude-acct's rule: `[A-Za-z0-9_@+][A-Za-z0-9._@+-]{0,99}`, and not `roster` in any case),
   never `usage_claude_roster.json`. It watches the folder or re-reads every minute (cheap). Keep the app's flow for the
   widgets (the app reads, publishes to the shared store, widgets read the store).
2. **Current account.** The account the Mac's plain `claude` is logged into: the app already reads `claude auth status`
   for the e-mail; match it to a label (case-insensitive). That account is the popover's main card and the "Current sub"
   widget. No match: say "This Mac's Claude login has no token here" and still list every account.
3. **Show** each account's weekly all-models percent, its reset time, and freshness (`fetchedAt`; stale after 30 min or
   when `stale` is true; the file's `error`). No 5-hour row (none exists): remove the empty "5h — —" row.
4. **Keep writing `usage.json`** (and so `~/tmp/usage_claude.json`) in the same shape, from the current account's file,
   so rex-phone and the nightly run keep working. **Stop writing `roster.json`** and delete it; tell the rex-phone session
   (via Andres or the plan inbox) so it drops the `usage_claude_roster.json` mapping, and remove the
   `~/tmp/usage_claude_roster.json` link only after that (it is in `~/.claude/CLAUDE.md`'s usage section; that text is in
   the dotfiles, `parts/claude-code.md`).
5. **Remove every trace of the app's sign-ins:** the browser sign-in, refresh and API code (`RosterLogin`, `RosterAPI`,
   `RosterSync`, `RosterSessionStore`, and `RosterController`/`AccountsWindow` as far as they serve sign-ins), the URL
   callback registration (Info.plist / `project.yml`), every menu item and screen for adding or signing in an account,
   the "Signed out…" states, and the README and docs sections. Keep or rename whatever the token-based list reuses.
6. **Keychain cleanup, without reading.** On the first launch of the new version, delete every generic-password item
   with service `com.claudeusage.app.roster` with `SecItemDelete` (class + service only; never `SecItemCopyMatching` with
   returned data). Log only the OSStatus and the count. Run it once (a UserDefaults flag); running it again is harmless.
   README fallback for Andres to run himself: `security delete-generic-password -s com.claudeusage.app.roster`, repeated
   until it says the item could not be found. You never run that command, and you never open Keychain Access.
7. **Ask Andres two things before you remove them** (he is there; record his words):
   - the credits row, which reads Claude Code's own Keychain login (see the credits fact above). The recommendation is to remove
     it too: it is the same kind of risk, and a token cannot read credits.
   - the `/usage` path for the Mac's own login. "Completely" (d.640) means removing it, which also removes "Weekly ·
     Fable". The alternative keeps `claude -p /usage` only for the Fable line of the Mac's own login. The recommendation
     is to remove it: one source.
8. **Notifications** (`ThresholdPlanner`): keep them for the current account's weekly window.
9. **Tests** (`Tools/DataLayerCheck`, `make check`): fixtures for a fresh file, a stale file with an error, a file with no
   `weeklyAll`, a link, a folder, an invalid label, the roster file (ignored), current-account matching (case, no
   match), and the Keychain cleanup's query (built, not run). Delete the fixtures and checks of removed code.
10. **Build and check with Andres:** `make check`, `make build`, `make install`. He looks at the popover, both widgets,
    the menu bar, that no sign-in screen or menu item is left, and, in Keychain Access, that `com.claudeusage.app.roster`
    is gone (he looks; you do not).

## Review and merge
Astra and agy review the PR (d.610): launch `codex-verifier` and `agy-verifier` with a brief file that has the goal,
this file's path, the diff range and what to check. Fix what they find and review again until both say merge. Then,
with Andres's OK after he has seen it working, merge it yourself (his personal repo, d.571). Keep a log in
`.dev-cache/token-migration-log.md` in this checkout (untracked; times from `date`; his decisions in his words).
Commit trailer lines and the PR body's last lines are the ones your session's attribution reminder gives you.
