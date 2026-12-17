# sandeshghanta/vimium `main`

Branch `main` of `sandeshghanta/vimium`: the latest upstream release tag of `philc/vimium` plus
local commits. Not tied to a company: the only company-specific setting is the go-link URL in
`background_scripts/completion/local_config.js`. (`scale_customized` and `purestorage_customized`
are older branches, kept as they were.) Loaded unpacked in Chrome from the DotFiles submodule
`companies/active/vimium` (repo root is the extension, no build). This `scale/` folder holds the
fork's tests and notes.

## Commits on top of upstream

- **Vomnibar: rank open tabs above all other suggestions** — matching open
  tabs always sort first, and the "domain" row is dropped when a tab matches. (The omni Vomnibar
  now ranks with `arc_ranking.js` instead, see below; this still applies to the tabs Vomnibar.)
- **Chrome shortcut "Open the Vomnibar in a new tab"** (`Cmd+Shift+,`, manifest `commands` +
  `vomnibarInNewTab` in `background_scripts/main.js`). Chrome handles it before the page sees the
  key, so it never clashes with text fields, editors or video. Opens a plain new tab where Vimium
  has no content script. Hammerspoon maps Cmd+T in Chrome to it.
- **Vomnibar: one row per page** (`background_scripts/completion/page_identity.js`) — suggestions
  for the same page collapse to the best-ranked one (the open tab, if any). Always ignored: the
  `#fragment`, tracking params (`utm_*`, `fbclid`, `gclid`, …), `www.` and http/https. Per site:
  `SITE_IGNORED_PARAMS` (claude.ai: `via`, `sk`), and for `TITLE_RULE_HOSTS` (claude.ai) any
  query string. The title is always part of the key, so views with distinct titles (Gmail
  threads, searches) stay separate. Edit those lists to add sites;
  `node scale/test_page_identity.mjs` checks the rules.
- **Vomnibar: highlight the top suggestion** (`PATCH(autoselect-first)` in `pages/vomnibar_page.js`)
  — in the omni Vomnibar (`o`, `O`, Cmd+T) row 1 is selected as you type, so Enter opens it.
  Up from row 1 clears the selection, and then Enter opens or searches exactly what you typed.
  Not applied when the query is an explicit URL (has a scheme, a `/` path or a `:port`). Enter
  pressed before the latest suggestions arrive waits for them, so a fast type+Enter opens the
  top match for what is in the box. `uv run scale/test_autoselect.py` checks it end to end
  (stock Vimium fails most of its checks).
- **Arc-style Vomnibar** (`PATCH(arc)`; `background_scripts/completion/arc_ranking.js`) — the
  omni Vomnibar ranks every row with one score, like Arc's Command Bar:
  - a **web search** row is always offered (Enter on it = Chrome's default search for the text),
    at a fixed score: prefix matches (title starts with the query, or a site's front page does)
    go above it, word-start matches only with enough recency/frequency, mid-word matches never;
  - at equal strength: tabs, bookmarks, history; caps of 3 tabs, 2 bookmarks, 4 history, 2 past
    searches, 8 rows in all; the page you are on sinks to the bottom;
  - Arc's same-title-same-site de-dup for web apps (`TITLE_HOST_GROUPS` in `page_identity.js`:
    claude.ai and its artifact frames, Notion, Figma, Linear, GitHub, Slack, Google Calendar and
    Maps), ignoring unread counters, Slack's "N new items" and a " - Claude" suffix;
  - search results pages in history show once as **past search** rows, under the web search;
  - sign-in, SSO and redirect pages never show from history;
  - text that is a URL (`example.com`, `localhost:3000/x`, `https://…`) gets a **url** row
    first, as Arc keeps a typed URL first, so Enter opens it even if you never visited it;
  - `go/<name>` gets a **go link** row first (URL template in `local_config.js`);
  - sites in `HIDDEN_HOSTS` (`local_config.js`; `app.slack.com`, which has its own Hammerspoon
    shortcut) are never looked at: `hidden_hosts.js` drops them where each source is read (history
    cache, tab/bookmark/domain completers, the Ctrl+Tab switcher, `^`), so they are never matched,
    ranked or counted;
  - open tabs are never hidden by de-dup (two Claude chats can both be titled "Claude"); the
    sign-in filter matches paths like `/login` and `/sso/`, so a real page at such a path is
    hidden from history too.
  Arc doesn't publish its algorithm; the signals come from a reverse-engineering of Arc 1.17x
  (github.com/MartinPTielemans/ilo/issues/1396), the weights are ours (header of
  `arc_ranking.js`). `node scale/test_arc_ranking.mjs` checks the ranking.
- **Vomnibar look** (`PATCH(vomnibar-ui)`; `pages/vomnibar_page.css`, `generateHtml` in
  `completers.js`, the frame size in `content_scripts/vimium.css`) — styled like the Ctrl+Tab
  panel: a centred rounded panel (680px max) at 15% from the top, a borderless search field,
  rows with a favicon (a magnifier for searches), title, URL and a small source label, a soft
  blue highlight; light/dark follow the system.
- **Arc-style Ctrl+Tab** (`PATCH(tab-switcher)`; `background_scripts/tab_switcher.js`, panel in
  `content_scripts/tab_switcher.js`) — tap Ctrl+Tab and let go to flip to the previous tab; keep
  holding Ctrl and a panel of the 5 most recent tabs (title, site, icon; no previews) appears,
  Tab / Shift+Tab move the highlight, letting go of Ctrl switches, Esc cancels. No tab is
  activated until you let go, so the recency order stays frozen during a walk. Chrome can't bind
  Ctrl+Tab or see Ctrl being released, so Hammerspoon (DotFiles `hammerspoon/init.lua`) sends three
  extension shortcuts: `tabSwitcherNext` (Ctrl+Shift+.), `tabSwitcherPrevious` (Ctrl+Shift+,),
  `tabSwitcherCommit` (Ctrl+Shift+End). With `vomnibarInNewTab` that is Chrome's limit of 4
  suggested shortcuts. Tabs you haven't visited since Vimium started are ordered by Chrome's
  `lastAccessed`. No panel on pages Vimium can't run on (chrome://, Web Store); switching still
  works there. `uv run scale/test_tab_switcher.py` checks it end to end.
  A link you open in a background tab (Cmd+click, middle click) comes first in that page's list
  until you visit it, so open a link, then Ctrl+Tab lands on it. Tabs opened from another page, Cmd+T
  tabs and restored tabs don't count. The list of such tabs lives in `chrome.storage.session`,
  apart from `tabRecency`, so `^` and the Vomnibar's tab scores don't change.
- **Keyword launchers switch to the open tab** (`PATCH(keyword-tab)`; `keywordLaunchUrl` and
  `findTabForUrl` in `arc_ranking.js`, `launchRows` in `completers.js`) — a custom search engine
  with no `%s` (`gcal: https://calendar.google.com`) opens a site. Typing just its keyword (`gcal`)
  or the keyword and a space (`gcal `) gives a row for the most recent open tab on that site at or
  below the URL's path, so Enter switches to it. With no such tab, `gcal` gets a row that opens
  the URL.
- **`pulls <n>`** (`PATCH(pulls)`; `pullRequestNumber` and `pullRequestMatches` in
  `arc_ranking.js`) — also `pull`, `pr`, `prs`, `#<n>`. One row per repo where PR `<n>` is open
  in a tab or in history: open tabs first (Enter switches), then by last visit, each linking to
  the PR's main page. If no repo has it, one row for `DEFAULT_PR_REPO` (`local_config.js`,
  `scaleapi/agent-resource-plane`).
- This `scale/` folder (tests + notes). Chrome ignores it; keep it free of
  `__pycache__` (Chrome refuses to load an extension containing `_`-prefixed names).

## Updating to a new upstream release

Review the release's diff for new network calls, permissions or remote code, then:

```sh
cd ~/workplace/DotFiles/companies/active/vimium
git fetch upstream --tags
git rebase --onto <new-tag> <old-tag> main
uv run scale/test_vomnibar.py              # the open tab must be #1
uv run scale/test_autoselect.py            # Enter / web search / go-link, end to end
uv run scale/test_tab_switcher.py          # Arc-style Ctrl+Tab
node scale/test_arc_ranking.mjs && node scale/test_page_identity.mjs
git push --force-with-lease origin main
```

Then commit the new submodule pin in DotFiles and click reload on Vimium in
`chrome://extensions`.

## test_vomnibar.py

Loads a Vimium folder into a throwaway headless Chromium (fake `*.test` sites,
empty profile), types a query into the Vomnibar and prints the ranked
suggestions. `--ext <folder>` to test another build, `--headed` to watch,
`--help` for custom history/tabs/query. First run:
`uv run --with playwright playwright install chromium`.

## Settings this setup relies on (Vimium Options)

No custom key mapping is needed for Cmd+T any more. After loading/reloading, confirm the
shortcut in `chrome://extensions/shortcuts` (Vimium -> "Open the Vomnibar in a new tab" =
Cmd+Shift+,); Chrome drops a suggested key that clashes with another extension.

Custom search engines:

```
gcal: https://calendar.google.com Google Calendar
```

## bench_vomnibar.py

Times trigger -> Vomnibar visible and focused, per build, in a throwaway headless Chromium:
`uv run scale/bench_vomnibar.py --build base=<dir> --build new=<dir>` (`--reps`, `--tabs`).
Covers the old page-keystroke path, the Chrome-shortcut path, a focused textarea, the
chrome:// fallback and a 30-tab memory delta.
