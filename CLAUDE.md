# NotchBox — Session Context Document (CLAUDE.md)

> Read this file at the start of every session. It is the single source of truth for what NotchBox is, how the repository is organised, how the app is built and runs, where every subsystem lives, what the conventions are, and what is currently work-in-progress. It is written for both humans and AI coding agents working inside this repository.

---

## 1. What NotchBox Is

**One-liner:** NotchBox is a personal macOS app that turns the MacBook's hardware notch into a hover-activated glass dashboard — music, devices, system telemetry, Claude usage, Wi-Fi/VPN, storage and dev servers, all readable in about a second without opening anything.

- **Platform:** macOS only (AppKit + WebKit). The app is a native Swift binary (`swiftc`) that renders its panels from HTML/CSS/JS inside `WKWebView`s. There is no Xcode project; the build is a shell script.
- **User:** exactly one person — the app's author, on their own MacBook all day. They glance at the notch while working and rarely stop to read. There is no multi-user story, no onboarding, no marketing surface.
- **Success test:** any state (what's playing, is the VPN up, is my battery low, how much Claude quota is left) can be understood in about one second from the notch, in either theme, without a click.
- **Visual identity:** first-party Apple grammar. A product render inside a single round-capped ring, frosted cards, `-apple-system` type, almost no text, colour used only for meaning (system green/red/amber). The author considers the device-ring widget to be, for all intents and purposes, Apple's design language, and wants every new module to match it.
- **Product principles (from `PRODUCT.md`, binding):**
  1. One idea per surface, and nothing that isn't useful.
  2. The object is the interface; data is a thin line around it.
  3. Balance matters more than quantity: not too much, not too little.
  4. Everything must work in both themes (light frosted `body.v5`, dark glass `body.v6`).
  5. Text ≥ 11px, AA contrast, visible keyboard focus, `prefers-reduced-motion` respected.
  6. **No invented data.** Music metadata that Spotify does not expose (BPM, key, energy, lyrics from Spotify itself) must never be shown as real; demonstration values must be labelled as demo data. (Lyrics are legitimately sourced from LRCLIB; see §11.)

The repository was created 2026-12-12 (first commit "Initial commit: NotchBox app, pages and design files"); it is young and moves fast. There is no README — **this document is the README-equivalent**.

---

## 2. Repository Map

Work happens in four important folders — `Sources/`, `design-assets/`, `scripts/`, `tray-port/`. The rest is mostly design exploration that could live anywhere.

| Path | Size | What it is |
|---|---|---|
| `Sources/` | 17 Swift files, ~0.7 MB | **The app.** Everything compiled by `build.sh`. |
| `tray-port/` | 20 files, ~0.6 MB | **The Tray subsystem's provenance and generators.** Original HTML app (`original-index3.html`), its extracted Swift (`orig-swift/`), and the Python scripts that mechanically generate `Sources/TrayPort_*.swift` and `tray-page.html`. |
| `scripts/` | 14 files, ~0.1 MB | Build/dev tooling: `dev`, signing helpers, and the HTML-lab Swiss army knives (`combine_html.py`, `unwrap_html.py`, `label_design.py`, `label_pages.py`, `render_text.py`). |
| `design-assets/` | 12 files, ~0.4 MB | `manifest.json` + 11 thumbnails (`t1.jpg`…`t11.jpg`) used by the in-app Design page as generic file-preview assets (real screenshots, PDFs, spreadsheets from the author's Mac). |
| `Design/` | 355 files, ~79 MB | **Design-lab archive.** Single-file HTML mocks organised by area (`Music/`, `Claude/`, `Boxes/`, `Dashboard/`, `Home/`, `Inspector/`, `WiFi:VPN:Telemetry/`, `Telemetry Logos:Icons/`, `Claude/Arena/`). Designs are chosen here before they are built in Swift. Also `Design/ground-truth-components.md`, an inventory of what the big Claude-usage lab files contain. |
| `Design Inspiration/` | 11 screenshots + `Telemetry/` | Reference screenshots that seeded the visual language. |
| `Devices/` | 26 files, ~1 MB | Product-render PNGs used inside device rings (MacBook Air, iPhone 16 Pro, AirPods, ProxCard case) plus competitor/LLM design experiments for the Devices row. |
| `Art/` | ~4 MB | `Album Cover - Brothers in Arms.jpg` (the canonical test cover) and test covers. |
| Root `*.html` | ~3.5 MB | Standalone design labs and pages: `home-current.html` (687 KB, current Home design lab), `nano-card.html` (**generated** — the iPod nano music card), `design-page.html` (**shipped** — Design tab), `folder-page.html` (**shipped** — Folder tab), `dashboard-lab.html`, `design-lab.html`, `design-lab-2.html`, `telemetry-lab.html`, `wifi-vpn-lab*.html`, `spotify-card.html`, `layout-editor.html`, `blank-lab.html`, `mock-blank-nano.html`, `design-notch-boxes.html`. |
| Root `*.js` | ~0.6 MB | `file-previews.js`, `specific-test-html.js` — inlined sample HTML files so a lab can open them same-origin in iframes and inspect them. |
| `PRODUCT.md` | 2.6 KB | Impeccable product-schema: platform, users, purpose, operating context, capabilities/constraints, brand commitments, evidence. **Binding for design decisions.** |
| `build.sh` | 2 KB | The entire build. |
| `AppIcon.icns` / `AppIcon-source.svg` | | App icon. |
| `brothers-in-arms.png` | 210 KB | Default album cover (base64-injected into the Home page at launch). |
| `.impeccable/` | small | Design-review artefacts (`review/` JPGs, `surfaces/` design-contract markdown per lab). |
| `gen-nano-card.py` | 8.6 KB | **Generated-file builder** for `nano-card.html` (see §17). |

`.gitignore` excludes `build/`, `.DS_Store`, `__pycache__/`, `node_modules/`, `.next/`, `.env*`, two HTML lab files that hold a private key (`/Untitled.html`, `/Design/Tray Test/Tray Test.html` — **never commit these**), and a saved chat transcript.

---

## 3. Building, Installing, Running

### 3.1 Build (`./build.sh`)

`build.sh` (zsh, `set -e`) is the whole pipeline:

1. `rm -rf build && mkdir -p build/NotchBox.app/Contents/{MacOS,Resources}`.
2. `python3 gen-nano-card.py` — regenerates `nano-card.html` from `Design/Music/music-lab-5.html` (see §17).
3. Copies resources into the bundle: `brothers-in-arms.png`, `tray-port/tray-page.html`, `nano-card.html`, `design-page.html`, `folder-page.html`, `scripts/combine_html.py`, `scripts/unwrap_html.py`, `AppIcon.icns`.
4. `swiftc -O -o build/NotchBox.app/Contents/MacOS/NotchBox Sources/*.swift` — all 17 files, no modules, no package manager.
5. Writes `Info.plist`: bundle id `local.notchbox`, `LSUIElement=true` (accessory app: no Dock icon, no app switcher), privacy strings for **Location** (Wi-Fi SSID), **Bluetooth** (AirPods battery), **AppleEvents** (Spotify control).
6. Signs with the stable **"NotchBox Dev"** identity if it exists in the login keychain, else ad-hoc with a designated requirement pinning `local.notchbox`.

### 3.2 One-time Mac setup

- `scripts/make-signing-cert` — creates a self-signed "NotchBox Dev" code-signing certificate (10-year RSA key) in the login keychain so every rebuild keeps the same identity and macOS stops re-prompting for Keychain/privacy access after each build.
- `scripts/trust-signing-cert` — marks that certificate trusted for code signing (asks for the login password). Undo: Keychain Access → NotchBox Dev → Get Info → Trust → "Use System Defaults".
- Optional tools the app shells out to (graceful if missing): `libimobiledevice` (`ideviceinfo` for iPhone battery), Spotify desktop app, NordVPN app, Claude Code CLI login (for usage), `networkQuality` (built into macOS), `system_profiler`, `lsof`, `git`.

Run the app by launching `build/NotchBox.app` (or its binary). It appears as a menu-bar status item (rectangle.topthird.inset.filled icon) with a single "Quit NotchBox" item, and lives at the notch.

### 3.3 Design-window mode (`--design-window`)

`build/NotchBox.app/.../NotchBox --design-window` runs as a regular app with a normal window hosting `design-page.html` (see §14). `scripts/dev` automates it without touching the mouse:

```
scripts/dev start            # launch the window (loads design-page.html from the repo folder)
scripts/dev js 'return document.title'
scripts/dev shot /tmp/x.png  # screenshot of the page only
scripts/dev reload | refresh | quit
```

IPC is file-based: writes `~/Library/Caches/NotchBox/dev/cmd.txt`, polls for `out.txt`. `DesignWindow.swift` implements the other end (it also serves `Design/` and the whole disk to the page).

---

## 4. Runtime Architecture

### 4.1 The panel (`Overlay` in `Sources/main.swift`)

- One borderless, non-activating `NSPanel` (`NotchPanel`, a `canBecomeKey` subclass) at window level 25, `collectionBehavior = [.canJoinAllSpaces, .fullScreenAuxiliary, .stationary, .ignoresCycle]`. It never becomes the active app; it stays ordered in forever and is **hidden with alpha, never `orderOut`** (orderOut detaches it from Spaces after swipe/full-screen changes). `reassert()` re-pins it on every Space change / screen-parameter change and on a 0.5 s watchdog (`tick()` → `onScreen()` via `CGWindowList` — AppKit lies about visibility after a Space change).
- Cursor: the panel never activates the app, so the app underneath would leave a text I-beam over the notch. NotchBox uses private WindowServer calls (`CGSMainConnectionID`, `CGSSetConnectionProperty` `"SetsCursorInBackground"`) plus a local mouse monitor to force the arrow cursor over the panel.
- Geometry measured at launch (`measure()`): the real notch rect from `NSScreen.auxiliaryTopLeftArea`/`auxiliaryTopRightArea`/`safeAreaInsets` (fallback: 180×32 centred). Panel = 800 × 376 (32pt notch strip + 344pt box); the web content area is 800 × 343. The glass box is an `NSVisualEffectView` (`.underWindowBackground`, `.behindWindow` blending) with rounded **bottom** corners only, a 1pt border, a tint layer, and (clear-glass style) a soft specular sheen gradient.
- **Notch styles** — one line switches them (`enum NotchStyle { case clearGlass, darkVibrancy }`, `let notchStyle = .clearGlass`). Each maps to a `StyleSpec` (material, appearance aqua/darkAqua, radius 30/26, border, tint, sheen, tab colours) and to the HTML theme token `__STYLE__` → `body.v5` (light frosted) or `body.v6` (dark glass).
- **Tab strip** (native `TabButton`s in the notch strip, hugging the notch either side): left **Home** and **Folder**; right **Tray**, **Sessions**, **Design**; a `GearButton` at the far right = **Settings**. Tab buttons currently draw DEBUG red measurement lines (live pt width) and dashed edge markers; white 1pt guide lines mark the notch's exact edges and bottom — all marked TEMPORARY/DEBUG in code.
- **Four stacked transparent web views**, one visible per tab:
  - `web` — the Home page (`Sources/HomeHTML.swift`, inlined string). Also hosts **Sessions** and **Settings** via `window.page(name)`.
  - `trayWeb` — `tray-page.html` (the ported Tray app).
  - `designWeb` — `design-page.html` (the Design library).
  - `folderWeb` — `folder-page.html` (projects/files browser).
  Above them sit `DropRoot` (window root that forwards drags to `trayWeb`), `DropShield` (transparent drag catcher active only while a file drag is airborne) and the temporary guide line.
- **Open/close:** hovering anywhere on the notch (a −4pt slack zone plus 40pt under it) opens; while a file is being dragged, the whole top 170pt of the panel counts as the notch and the box opens straight onto the **Tray** tab to take the drop. Closing: 0.25 s after the pointer leaves a −8pt inset of the panel — unless `holdOpen` (any host can request), a share sheet is active, a drag is leaving the tray, or QuickLook is visible. The box animates between notch size and full size in 0.28 s with `cubic-bezier(0.2, 0.9, 0.25, 1)`. On close, `designHost.sleep()` lets the Design page idle; if the panel had keyboard focus it is briefly ordered out and re-pinned to hand the keyboard back.
- **Tick loop:** 30 Hz timer drives hover/leave logic, drop-shield activation (pasteboard `changeCount` vs baseline), and the visibility watchdog.

### 4.2 Message bridges (JS ↔ Swift)

| Bridge | Message name | Protocol | Used by |
|---|---|---|---|
| `Bridge` (`Sensors.swift`) | `cmd` | plain string commands (`playpause`, `seek:0.4`, `pref:speed:0.7`, `country:fr`, `vpn`, `speedtest`, `tree`, `spconnect`, …) | Home page |
| `TrayHost` (`TrayPort_Host.swift`) | `nb` | JSON `{cmd, args}` with **reply** (`WKScriptMessageHandlerWithReply`), routes `ui.*`, `tray.*`, `clip.*` | Tray page |
| `DesignHost` (`DesignHost.swift`) | `nbd` | JSON `{op, path, …}` with reply: `index`, `indexCached`, `snap`, `snapSections`, `snapCancel`, `check`, `innerPage`, `create`, `lab`, `combine`, `unwrap`, … | Design page |
| `FolderHost` (`FolderHost.swift`) | `nbf` | JSON `{cmd, args}` with reply: `ui.ready`, `ui.hold`, `ui.tab`, `projects.list`, `project.open`, `config.open`, `sessions.list`, `fs.list`, `fs.preview`, `fs.search`, `fs.open`, `project.storage` | Folder page |

Data flows Swift → JS through `window.up(state)` (whole state every change), `window.upx(x)` (large Spotify extras: queue, liked, lyrics, cover palette), `window.tbTree(o)` (storage drill-down tree), and `NB.push(topic, payload)` (Tray/Folder topics). The Design page is request/reply only.

### 4.3 Data pump and cadences (while the box is open)

A 1 s timer calls `refreshData()`, which fills the `state` dictionary and calls `push()`. Music runs on its own `musicQ` (`.userInteractive`) so it never waits behind Bluetooth/VPN/Claude/speed-test work. Power-source changes push instantly via an IOPS run-loop source.

| Data | Source | Cadence |
|---|---|---|
| CPU (total + user/system split), memory (+parts), disk, Wi-Fi name, network throughput | `Sensors` (Mach, `vm_statistics64`, `ifaddrs`, CoreWLAN) | 1 s while open |
| Music (AppleScript read of Spotify) | `Sensors.music()` | every tick on `musicQ`, plus 0.25 s / 0.6 s re-reads after transport commands |
| Battery | IOKit power sources | instant (notification) + on open |
| NordVPN tunnel state | `SCDynamicStore` primary interface `utun*` + app running | 1 s |
| NordVPN location | `api.nordvpn.com/v1/helpers/ips/insights` (ephemeral session, cache-free) | 10 s while secured, 60 s otherwise, +2.5 s delay on change |
| Claude usage | Keychain (`security find-generic-password -s "Claude Code-credentials"`) → `api.anthropic.com/api/oauth/usage` | 60 s |
| Dev servers | `lsof -iTCP -sTCP:LISTEN -Fcn`, filtered to dev runtimes | 20 s |
| iPhone battery | `ideviceinfo -q com.apple.mobile.battery` (USB then Wi-Fi) | on usbmuxd attach + 60 s |
| Bluetooth devices (AirPods etc.) | `system_profiler SPBluetoothDataType -json` (heavy) | 90 s + on connect/disconnect events (debounced re-reads at 1 s and 4 s) |
| Storage tree | background `du` walk (`StorageScan`) | when free/total change materially |

---

## 5. `Sources/` — File-by-File Reference

- **`main.swift` (725 lines)** — `Overlay` (the whole shell: panel, box, tabs, web views, state, data pump, VPN country picker state machine, open/close), `AppDelegate`, `TabButton`, `GearButton`, `StyleSpec`/`NotchStyle`, private CGS cursor glue, `homePage()` (assembles the Home HTML: base64 cover → `__COVER__`, `nano-card.html` → `__NANO__`, theme → `__STYLE__`). Entry point at the bottom: `NSApplication.shared`, `--design-window` flag swaps in `DesignWindowDelegate` and `.regular` activation policy.
- **`HomeHTML.swift` (473 lines / ~508 KB)** — the entire Home page as one Swift raw string (`homeHTML`): CSS for both themes (`body.v5`/`body.v6` variables), the bento card markup, the settings page, and ~250 lines of JS (music clock, telemetry engine, device rings, VPN country popover, prefs). See §9.
- **`Sensors.swift` (408 lines)** — every read-only data source (§10) plus `Bridge` (the `cmd` handler) and `LocationAuth` (one-time Location prompt — macOS requires it before an app may read the Wi-Fi SSID).
- **`SpotifyLive.swift` (426 lines)** — Spotify Web API layer for the iPod design (§11).
- **`StorageScan.swift`** — background `du`-based storage tree (Node class, tidy/merge small children), JSON for the Telemetry storage drill-down; `refreshIfNeeded(total:free:done:)` keeps it cheap.
- **`PhoneWatcher.swift`** — raw unix-socket client to `/var/run/usbmuxd` (plist "Listen" protocol, 16-byte headers) — fires `Attached`/`Detached` when an iPhone appears (USB or Wi-Fi). No polling; reconnects every 5 s if usbmuxd restarts.
- **`PhoneLink.swift`** — tiny `NWListener` on TCP **:47865** so an iOS Shortcuts automation can report Low Power Mode: `GET /lowpower/on|off?k=<token>`. Token is a random UUID persisted as UserDefaults `phoneToken`. Also `/fake/max/on|off` (**TEMP test hook** that pretends an AirPods Max is connected).
- **`BluetoothWatcher.swift`** — IOBluetooth connect/disconnect notifications (instant events; the caller debounces the burst).
- **`DesignWindow.swift`** — `--design-window` mode: a regular window with `design-page.html`, a reload menu item, and the `cmd.txt`/`out.txt` poll loop backing `scripts/dev`.
- **`DesignHost.swift` (679 lines)** — the Design tab's backend (§14): folder scans (Spotlight + manual walk), live file watching (`FSEvents`-style roots, dirty marking), the `SnapshotQueue` (one hidden WKWebView that renders each lab to a cached JPEG card thumbnail, with per-file failure tracking), and ops to create/combine/unwrap labs.
- **`FolderHost.swift` (314 lines)** — the Folder tab's backend (§13): `FolderData` (projects, git status porcelain v1 with rename handling, directory listings with git badges and changed-descendant counts, fuzzy search with exact>prefix>contains>fuzzy scoring, per-project storage via `du`, Claude Code session reader for `~/.claude/projects/**/*.jsonl` — reads head+tail, extracts `ai-title`/`custom-title`/`summary`/first user prompt, caches by mtime), and actions (open in editor/terminal/Finder, run the project's startup command, `claude` / `claude --resume`).
- **`TrayPort_Host.swift`** — `NotchPanel`, `TrayWebView` (`acceptsFirstMouse`), `DropRoot`, `DropShield`, `NotchShim` (collapse callback so clip-paste can close the notch), `TrayHost` (tray/clip routes, `NSSharingServicePicker` with **anchored AirDrop** (`airdropAnchored`, `sharingService(_:sourceFrameOnScreenForShareItem:)`), `pushTray`/`pushClips`, `clean()` JSON sanitizer that converts non-JSON types). **Hand-evolved; see §17 warning.**
- **`TrayPort_Tray.swift`** — the Tray: dropped/copied items are **copied into the app's own store** (`slot()` directory) with JSON index; thumbnails; `list/remove/clear/open/reveal/copyPaths/airdrop/preview`; `convert` (images→jpg/png/tiff/heic, docs→pdf/docx/txt), `makePDF` (multi-item), `zip`.
- **`TrayPort_Clipboard.swift`** — clipboard history: 0.5 s pasteboard poll, `Clip` records (text/images/files; `classify` → code/link/text; `isOTP` one-time-code detection with a 3-minute `otpMinutes` expiry), thumbnails, pin/delete/clearUnpinned, `copy` (re-write + own-write marker), `paste` (writes then collapses the notch via `NotchShim`). Respects `clipboardExclude` (password-manager bundle ids) and `clipboardLimit` (300).
- **`TrayPort_Config.swift`** — `AppConfig`/`ProjectConfig`/`WatchPort` Codable structs + `Config` singleton over `~/Library/Application Support/NotchBox/config.json` (merged over defaults, auto-created, hot-reload via mtime). Also `Shell` (run/AppleScript/inTerminal/openWith with quoting helpers). Defaults include 4 example projects (Meridian, Insta Bot, Jobs, Stream) with startup commands and watch ports, editor `com.microsoft.VSCode`, terminal `com.apple.Terminal`, `warnPercent 80`, `otpMinutes 3`, `clipboardLimit 300`.
- **`TrayPort_Support.swift`** — `JSON`/`Reply` typealiases, `Dictionary` accessors (`str/num/bool/strs`), `DropWebView` (drag-in with external-drag tracking, `beginFileDrag` drag-out via `DragSource`), `QuickLook` (`QLPreviewPanel` data source), `Thumbs` (QuickLookThumbnailing), `Projects.allocated` (folder sizing on APFS).
- **`TrayConvert.swift`** — `DocConvert` (NSAttributedString→PDF via CoreGraphics text, →docx via WordML zip, →TIFF) and the `convertMore` route extension.

---

## 6. The Home Page (Bento) — `HomeHTML.swift`

Canvas 800×343, `.hm.d1` bento grid, both themes via CSS variables. Cards (left column is music):

1. **Music card (`#musc`)** — two interchangeable designs controlled by pref `spotifyOld`:
   - **"Current"** (default): 172×172 album cover (real Spotify artwork URL, fallback `brothers-in-arms.png`), title/artist, seek bar (click-to-seek), elapsed/duration, transport (♥ like, prev, play/pause, next), Spotify glyph.
   - **"iPod"**: an iframe embedding the generated `nano-card.html` (iPod nano 5G design from `Design/Music/music-lab-5.html`) with live hooks (`window.LIVE`, `window.live.cmd/seek/liveLyr`), 10 body colours (green, blue, pink, black, purple, red, silver, yellow, orange) + `auto` (matches the song via the cover palette).
   - A **page-side music clock** (`MC`) interpolates position between 1 s Spotify reads so the bar glides and taps answer instantly; updates arriving within 900 ms of a click (or jitter < 0.6 s) are ignored.
2. **Claude card** — two rings-with-ticks: **5-hour** and **Weekly** window utilisation (percent, filled bar, a `b` tick marking elapsed-since-reset, "Resets 3:40 pm" text). Errors render as quiet status text ("Open Claude Code to refresh").
3. **Telemetry card (`#telc`)** — two designs, pref `telNew`: **Current** = three labelled bars (CPU, Memory "9.8 of 16 GB", Battery with ⚡ and <20% amber); **New compact** ("Activity Monitor 6 · Compact" port) = icon rows with sparkline/detailed charts (`telChart` a/b/c), chart scale (`telScale` auto/0-100%), storage detail (`telDetail` inline / full box / **expandable tree** fed by `window.tbTree`).
4. **Network card** — Wi-Fi SSID (needs Location), live download/upload Mb/s (interface byte counters), a **Test** button (`networkQuality -c -M 12`), and **NordVPN**: country + city, secured dot, Connect/Disconnect button, and a **country picker popover** (flags via regional-indicator codepoints, 8 favourite shortcuts, live list from `api.nordvpn.com/v1/servers/countries`, 4 persisted recents). Connect uses `nordvpn://connect?country=xx`; Disconnect presses the NordVPN Dock-menu item via **Accessibility** (`AXUIElement`, requires Accessibility trust — surfaced in-card as "Allow Accessibility").
5. **Storage card** — free GB, segmented used/total bar, "288 of 500 GB used".
6. **Devices card (`.devc`)** — the signature widget: product renders inside single round-capped rings with thin data rings. Slots: Mac battery, iPhone, AirPods case, AirPods buds, optional fifth ring when an AirPods Max is connected (`five` class). Rings animate with real spring easing (`CSS linear()` underdamped-spring sampling, `subtle`/`bouncy`/`none` per pref `devFeel`, duration `devSpeed` s, optional charging bolt `devCharging`). Red <20%, amber LPM (`#ffcc00`), green otherwise.
7. **Dev servers card** — up to 3 listening dev ports as dot + `:port` + runtime name ("None running" otherwise).
8. **Settings page (`#stg`)** (gear tab — replaces the home content via `window.page('Settings')`): all prefs above + Spotify account connect/disconnect + Spotify box design + iPod colour swatch row + Telemetry box design group.

**Home JS ↔ Swift:** `post(cmd)` → `Bridge`; `window.up(d)` merges the state; `window.upx(x)` forwards Spotify extras to the nano iframe; `window.tbFeed`/`window.tbTree` feed the telemetry engine; `window.cpClose()` closes the popover on tab switch.

---

## 7. Sensors (`Sensors.swift`) — How Each Number Is Made

- **CPU:** `host_processor_info` per-core tick deltas between calls (user+nice/system/idle), returning total % and the user/system split (`cpuSplit`) — the first call returns nil (no baseline).
- **Memory:** `host_statistics64` — "Memory Used" = internal−purgeable + wired + compressed (matches Activity Monitor); `memoryParts()` splits app/wired/compressed in GB.
- **Battery:** IOKit power sources. "Charging" = AC attached **or** `kIOPSIsChargingKey` (the key lags 4–6 s after plugging in; the power-source state flips at once).
- **Disk:** boot volume total + `volumeAvailableCapacityForImportantUsage`.
- **Network:** `getifaddrs` `if_data` byte counters for `en*` interfaces, wrap-safe 32-bit deltas → Mb/s.
- **VPN:** tunnel = primary interface starts with `utun` **and** the NordVPN app is running. Location = NordVPN's public insights endpoint (fresh ephemeral `URLSession` every call, `reloadIgnoringLocalAndRemoteCacheData`, `Connection: close` — a cached answer would show the previous location). Connect = `nordvpn://` URL scheme (optional country); Disconnect = Accessibility press of the Dock menu (returns "Allow Accessibility" / "Couldn't disconnect" strings for the card).
- **Claude usage:** reads the Claude Code keychain item (`Claude Code-credentials`), takes the OAuth access token **for this one request only** (never stored, logged or refreshed here; expired → "Open Claude Code to refresh"), calls `api.anthropic.com/api/oauth/usage` with `anthropic-beta: oauth-2025-04-20`, returns `{five:{pct,reset,len}, week:{…}}`.
- **Speed test:** `/usr/bin/networkQuality -c -M 12` (down+up, ~12 s), deep-searches `dl_throughput`/`ul_throughput` in the JSON, returns Mb/s.
- **Wi-Fi:** `CoreWLAN` SSID (nil without Location permission; "Wi-Fi off" when powered down).
- **Spotify:** only if already running (never launches it). AppleScript read: name, artist, position, duration, state, artwork URL, track URI, album. Commands: `playpause/prev/next/seek:<frac>/shuffle:<0|1>/skip:<n≤12>/openspotify`.
- **iPhone:** `ideviceinfo` (`/opt/homebrew` then `/usr/local`), `com.apple.mobile.battery`, USB first then `-n` (network); 6 s kill-switch for sleeping phones; "Charging" = `BatteryIsCharging || ExternalConnected`.
- **Bluetooth devices:** `system_profiler SPBluetoothDataType -json`, connected first then "not connected" (macOS keeps last-known AirPods levels — those are shown; other stale devices are skipped). Emits up to 4 devices: `{name (possessive prefix trimmed), type pods|keys|mouse, pct=min(level(s)), case?, buds?, connected}`.
- **Dev servers:** `lsof -iTCP -sTCP:LISTEN -nP -Fcn` parsed as `c`/`n` records, ports ≥1024 filtered to a dev-runtime allowlist, top 3 by port.

---

## 8. Tabs That Are Not Home

- **Tray** (`tray-page.html` + `TrayHost`) — a full file-shelf UI (the ported "original" app, §12). Files dropped anywhere on the panel land here (DropShield→DropWebView→`tray.add(from: pb)`). Item actions: QuickLook, open, reveal, copy path, **Share/AirDrop** (anchored to the button), convert, make PDF, zip, remove/clear. Drag-out re-drags the file to other apps (`beginFileDrag`).
- **Folder** (`folder-page.html` + `FolderHost`) — projects from `config.json` as colour-coded cards with **"needs attention" = uncommitted git changes**, per-project storage, a searchable file tree (git badges M/A/D/U/C, changed-descendant counts on folders), file previews (text head / image-PDF thumb / folder first-items), and **Claude sessions** (from `~/.claude/projects`) with actions: open in editor/terminal/Finder, run startup command, new Claude session, `claude --resume <id>`. `config.open` opens `config.json` in TextEdit. The page can switch the notch tab (`ui.tab` → `selectTab`).
- **Sessions** (tab) — currently a **stub**: it shows the Home web view and `window.page('Sessions')` is not handled in the Home JS (only Settings is). The real sessions UI lives inside the Folder page (`sessions.list` route + "Claude sessions" button). Expect this tab to be wired up or removed.
- **Design** (`design-page.html` + `DesignHost`) — the design-library browser (§14).
- **Settings** (gear) — the Home web view's `#stg` page.

---

## 9. The Tray Subsystem (`tray-port/`) — Provenance and Pipelines

NotchBox's Tray/Clipboard/Config layer is a **port of another app** ("the original"), preserved in `tray-port/`:

- `original-index3.html` (234 KB) — the original app: a single-file HTML/JS product (tray, clipboard, drawer, review/stage chrome) with embedded Swift sources.
- `orig-swift/` — that app's Swift extracted verbatim: `App.swift`, `Bridge.swift`, `Clipboard.swift`, `Config.swift`, `Home.swift`, `Package.swift`, `Projects.swift`, `Tray.swift`.
- `mk_swift.py` — copies **verbatim slices** of `orig-swift/` into `Sources/TrayPort_{Support,Config,Tray,Clipboard,Host}.swift` (two deliberate edits only: `final class DropWebView` → `class DropWebView`, and a hand-written host wrapper). Banner in generated files: *"Do not edit here; edit the source and regenerate."*
- `mk_tray_page.py` — generates `tray-page.html` from `original-index3.html`: strips the prototype-only trailing blocks (embedded Swift, README, zip tool), inserts one clearly-marked `EMBED` CSS block active only under `html.tray-embed` (hides the original's own notch strip since NotchBox draws it natively and shifts the panel up 33px), and applies three small PATCHes (click-again-to-deselect, AirDrop anchoring for the button rect, Convert offered for documents). Everything else is byte-for-byte the original.
- `mk_swift.pre-dbg.py` — an earlier (pre-debug) variant of the generator.
- `harness.py` + `diff`/`diff.swift` — a pixel-diff harness: render `original-index3.html` vs the embedded `tray-page.html` headlessly to `h_orig.html`/`h_mine.html`, screenshot both, and Swift-compare the pixels (writes `diff.png`).

**⚠ Regeneration warning (verified):** running `mk_swift.py` today reproduces `TrayPort_{Support,Config,Tray,Clipboard}.swift` **byte-identically**, but `TrayPort_Host.swift` has been **hand-evolved past both generators**: the checked-in file adds `DropRoot` (target-forwarding) and `DropShield`, which `main.swift` depends on, and removes the generators' `NBDBG` debug logging. `mk_swift.pre-dbg.py` is missing DropRoot/DropShield too. **The checked-in `Sources/TrayPort_Host.swift` is the source of truth — do not regenerate it blindly; if you run `mk_swift.py`, restore Host from git.** (This is exactly how this sandbox verified it: a regeneration test left `TrayPort_Host.swift` modified and it was restored from git.)

---

## 10. Design System (`design-assets/`, `Design/`, Design tab)

### 10.1 Design-lab-first workflow

Every UI goes through this loop:

1. **Lab** — build/extend a single-file HTML mock in `Design/<Area>/…` (800×343 for notch surfaces; 630×300 for tiles; standalone pages elsewhere). Labs are self-contained (inlined CSS/JS/images), sometimes generated from other labs (`gen-nano-card.py`), often combined with `scripts/combine_html.py` into tabbed review files ("Combined-3.html" etc.).
2. **Choose** — designs are compared side by side; `.impeccable/surfaces/*.md` records each lab's design contract (thesis, story, first viewport, form, finish). `Design/ground-truth-components.md` inventories the big Claude-usage lab files (162+ boxes, named designs like Pendant, Runway, Orbit, Twin Rings…).
3. **Port** — the winning design is ported into Swift/HTML in `Sources/` (e.g. the Telemetry "Activity Monitor 6 · Compact" port lives in `HomeHTML.swift`'s JS; the iPod nano lives in `nano-card.html` via `gen-nano-card.py`; the Tray is ported via `tray-port/`).
4. **Wire live data** — demo data in the lab is replaced by real data hooks (`window.up`, `window.LIVE`, …). Demo values must remain labelled until then.

### 10.2 The Design tab (`design-page.html` + `DesignHost`)

An in-notch design-library browser over the real folders (`~/NotchBox`, `Design/`…): a card index with **cached JPEG snapshots** (rendered one-file-at-a-time by `SnapshotQueue` in a hidden WKWebView, keyed by path+mtime hash, with stuck-file tracking — two timed-out loads quarantine a file until it changes), folder watching (a scan at launch + dirty-root rescans on change), search over designs and files, pin/unpin, create (`create` writes beside the source so relative assets keep working; never overwrites), **HTML Lab** creation (`lab` op shells to `~/HTML Lab/claude_bridge.py`), **combine** (runs bundled `combine_html.py`), **unwrap** (runs bundled `unwrap_html.py` with a backup copy in case it must be undone; may download the design from its `*.arena.site` wrapper host — that network fetch is the script's own logic), section thumbnails (`snapSections`), and an `innerPage` fetcher that requests wrapper pages the way an iframe would (with `Sec-Fetch-*` headers). `designWeb` gets `allowFileAccessFromFileURLs` so `file://` frames can read each other.

### 10.3 `design-assets/manifest.json`

Eleven real files (screenshots, a PDF paper, an XLSX, an insurance PDF) with name/size/kind/dims/thumb/src, plus the thumbnails `t1.jpg`–`t11.jpg`. This is sample content for file-preview surfaces, not artwork.

---

## 11. `SpotifyLive.swift` — the iPod's Backend

Beyond AppleScript (position/state/cover), the iPod design needs Web API data. `SpotifyLive` runs on its own serial queue and publishes a `spx` dict through `onChange` → `pushSpx` → `window.upx` → the nano iframe.

- **Auth:** OAuth **PKCE with loopback redirect** (`http://127.0.0.1:43821/callback`, `NWListener` serves the exchange). Scopes: read playback/currently-playing/library + modify playback + library modify. Client id `330ff45e…` is public (PKCE, no secret). Tokens stored in the **Keychain** via `security` (`kcStore/kcGet/kcSet`; service `local.notchbox.spotify.cli`, legacy `local.notchbox.spotify`). Commands: `spconnect`, `spdisconnect`.
- **State polled (6 s while playing):** liked (`/me/library/contains`), shuffle/repeat (`/me/player`), queue (`/me/player/queue`, 8 items with tiny art). Commands `like/unlike`, `repeat:off|context|track` optimistically update and snap back if Spotify refuses. `shuffle:` falls through to AppleScript (the real switch).
- **Lyrics:** **LRCLIB** (`fetchLyrics` → `parseLRC`) — synced lines cached on disk; state `loading|ok|none`. This is the one legitimate lyrics source; it is not Spotify data.
- **Cover colour:** downloads the artwork, `pickTint` derives plate/accent colours and an iPod body tint (`{key: silver|black}` or custom `{b1,b2,b3}`); the nano card repaints (`setNanoColour`).

---

## 12. Persistence and Files on Disk

| Where | What |
|---|---|
| `UserDefaults` | `devFeel`, `devSpeed`, `devCharging`, `spotifyOld`, `nanoColour`, `telNew`, `telChart`, `telScale`, `telDetail`, `nordRecents` (4 codes), `phoneLowPower`, `phoneToken` |
| `~/Library/Application Support/NotchBox/config.json` | `AppConfig`: projects, watch ports, editor/terminal bundle ids, clipboard exclusions/OTP minutes/limit, warnPercent, vpn settings, statusLineFile, … (auto-created with defaults, hot-reloaded on mtime change) |
| Tray store (App Support slot dir) | Copied tray items + `index` JSON |
| Clipboard store | Clip JSON + thumbnail files |
| `~/Library/Caches/NotchBox/` | Design snapshot JPEGs (`SnapshotQueue`), `dev/` IPC for `scripts/dev` |
| Keychain | Spotify tokens (`local.notchbox.spotify.cli`), Claude token is **read-only** (belongs to Claude Code), "NotchBox Dev" signing cert |

---

## 13. Security and Privacy Notes

- The app is deliberately permission-light but does read: Wi-Fi SSID (Location — the Info.plist string states location is never used or stored), Bluetooth battery levels, Spotify via AppleEvents, Claude OAuth usage (token touches only the one request), clipboard content (excluding configured password managers; OTP codes expire in 3 minutes), file contents for previews, git status, `~/.claude/projects` session logs.
- `PhoneLink` is LAN-exposed on :47865 — protected by the random `phoneToken`; without it, 403. The `/fake/max/*` endpoints are **test hooks** — remove before any wider use.
- The `.gitignore` explicitly protects two lab files that "hold a private key and must stay on this Mac" — treat any key/token found in labs as secret; never commit them.
- `unwrap_html.py` can fetch remote wrapper pages (`*.arena.site`) when unwrapping — its network access is by design for that script only.

---

## 14. Scripts Reference

| Script | Purpose |
|---|---|
| `build.sh` | Full app build (§3) |
| `scripts/dev` | Drive `--design-window` headlessly (`start/js/shot/reload/quit`) |
| `scripts/make-signing-cert`, `scripts/trust-signing-cert` | Stable "NotchBox Dev" code-signing identity (§3) |
| `scripts/combine_html.py` | N design files → one tabbed review file (each in a srcdoc iframe so styles can't clash; later edits don't propagate). Used standalone and by the Design tab (`combine` op) and shipped in the bundle. |
| `scripts/unwrap_html.py` | Remove "Built with Arena" wrappers, keeping the design's own code (from a saved `*_files` folder or its web address); keeps the old copy for undo. Shipped in the bundle. |
| `scripts/label_design.py` | Extract the text of a lab (panel-grouped, controls vs text) and optionally have a model label it |
| `scripts/render_text.py` | Render a lab in headless Chrome, click through its tabs/sub-tabs, extract the text of every state (macOS Chrome path; `render_text_harness.html` is the probe page) |
| `scripts/label_pages.py` | Anonymous-page labelling with a model (gemini-3.5-flash-lite via `opencode`) |
| `gen-nano-card.py` | Build `nano-card.html` from `Design/Music/music-lab-5.html` (§15) |
| `tray-port/mk_swift.py` / `mk_swift.pre-dbg.py` / `mk_tray_page.py` | Tray generators (§9) |
| `tray-port/harness.py` + `diff`/`diff.swift` | Pixel-diff the ported tray page against the original |

---

## 15. Generated Artifacts — Regeneration Matrix (verified in this sandbox)

| Artifact | Generator | Status |
|---|---|---|
| `nano-card.html` | `python3 gen-nano-card.py` (input: `Design/Music/music-lab-5.html`) | ✅ Regenerates **byte-identical**. Contains many exact-match `rep()` patches (live hooks: `window.LIVE`, `window.live.cmd/seek/liveLyr`) — **edit the lab, not the output**. |
| `tray-port/tray-page.html` | `python3 tray-port/mk_tray_page.py` (input: `original-index3.html`) | ✅ Regenerates **byte-identical** (233,555 → 127,681 bytes). |
| `Sources/TrayPort_{Support,Config,Tray,Clipboard}.swift` | `python3 tray-port/mk_swift.py` | ✅ Byte-identical to checked-in. |
| `Sources/TrayPort_Host.swift` | `mk_swift.py` / `mk_swift.pre-dbg.py` | ⚠ **Drifted — checked-in file is hand-evolved (DropRoot/DropShield) and newer than both generators.** Restore from git if you regenerate. |

`build.sh` reruns `gen-nano-card.py` automatically on every build.

---

## 16. Design Language and Coding Conventions

- **Apple grammar, product-render-first.** The object (device, cover, render) is the interface; numbers are a thin line around it. One idea per surface. Balance over quantity.
- **Colour = meaning only:** system green (`--ok`), amber (`--wn`), red (`--bad`), plus functional tints (`--sb` system blue bars, `--cl` Claude orange, `--nord` blue, `--fill` Spotify green in v6).
- **Typography:** `-apple-system` / SF Pro; numbers `font-variant-numeric: tabular-nums`; ≥11px everywhere (10.5px only for micro-labels already in the design); letter-spacing tuned per size.
- **Both themes always.** Every new surface ships `body.v5` and `body.v6` variable sets (see the `body.v5`/`body.v6` blocks in `HomeHTML.swift` for the canonical palette).
- **Motion:** 0.18–0.28 s, custom cubic-beziers or the sampled-spring `linear()` easing; `prefers-reduced-motion` and the `none` feel switch must silence animation.
- **Data honesty:** demo data stays labelled; no invented metrics (PRODUCT.md constraint). If a value can't be sourced truthfully, don't draw it.
- **Swift style:** plain `final class`es, closures for callbacks, `DispatchQueue`s named `notchbox.*` per subsystem, `NSLog` for debugging, JSON as `[String: Any]` with the `TrayHost.clean()` sanitizer before crossing to JS. No third-party dependencies anywhere.
- **HTML style:** single-file labs; production pages are self-contained files loaded from the bundle; class names short (`.hm`, `.lb`, `.tr`, `.devc`); CSS custom properties for theming; inline SVG icons at 24×24 viewBox.

---

## 17. Known State / Work-in-Progress (as of this analysis)

- **DEBUG/TEMP markers in `main.swift`:** red live-width measurement lines + dashed edge markers on tab buttons; temporary white guide line under the notch and white edge marks at the notch's left/right; `TabButton`'s "extra box" comment is stale (it is now the labelled, clickable **Design** tab).
- **TEMP test hooks:** `PhoneLink` `/fake/max/on|off` + `Overlay.fakeMax` (fake AirPods Max).
- **`TrayPort_Host.swift`** contains `NBDBG` NSLog drag logging and has drifted from `mk_swift.py` (§9/§15).
- **Sessions tab is a stub** (§8) — the functionality exists in the Folder page instead.
- **`PRODUCT.md` says the panel is 800×343** — precise numbers: panel 800×376, glass box 800×344, web content 800×343 (the HTML canvas).
- All Python tooling compiles (`py_compile` clean) and the pipelines above were executed successfully in a Linux sandbox; **the Swift app itself cannot be compiled outside macOS** (no `swiftc`), so Mac-side builds (`./build.sh`) are the only way to run the real app.

---

## 18. Session Playbook (for AI agents)

**Do first:** read `PRODUCT.md`, this file, `git log --oneline -10`, and skim `Sources/main.swift` before touching UI. Check `git status` — the tree should be clean except intentional work.

**Change recipes:**
- *Home card / telemetry / settings UI:* edit the HTML/JS inside `Sources/HomeHTML.swift` (raw string — keep `"""#` quoting intact). Both themes. ≥11px. Then mentally run the state keys against `window.up`.
- *New live data:* add a `Sensors` reader + a cadence in `refreshData()` + a `state["key"]` + handling in `window.up`. Never block the main thread; use `bg` or a dedicated queue.
- *Music card / iPod:* lab is `Design/Music/music-lab-5.html`; regenerate with `python3 gen-nano-card.py` (asserts fail loudly if the lab drifts from the expected anchors).
- *Tray behaviour:* edit `tray-port/orig-swift/*` or `original-index3.html`, regenerate with `mk_swift.py`/`mk_tray_page.py`, **then re-apply the Host-file situation (§15)** — or edit `Sources/TrayPort_Host.swift` directly for host-only concerns (drag/sharing/shim).
- *Design page:* `design-page.html` (page) + `DesignHost.swift` (ops). Keep `isDesign()`/`skipped()` rules in sync with what should be indexed.
- *Folder/Sessions:* `folder-page.html` + `FolderHost.swift` routes. Config-driven lists live in `TrayPort_Config.swift` defaults.

**Testing:** `./build.sh` must stay green on a Mac. For labs, serve the repo (`python3 -m http.server`) and open the lab; `scripts/dev` drives the design window; `tray-port/harness.py` pixel-diffs the tray page. Use `scripts/render_text.py` (Mac Chrome) to machine-read what a lab actually shows.

**Do-nots:** don't commit secrets or the two gitignored lab files; don't invent metrics; don't ship a single-theme surface; don't put slow work on the main thread; don't `orderOut` the panel; don't regenerate `TrayPort_Host.swift`; don't rename `Sources/` files (the build globs them); don't add dependencies.

---

## 19. Glossary

- **Notch strip** — the 32pt-tall area at the top of the panel, level with the hardware notch, holding the tab buttons either side of it.
- **The box** — the frosted glass panel below the notch (800×344) that animates between closed (notch-sized) and open (full).
- **Bento** — the Home page's card grid layout ("Home - B3 · 1 - Bento, music column" design lab).
- **nano card** — the iPod-nano-style music card (`nano-card.html`), embedded in the Home music card as an iframe.
- **Original** — the pre-port HTML app in `tray-port/original-index3.html` that the Tray subsystem came from.
- **Lab** — a single-file HTML design mock in `Design/` (or the root), used to choose designs before they're built.
- **Snapshot** — the cached JPEG thumbnail the Design tab renders for each lab.
- **Needs attention** — Folder project badge = uncommitted git changes in that project.
- **v5 / v6** — the light-frosted and dark-glass Home themes (`body.v5`, `body.v6`).

---

*Document generated 2026-12-16 from a full read-through, regeneration tests and code analysis of commit `32463fbb`. Update it whenever architecture, prefs, cadences or the WIP list change.*
