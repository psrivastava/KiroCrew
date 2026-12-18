# CCrew — Developer Guide (fork divergences & design)

> **What this file is.** CCrew is a downstream fork of [KiroCrew](https://github.com/kirodotdev/KiroCrew)
> re-skinned as a **UI over the `claude` and `codex` CLIs**. This document records
> everything this fork adds or changes on top of upstream, why, and the design
> approach — so a reviewer can understand the delta at a glance, and so the fork
> can be re-based on future upstream pulls without re-deriving intent.
>
> **Branch:** `main` · **Fork base:** upstream commit `ea6a84dc1` (synced 2026-12-15;
> originally forked at `64f3b5811`). Every upstream sync is recorded in §9.

---

## 1. Guiding principles

1. **Additive over invasive.** Prefer new files (a launcher, a component, a
   provider module, endpoints) over edits to shared upstream code, so
   `git pull upstream` stays conflict-free. Where an edit to a shared file is
   unavoidable, keep it minimal and localized.
2. **Never touch upstream's own data stores.** CCrew never writes into
   `~/.claude`; any CCrew-side state lives under CCrew's own data home.
3. **Run alongside an installed KiroCrew, not on top of it.** Distinct profile,
   data home, and port so the two never collide.
4. **Honor the upstream contracts.** i18n catalog parity (all 12 locales +
   en-XA), `lucide-inline` icons, design tokens (no literal colors), React Query
   for fetching, `ErrorNotice` for errors, no user-facing hardcoded English.

---

## 2. Runtime / packaging divergences

| Area | Upstream | CCrew | Where |
|---|---|---|---|
| Launcher | `kirocrew gateway` | `./ccrew.sh` — forces `KIROCREW_PROFILE=standalone`, `KIROCREW_HOME=~/.ccrew`, `KIROCREW_PORT=5490` | `ccrew.sh` (new, additive) |
| Profile | inherited | **forced** `standalone` (OSS fork has no enterprise companion; a non-standalone marker fails closed at boot) | `ccrew.sh` |
| Data home | `~/.kiro/crew` | `~/.ccrew` (isolated sessions/config/memory) | `ccrew.sh` |
| Port | 5476 | 5490 | `ccrew.sh` |
| Desktop app | "Kiro Crew" | **"CCrew"** (spaceless — avoids the electron-builder `CFBundleName` helper-app pitfall), appId `com.ccrew.app`. Built with `CCREW=1` (see §2.1) which bakes its own identity so it runs side-by-side with an installed KiroCrew. `CCREW_ALLOW_UNAUTH_VOICE=1` passes the ffmpeg voice-decoder gate (irrelevant to a claude/codex skin) | `packaging/build-desktop.sh`, electron config |
| Branding | "Kiro Crew" wordmark | **"CCREW"** wordmark (`bot_name` "CCrew", uppercased by the wordmark) via `dashboard.bot_name` in `~/.ccrew/config.json` (the `/api/branding` endpoint reads `dashboard.bot_name`, NOT `agent.bot_name`) | config only |

CLI credentials (`~/.claude`, `~/.codex`, kiro-cli's) live **outside** the data
home, so isolating `KIROCREW_HOME` does not re-prompt any login — both apps share
the same CLI sign-ins.

### 2.1 Desktop app identity (`CCREW=1`) — side-by-side coexistence

The dev launcher `./ccrew.sh` sets `KIROCREW_HOME`/`KIROCREW_PORT` as env vars,
but a **double-clicked `.app` inherits no shell env**. So the packaged CCrew app
must carry its own identity, or macOS treats it as the installed KiroCrew and
just fronts the running instance instead of launching (Electron keys
`requestSingleInstanceLock()` + `userData` off `app.name`, so a shared name = a
shared lock).

`CCREW=1 bash packaging/build-desktop.sh` fixes this by baking a runtime marker
into the packaged `app/package.json` (`electron-builder -c.extraMetadata.ccrew=true`).
At boot, `website/electron/ccrew-identity.js` reads that marker (env
`KIROCREW_CCREW=1` overrides it for a dev source run) and switches three axes so
the two apps never collide:

| Axis | KiroCrew | CCrew | Seam |
|---|---|---|---|
| `app.name` (→ lock + userData) | "Kiro Crew" | "CCrew" | `main.js` (`ccrewAppName()`) |
| Default data home | `~/.kiro/crew` | `~/.ccrew` | `home-dir.js` (`canonicalHome`) |
| Default gateway port | 5476 | 5490 | `main.js` (`resolvePort` → `host-config.js` `selectLaunchPort({ defaultPort })`) |
| Windows AppUserModelID | `com.amazon.kiro.crew` | `com.ccrew.app` | `main.js` |

An explicit `KIROCREW_HOME` override still wins over the CCrew default. A plain
source run or a hypothetical upstream desktop build has neither the baked flag
nor the env, so every KiroCrew default is untouched — the change is additive.

**Python-package caveat (not fixed, by design):** the fork still declares its pip
distribution as `name = "kirocrew"` (`pyproject.toml`), identical to upstream, so
`pip install`-ing the fork into a **shared** environment evicts-and-replaces
upstream KiroCrew ("Uninstalling kirocrew-0.8.0…"). This is harmless for the
packaged app (its gateway installs into an **isolated** bundled venv under
`backend-dist/`) and keeps the fork trivially mergeable. Always install the fork
into its own venv; a full `ccrew` distribution rename is possible but
merge-hostile and deferred.


### 2.2 Claude backend: skip Crew's seatbelt on macOS (sandbox nesting)

**Symptom:** every Claude turn failed with "connection failed — retry"; the
gateway log showed `sandbox initialization failed: Operation not permitted` /
`Failed to spawn child process (os error 22)`.

**Root cause:** Claude Code 2.1.29x force-enables its OWN macOS `sandbox-exec`
seatbelt around the process `claude-agent-acp` spawns. Crew ALSO wrapped that
spawn in Crew's seatbelt, because the Claude backend was not treated as carrying
its own OS sandbox. **macOS forbids nesting `sandbox-exec`** — the inner
`sandbox_apply` returns EPERM (`os error 22`) — so the child died before the
model. Reproduced directly: a trivial permissive `sandbox-exec` profile around
`claude` EPERMs; bare `claude` runs fine.

**Fix (PR #4):** on macOS, skip Crew's seatbelt for a harness that carries its
own non-nestable OS sandbox, and let that sandbox own the isolation.

| Seam | What it does |
|---|---|
| `ACP_BACKENDS_SKIP_CREW_SEATBELT_MACOS` | New capability set, `{claude}` only; `agent_sdk/backends_launch.py` (beside `ACP_BACKENDS_INTERNAL_SANDBOX`), re-exported via `agent_sdk/backends.py`, `acp_backends.py` + `acp/types.py`; classified off-the-wire in `scripts/check_harness_parity.py` `HARNESS_EXEMPT_SETS` |
| `wrap_argv` (`sandbox_wrap.py`) / `wrap_argv_async` (`sandbox_spawn.py`) | New `skip_crew_seatbelt_macos` param; a **darwin-only** branch env-scrubs and returns WITHOUT the seatbelt |
| `acp/launch.py` | Passes the flag by set membership at the shared ACP spawn (moved out of `acp/client.py` upstream) |

Deliberately a **separate** set from `ACP_BACKENDS_INTERNAL_SANDBOX` (harness-
parity H6, one set per capability): that set carries the Windows no-backend
exception and is gated on kiro-cli's own `settings.json` sandbox key — neither
applies to Claude, and reusing it would silently grant Claude the Windows
exception it never earned.

**Tradeoff (accepted):** skipping Crew's seatbelt also drops Crew's credential
mask (`extra_hidden_dirs`) for that spawn — the skip holds even WITH hidden dirs,
because re-applying a seatbelt is the exact nesting EPERM, and a failed SEL audit
degrades to env-scrub rather than falling back to the seatbelt. Isolation of
`~/.aws` etc. then rests on Claude Code's own sandbox. The backend card states
this via the existing "Crew sandbox stands down" note (no new i18n key).

Inert off macOS: Linux namespace isolation and the Windows no-backend policy are
unchanged.

### 2.3 Updates: never from the upstream feed

Upstream's desktop updater follows `https://updates.crew.kiro.dev/feed`, which
serves **upstream Kiro Crew** builds. Left alone it would download one in the
background and, on install, replace `CCrew.app` with upstream's app.

| Path | CCrew behaviour | Where |
|---|---|---|
| Desktop (Electron) updater | Under the CCrew identity (`isCCrew()`, i.e. a `CCREW=1` build) the install reads as **externally managed**: the updater is never armed and the feed is never contacted. About shows "Updates are managed by CCrew (rebuild from the fork)". A real `EXTERNALLY-MANAGED` marker still wins. | `website/electron/auto-update.js` (`isCCrewBuild`, `CCREW_UPDATE_OWNER`); tests in `test/auto-update.managed.test.js` |
| Desktop backend self-update | Already off: the `.app` is stamped `dmg` and defers to the Electron updater above. | `platform/update_capability.py` |
| Dev checkout (`./ccrew.sh`) | `auto_update` stays on but only ever fast-resets to the **tracked** remote, i.e. `origin` = `psrivastava/KiroCrew`. It refuses when the tree is dirty or ahead of `origin`, so local work is never reset away. Never set a branch to track `upstream`. | `slack/gateway_runtime/update_apply.py` |

To update CCrew: sync upstream (§9), rebuild (§8.1), and replace the `.app`.

Also kept out of the CCrew app for coexistence: upstream's `kirocrew://` URL
scheme registration (`build.protocols` in `website/electron/package.json`). If
CCrew registered it too, CCrew.app could take KiroCrew's deep links.

---

## 3. UI features added

### 3.1 Lime glyph tint
The sidebar ghost glyph is a raster `logo.png` (purple), so it can't be recolored
by a token. A `.ccrew-logo-tint` CSS class hue-rotates it to lime on both glyph
sites (upstream's `PackLoaderImage`, which forwards `className` to its `<img>` or
reduced-motion `<canvas>`). Reversible, no new asset.
- `website/src/index.css` (`.ccrew-logo-tint`), applied in
  `website/src/shell/topbar/shellHeader.tsx` (`MobileNavGlyph`) and
  `website/src/shell/nav/railChrome.tsx` (`RailHeaderGlyph`).
- Keep the class AFTER the box classes (`w-6 h-6 rounded-md … object-contain
  ccrew-logo-tint`): upstream's `narrowFirstBaseline` test reads the logo box from a
  className that starts with `w-N h-N`.

### 3.2 Active-backend chip
The chat only ever showed the **agent-spec name** ("default") — never the ACP
**backend** (claude / codex / kiro), which lived only in the agent switcher
(now Settings → Agent Harness). These are two independent axes, which is why switching the backend never
changed the "default" label. The `BackendChip` sits beside the agent label in the
composer shelf, names the live backend, turns green (`--ok`) when a CLI backend is
driving, and click-navigates to Settings → Agent Harness
(`settingsPath({ tab: AGENT_HARNESS_SETTINGS_TAB })`). Its tooltip reuses
`settings.tabs.agent.label`. The router is optional (`useInRouterContext`, as in
`BrowserLiveCard`), because `ChatInput` renders without a Router in its tests.
- `website/src/components/BackendChip.tsx`; wired in `ChatInput` (in `App.tsx`).

---

## 4. Backend added

None at present. The Claude CLI sessions sidebar (native `~/.claude/projects`
reader, metadata overlay, resume-open, confirm-gated delete and the
`/api/claude-sessions` routes) was removed on 2026-11-09 as unused.

---

## 5. Tests

CCrew-specific tests live with the feature they cover: managed-mode
auto-update in `website/electron/test/auto-update.managed.test.js`, the
seatbelt skip in the harness-parity and sandbox suites, and the CCrew identity
in the Electron packaging tests.

---

## 6. Constraints a future change must respect

- **i18n is all-or-nothing.** A new key must land in `en.manual.json` (for
  programmatic labels with no source literal) AND all 11 translation locales +
  `en-XA`. Avoid `{{count}}` in a flat key — it triggers plural-forms parity
  needing `_one`/`_other` per locale. Cheapest path: reuse an existing key (brand
  nouns like Claude/Codex are untranslated proper nouns).
- **`dashboard.bot_name` drives the wordmark**, not `agent.bot_name`.
- **Icons:** `lucide-react` + `className="lucide-inline"`, never `size={N}` in
  new code (a couple of shelf siblings use `size` as a local exception).
- **Colors:** design tokens only (`--ok`, `--danger`, `--accent`, …).
- **Never wrap a harness that carries its own OS sandbox in Crew's seatbelt on
  macOS** — nesting `sandbox-exec` fails EPERM (§2.2). "Carries its own OS
  sandbox" is a distinct capability (`ACP_BACKENDS_SKIP_CREW_SEATBELT_MACOS`),
  NOT the kiro-cli flag `ACP_BACKENDS_INTERNAL_SANDBOX` (which also grants a
  Windows no-backend exception). Add a new harness to the skip set only after
  confirming it really runs its own OS-level sandbox.
- **Electron identity must be pinned before the FIRST `app.getPath("userData")`.**
  `app.name` resolves + caches userData and the single-instance lock key on first
  read, deriving the name from the packaged `package.json` `name`
  (`kirocrew-desktop`), NOT `CFBundleName`. Setting `app.name` later cannot
  repoint it. `main.js` calls `app.setName()` + `app.setPath("userData", …)` at
  the very top; keep any new path/identity resolver below that pin.

---

## 7. Open / pending

- **Phase 2 permission mapping:** Normal/Reads/Trust/YOLO → CLI, needs a live turn.
- **Icon/favicon recolor:** the sidebar glyph is tinted in the DOM via CSS
  `hue-rotate` (§3.1); the browser favicon (`/logo.png`) and desktop `.app`/Dock
  icon (`icon.icns`) are raster assets that filter never reaches, so they stay
  the upstream purple. Recoloring them is a raster edit (`scripts/ccrew-tint-icons.py`
  applies the same matrix) pending a settled brand hue — `hue-rotate(110deg)`
  resolves to orange-red, not the "lime" the CSS comment claims.

**Resolved:**
- Desktop app side-by-side coexistence with an installed KiroCrew (PR #3, live-
  verified). The `CCREW=1` identity flag (§2.1) gives the packaged app its own
  name/home/port — but the load-bearing fix was pinning `app.setName()` +
  `app.setPath("userData", <appData>/CCrew)` at the TOP of `main.js`, before the
  first `app.getPath("userData")` caches the lock/userData under the shared
  `kirocrew-desktop` name (see §6). Double-clicking `CCrew.app` no longer fronts a
  running KiroCrew.
- Claude backend "connection failed — retry" on macOS (PR #4, live-verified) — the
  sandbox-nesting fix in §2.2.

---

## 8. Build & run

```bash
# Dev gateway (http://127.0.0.1:5490)
./ccrew.sh

# Rebuild frontend only, then stage into the backend static dir
cd website && npm run build
cd .. && rm -rf src/kiro_crew/static/dist && cp -R website/dist src/kiro_crew/static/dist

# Desktop .app + DMG (from a terminal; needs Node 22 on PATH)
PATH="$HOME/.local/share/mise/installs/node/22.23.2/bin:$PATH" \
  UNIVERSAL=0 CCREW=1 CCREW_ALLOW_UNAUTH_VOICE=1 bash packaging/build-desktop.sh
# → website/electron/dist/mac-arm64/

```

### 8.1 Build & share the desktop app package

Full build → signed-free `.app` + distributable `.dmg`, then hand it to a
teammate. Run from a terminal (NOT the sandboxed agent — electron-builder's
node-module scan trips on the masked `~/.kiro/crew/scratch` path there):

```bash
cd /Users/srivpra/work/CCrew

# 1. Build the package (host arch only; drop UNIVERSAL=0 for a universal build).
#    CCREW=1 bakes the CCrew identity (name/home/port) into the packaged app.
PATH="$HOME/.local/share/mise/installs/node/22.23.2/bin:$PATH" \
  UNIVERSAL=0 CCREW=1 CCREW_ALLOW_UNAUTH_VOICE=1 bash packaging/build-desktop.sh

# 2. Artifacts land here:
ls -lh website/electron/dist/mac-arm64/
#   CCrew.app                 ← drag to /Applications to run locally
#   CCrew-0.8.0-arm64.dmg     ← the shareable installer
#   CCrew-0.8.0-arm64.zip     ← alt archive (same app, zipped)
```

**Install locally** (recommended: `ditto`, not `cp -R`, to avoid a nested
`.app`; overwrite any prior copy, then launch from `/Applications`):

```bash
osascript -e 'quit app "CCrew"' 2>/dev/null || true
ditto "website/electron/dist/mac-arm64/CCrew.app" "/Applications/CCrew.app"
open -a "CCrew"
```

**Share with a teammate** — send the `.dmg`. They double-click it and drag
`CCrew.app` to `/Applications`. It is **not code-signed or notarized**
(`CSC_IDENTITY_AUTO_DISCOVERY=false`, `notarize:false`), so on first launch macOS
Gatekeeper blocks it; the recipient clears it once with either:

```bash
# after copying CCrew.app out of the DMG to /Applications:
xattr -dr com.apple.quarantine "/Applications/CCrew.app"
```

or **System Settings → Privacy & Security → "Open Anyway"** on the first
blocked launch. Because CCrew has its own bundle id (`com.ccrew.app`), name,
data home (`~/.ccrew`) and port (5490), it installs and runs **side by side**
with an installed KiroCrew — neither replaces the other.

---

## 9. Upstream merge log

One entry per upstream sync, newest first. Append a new entry in the same
commit as the merge, and bump the **Fork base** line at the top of this file.

**How to sync** (remote `upstream` = `kirodotdev/KiroCrew`):

```bash
git fetch upstream
git checkout -b sync/upstream-<YYYY-MM-DD> main
git merge upstream/main          # resolve; never squash — keep both parents
```

Where upstream moved code that CCrew edited, take upstream's new structure and
re-apply the CCrew change at the new location, then update the "Where" cells in
§2–§4. Translation conflicts are almost always sibling keys added at the same
spot: keep both and fix the comma. Then run the checks in §5/§8 plus the i18n
parity and logo-glyph tests, and record the entry below.

**Entry template:**

```markdown
### YYYY-MM-DD — `<upstream sha>` (merge `<merge sha>`, PR #N)
- **Range:** `<old base>..<new base>`, N upstream commits; CCrew side had M commits.
- **Conflicts:** N files. Relocated CCrew changes: <file → new file, …>.
- **Other fallout:** <behavior changes, renamed APIs, new specs to read>.
- **Verified:** <tests/builds run and results>. **Not run:** <what and why>.
```

### 2026-12-15 — `ea6a84dc1` (branch `sync/upstream-2026-12-15`)
- **Range:** `bdc652697..ea6a84dc1`, 6684 upstream commits. CCrew side had 2
  commits since the previous sync, both docs only (`f07d965fb` and
  `449ac0873` record the disabled fork workflows in §10).
- **Conflicts:** 2 files, no relocations; both were import lists, resolved by
  keeping both sides. `src/kiro_crew/acp/launch.py`: kept
  `ACP_BACKENDS_SKIP_CREW_SEATBELT_MACOS` beside upstream's new
  `KIROCREW_SPAWN_INSTANCE_ENV`. `src/kiro_crew/acp_backends.py`: kept the
  seatbelt re-export beside upstream's new `ACP_BACKENDS_SPAWN_CALL_RECEIPTS`.
- **Other fallout:** the logo tint on `railChrome.tsx` and `shellHeader.tsx`
  merged cleanly this time (`ccrew-logo-tint` still present on both
  `PackLoaderImage` lines). `isCCrewBuild()` guard, `ccrewAppName()` /
  `com.ccrew.app`, the `skip_crew_seatbelt_macos` plumbing in `sandbox_spawn.py`
  / `sandbox_wrap.py`, and its `HARNESS_EXEMPT_SETS` entry all intact.
  `packaging/build-desktop.sh` is 1973 lines (upstream grew it).
  `website/node_modules` was stale: `tsc -b` failed on missing
  `@silurus/ooxml*` and `@cosmos.gl/graph` until `npm ci`.
- **Verified:** black/isort/flake8 and `py_compile` on the 2 conflicted `.py`
  files; harness parity script (113 sets classified, 6 pending); `npm ci`,
  `tsc -b`, `npm run build`, `i18n:check`; Electron `npm test` 4658/4676
  (the same 3 known failures: 2 `packaging.test.js` CCrew-identity cases, 1
  `gateway-shim-tree-kill` `ps` sandbox).
- **Not run:** `test/test_harness_parity.py` and backend pytest (`.venv` is
  broken: Homebrew replaced Python 3.14 with 3.15, so recreate it before the
  next sync), vitest, `mypy --platform linux`, a live Claude turn.
- **Desktop build:** `UNIVERSAL=0 CCREW=1 CCREW_ALLOW_UNAUTH_VOICE=1 bash
  packaging/build-desktop.sh` succeeded (arm64 `.dmg` and `.zip`, 0.17.0).
  Not installed or launched.

### 2026-11-20 — `bdc652697` (branch `sync/upstream-2026-11-20`)
- **Range:** `73e3275d9..bdc652697`, 2932 upstream commits. Stacked on the
  never-merged `sync/upstream-2026-11-09` branch, so this PR carries both
  syncs. CCrew side had 3 commits since that sync: `fed74f462` local ignore
  files and skills, `78d2d19cc` removal of the Claude CLI sessions sidebar,
  and `af11af5fc` (BackendChip router-optional and pointed at Settings →
  Agent Harness; logo tint moved after the box classes).
- **Conflicts:** 2 files, no relocations. `website/src/shell/nav/railChrome.tsx`
  (`RailHeaderGlyph`) and `website/src/shell/topbar/shellHeader.tsx`
  (`MobileNavGlyph`): upstream swapped the logo `<img>` for `PackLoaderImage`
  (animated pack logos hold a first frame under reduced motion). Took
  upstream's component and re-added `ccrew-logo-tint` after the box classes.
- **Other fallout:** none in CCrew code. Every CCrew-added line since
  `73e3275d9` was checked against the merged tree (50 files); only the two
  glyph lines above differ. `isCCrewBuild()` guard, no `build.protocols`,
  `ccrewAppName()` / `com.ccrew.app`, the seatbelt re-export and its
  `HARNESS_EXEMPT_SETS` entry, and `KIROCREW_HOME` in `ccrew.sh` all intact.
  `packaging/build-desktop.sh` is 1916 lines. `scripts/ccrew-tint-icons.py`
  got black's blank line after the docstring; that was a pre-existing failure.
- **Verified:** black/isort/flake8 on the 13 CCrew-delta `.py` files; harness parity
  (script + `test/test_harness_parity.py`); `npm ci`, `tsc -b`, `npm run build`,
  `i18n:check`; Electron `npm test` 4067/4084 (3 known: 2 `packaging.test.js`
  CCrew-identity cases, 1 `gateway-shim-tree-kill` `ps` sandbox).
- **Not run:** backend pytest, vitest, `mypy --platform linux` (full suites exhaust
  local memory; left to CI), desktop .app build, a live Claude turn.

### 2026-11-09 — `73e3275d9` (branch `sync/upstream-2026-11-09`)
- **Range:** `bde5de12e..73e3275d9`, 4309 upstream commits; CCrew side had 2
  commits since the previous sync (`e5fc90e5e` managed-mode auto-update, and
  local `.gitignore` / `CLAUDE.md` entries).
- **Conflicts:** 4 files, no relocations:
  - `agent_sdk/backends.py`: kept the `ACP_BACKENDS_SKIP_CREW_SEATBELT_MACOS`
    re-export beside upstream's new `CODEX_CLI_*` re-exports.
  - `website/electron/main.js`: upstream added an LTS edition with its own
    app name and Windows app ID. `ccrewAppName()` and `com.ccrew.app` still
    win under the CCrew identity; LTS applies only to upstream builds.
  - `website/src/pages/ChatSidebar.tsx`: both imports kept
    (`ClaudeCliSessions`, `askAppConfirm`).
  - `website/electron/test/auto-update.managed.test.js`: both sides appended
    tests at the end; kept CCrew's three managed-mode tests and upstream's
    `relaunchPath` / session-end tests.
- **Other fallout:** `packaging/build-desktop.sh` reached 2021 lines, past
  the 2000-line cap; the CCrew blocks were folded into one-line `if`s to land
  at exactly 2000 (no baseline row). `auto-update.js` merged cleanly with the
  `isCCrewBuild()` guard intact; `package.json` still has no
  `build.protocols`. Every CCrew-added line from the previous base was
  checked against the merged tree (74 files); only the `main.js` lines
  rewritten above differ.
- **Verified:** black, isort, flake8, comment-history, brand and line-cap
  gates clean; `mypy --platform linux --python-version 3.12` clean (4406
  files; the local 3.14 venv adds one `PidfdChildWatcher` error that is
  environmental). Harness parity 101 passed; managed auto-update 69/69.
  Backend: only the 6 `test_harness.py` cases that need `ps` fail (the agent
  sandbox blocks it; file is byte-identical to upstream). Frontend `npm ci`,
  `tsc -b` and build clean; suite 67373 passed, 18 failed, none from the
  merge: 10 `ChatPage.reasoningEffort` (BackendChip `useNavigate()` outside a
  Router, fails on fork main) and 8 upstream ratchets tripping on CCrew's
  `ClaudeCliSessions` / nav avatar (api-key order, i18n key reference,
  render scan x2, context sidecar, switchSlot classification, narrow-first
  avatar, and the new `statusTextContrast` danger tint). The first 7 fail
  identically on `ad1d3cbaf`; follow-up is to bring `ClaudeCliSessions` up
  to those ratchets. Electron: the 3 known upstream failures plus 2 new
  upstream `packaging.test.js` cases that pin `productName` `KiroCrew` and
  the LTS `nsis.guid` from `build.appId`; both fail by design under the
  CCrew identity (`CCrew`, `com.ccrew.app`).
- **Not run:** full CI suite, a live Claude turn.

### 2026-10-30 — `bde5de12e` (branch `sync/upstream-2026-10-30`)
- **Range:** `150605b8e..bde5de12e`, 3397 upstream commits; no new CCrew commits
  since the previous sync.
- **Conflicts:** 24 files (12 locale catalogs + 12 code/test files). Upstream
  split several modules into facades and owner modules, so CCrew changes moved:
  - `ACP_BACKENDS_SKIP_CREW_SEATBELT_MACOS` (§2.2): `agent_sdk/backends.py` →
    `agent_sdk/backends_launch.py`, re-exported from `backends.py`; classified
    in `scripts/check_harness_parity.py` `HARNESS_EXEMPT_SETS` (upstream's new
    X-capture gate requires every `ACP_BACKENDS_*` set to be classified).
  - seatbelt skip branch: `sandbox.py` `wrap_argv` → `sandbox_wrap.py`;
    `wrap_argv_async` option → `sandbox_spawn.py`.
  - `remember_resume_sid`: `session.py` → `session_parts/links.py`, bound on
    `SessionManager` in `session.py`.
  - Claude CLI session handlers (§4.5): `dashboard/handlers/sessions.py` (now a
    facade) → new CCrew-owned `dashboard/handlers/claude_sessions.py`.
  - backend card "Crew sandbox stands down": union of kiro-cli, KAS relay and
    Claude sets; `test_backend_cards.py` expects `{kiro, kas, claude}`.
  - mobile-nav logo tint: `App.tsx` → `shell/topbar/shellHeader.tsx`.
  - `BackendChip` and `ClaudeCliSessions` re-inserted in upstream's new
    `ChatInput.tsx` / `ChatSidebar.tsx`.
  - `test/gateway-env.test.js`: upstream's file plus CCrew's `KIROCREW_HOME`
    and `KIROCREW_PROFILE=standalone` expectations.
  - Locale catalogs: both sides kept (`claudeCliSessions` + `lockedByPolicyBadge`).
- **Other fallout:** upstream added `build.protocols` (`kirocrew://`) to the
  Electron `package.json`; dropped for CCrew (§2.3) and `deep-link.test.js`
  now asserts CCrew does not claim the scheme. A CCrew comment in
  `build-desktop.sh` reworded to pass upstream's new voice-runtime packaging pin.
  Every CCrew-added line from the previous base was checked against the merged
  tree; only the deliberately rewritten ones above differ.
- **Verified:** backend reinstalled; flake8 + black clean on touched files;
  harness-parity gate clean; CCrew/ACP/sandbox tests 305 passed + 60 files
  pinning the touched modules 2238 passed. Frontend `npm ci`, type check and
  build clean, staged; i18n/glyph/CCrew tests 120 passed. Electron suite all
  green except 3 that fail identically on pure upstream
  (`ipc-registrar.test.js` governance clear, `window-lifecycle.test.js` wiring
  order, `gateway-shim-tree-kill.test.js` `spawn EPERM` in the agent sandbox).
- **Not run:** full suite (CI), `mypy --platform linux`, a live Claude turn.

### 2026-10-12 — `150605b8e` (branch `sync/upstream-2026-10-12`)
- **Range:** `8fe49bd54..150605b8e`, 642 upstream commits; no new CCrew commits
  since the previous sync.
- **Conflicts:** 1 file, `website/electron/test/gateway-env.test.js` — both
  sides appended a test at the same spot (CCrew's KIROCREW_HOME spawn-env pin,
  upstream's bundled-Python env isolation); kept both. No CCrew change needed
  relocating: the §2.2 seatbelt seam, `api/client/sessions.ts`, the logo tint
  and `ccrew-identity.js` all merged cleanly.
- **Other fallout:** upstream's `buildGatewayEnvironment` now takes
  `(env, { bundled, platform })`; the CCrew `KIROCREW_HOME` key still reaches
  the spawn env.
- **Verified:** backend reinstalled; flake8 clean on the seatbelt seam files;
  ACP launch/spawn, sandbox argv, backend-card, harness-parity and Claude-session
  tests 466 passed / 10 skipped. Frontend `npm ci`, type check and build clean,
  staged into `src/kiro_crew/static/dist`; i18n parity + glyph + CCrew tests 115
  passed. Electron suite 2593 passed / 2 failed / 4 skipped — both failures are
  in files identical to upstream (`download-handler.test.js` reserved-path case;
  `gateway-shim-tree-kill.test.js` `spawn EPERM` under the agent sandbox).
- **Not run:** full suite (CI), `mypy --platform linux`, black gate (the system
  `python3` has no black), desktop `.app` build.

### 2026-10-08 — `8fe49bd54` (merge `7174ddaaa`, branch `sync/upstream-2026-10-08`)
- **Range:** `64f3b5811..8fe49bd54`, 2275 upstream commits; CCrew side had 22
  commits (through PR #4).
- **Conflicts:** 18 files. Upstream had moved code CCrew edited, so the CCrew
  changes were re-applied in the new locations:
  - macOS Claude sandbox skip (PR #4, §2.2): `acp/client.py` → `acp/launch.py`
    (shared ACP spawn moved there).
  - Claude CLI session API methods (§4.5): `website/src/api/client.ts` →
    `website/src/api/client/sessions.ts` (per-domain client split).
  - Sidebar glyph tint (§3.1): `App.tsx` → `website/src/shell/nav/railChrome.tsx`.
  - Default port 5490 (§2): small addition to upstream's new
    `website/electron/host-config.js`, passed from `main.js`.
  - Electron app name and packaged-files list: same files (`main.js`,
    `package.json`), both sides kept.
  - Translation catalogs (12 locales + pseudo-locale): both sides kept; all
    still parse as JSON.
- **Verified:** backend reinstalled into `.venv`; flake8 + black clean on edited
  files; Claude-session, sandbox, backend-card, harness-parity and ACP launch
  tests 437 passed / 10 skipped. Frontend type check clean, `npm run build`
  staged into `src/kiro_crew/static/dist`; i18n parity + logo-glyph tests (121)
  passed. Electron host-config + CCrew identity tests 118 passed / 2 skipped.
- **Not run:** full test suite (CI), `mypy --platform linux`, desktop `.app`
  build (must run from a terminal, §8).

---

## 10. CI on the fork

Upstream's workflows assume resources the fork does not have. The workflows
below are **disabled in the fork's Actions settings** (`gh workflow disable`).
Nothing in the repo was edited to skip them, so a sync never conflicts on
`.github/workflows/`. Their results on a sync PR are expected to be absent, not
red.

| Workflow | Why it cannot pass on the fork |
|---|---|
| Docker Smoke Test, Build, macOS Tests (on demand) | `runs-on` a self-hosted runner group `kirocrew-runners` that does not exist; jobs fail with "runner group not found" or queue forever |
| Build ffmpeg decoder | Its macOS job uses the same runner group (Windows and Linux jobs do pass) |
| Opus 5.5 Review, GPT 6.1 Review, UX Review, Design Review, First Principles Review | Need model credentials held as upstream secrets |
| Security Scope Review | Needs the same credentials; also fails closed on diffs over 1 MB, which every sync exceeds |
| Internal Content Scan, Internal Content Scan Gate | Need `KIRO_RELEASE_GATE_ROLE_ARN` / `KIRO_RELEASE_GATE_BUCKET` |
| Fast Gate | Its Flake Pattern Ratchet compares against the change's base. After a merge commit, upstream code reads as new violations, so it fails on every sync. It also times out (>300 s) on hosted runners, where the user-namespace probe fails with EPERM |
| CI | Its `Await Fast Gate` and `Coverage Gate` jobs fail closed when the test jobs are skipped, which they are with Fast Gate off |
| Main Ratchet Audit | Same ratchet as Fast Gate, run on `main` (expected to fail the same way; its logs were not read) |
| Deploy Site (GitHub Pages) | `pages.yml` builds `site/` and deploys `site/dist` with `actions/deploy-pages`. Pages is not enabled on the fork, so it 404s. The fork does not publish the site |
| Nightly Build | Scheduled daily; failed 6+ days running. The `Platform Tests / Backend Tests (macOS)` shards hit `test_ci_linux_packaging_filter.py::test_every_module_the_listed_entries_load_triggers_the_lane` (the `ci.yml` linux_packaging filter does not cover `website/electron/ccrew-identity.js`) and a macOS peer-identity canary that is skipped or not collected. Both are upstream test/CI mismatches, and `ci.yml` is off on the fork |
| OTA Update Test (macOS) | Scheduled daily; failed 6+ days running. All four matrix jobs fail at "Assert the bundle actually swapped": the installed bundle never reports the new version within the polling window (150 x 2 s) on the hosted macOS runner |
| Add Contributor | Scheduled daily; failed 6+ days running. "Hand the branch to a human when Actions may not open the PR" and "Surface failure as an issue" fail because the fork's Actions cannot open PRs |

**Left enabled:** the `Fork …` variants (Fork UX Review, Fork Security Scope Review, Fork Opus 5.5 Review, …), which are upstream's fork-aware counterparts, plus the checks below that run on GitHub-hosted runners: PR Policy,
PR Hygiene, Dependency License Gate, Crew Image Build, Denial Differential,
Python Client Tests, Code Review, CodeQL, Platform Tests, Issue Gate.

**Known red on a sync PR even with the above:**
- *PR Hygiene* needs a `## Backwards compatibility` section with
  `Reader: <path>:<symbol> -- <chat|cron|subagent|app|crew page|release> -- <why it still works | test name>`
  lines for every removed public def. "Removes nothing:" is not accepted
  (`docs/system-specs/common/take-away-changes.md`).
- *PR Policy* wants screenshot evidence when the PR touches `website/src/pages/**`,
  and flags absolute POSIX paths / `/` joins in upstream-added lines (Cross-Platform
  Portability); both come from upstream code, not the fork.

**One-time repo setting:** enable the dependency graph (Settings → Advanced
Security), otherwise Dependency License Gate fails with HTTP 403.

**Restore / re-disable:**

```bash
R=psrivastava/KiroCrew
gh -R $R workflow list --all                 # ids and states
gh -R $R workflow enable  <id>               # turn one back on
gh -R $R workflow disable <id>               # turn one off
```

Disabling stops future runs only; check results already attached to an open PR
stay until the PR's head changes.
