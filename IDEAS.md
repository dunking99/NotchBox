# NotchBox — Ten Massive Additions

> Ten new, large, creative modules planned for NotchBox. **None of these are implemented** — this is a design-and-engineering plan document. Each plan states the concept, why it belongs in NotchBox (against the brand commitments in `PRODUCT.md`), the surface and layout, the architecture (Swift + HTML + bridge routes + real data sources), interaction and motion, settings, edge cases and privacy, a phased rollout, and success criteria. Plans assume the existing shell (tab strip, `Overlay`, `window.up` state pump, both themes `body.v5`/`body.v6`, ≥11px type, AA contrast, one idea per surface). New tabs join the existing strip (Home · Folder — [notch] — Tray · Sessions · Design); new cards join the Home bento.

---

## 1. Dayline — Calendar, Weather and Time as One Glance

**Concept.** Dayline answers the three questions the notch still can't: *What's next? What's the weather where I'll be? What time is it elsewhere?* A new "Dayline" surface (Home card + expandable full page) merges the next calendar event with a meeting countdown ring, a weather glyph and condition line matched to the event's location and time-of-day, and two world clocks. The single most important element is a **1px hairline running across the top of the open box** — the "dayline" — with a small dot for now and ticks for each remaining event, so the shape of the rest of the day is readable pre-attentively, exactly like the battery ring makes charge readable without numbers.

**Why it fits.** "Any state understood in about a second" naturally includes *your day's state*. Dayline obeys the product grammar: the object (the timeline) is the interface, data is a thin line around it, colour is meaning-only (system blue for events, amber for "starting soon", green for free time), and the design can be labbed at 800×343 in the usual `Design/` workflow before touching Swift.

**Surface and layout.** Home: a tall left-column card (replacing nothing — the bento grows a third column only if the lab proves it; otherwise Dayline lives where the "Dev servers" card is and dev servers move to the Tray strip). Card contents: hairline dayline across the top with now-dot and event ticks; below it, two rows — (a) next event: start time, title, location or video link, and a countdown ring showing fraction-of-hour-until (green >30 min, amber <10 min, red <2 min); (b) weather: condition glyph (SF Symbols mirrored as inline SVG), "12° · Rain from 4", and a tiny 6-hour temperature strip. The full "Dayline" page (opened by clicking the card, or a new tab) adds the week strip: seven day-columns with event blocks, all-day chips, free/busy density, and the two world clocks as small rings (city, time, day-night arc).

**Architecture.**
- *Calendar:* `EventKit` (`EKEventStore`), `requestFullAccessToEvents` (macOS 14+) with the Info.plist string "NotchBox shows your next events in the notch. Events never leave your Mac." A new `CalendarFeed.swift`: fetches today's events + next 7 days on a background queue; listens for `EKEventStoreChanged` to push instantly (like the IOPS battery source).
- *Weather:* WeatherKit is the honest Apple-grammar source but needs a paid developer account; the fallback plan is AppleScript to the built-in Weather app's data or the National Weather/Meteo-consumer APIs — decide in Phase 0 and keep the provider behind a `WeatherFeed` protocol so the card never shows unlabelled demo data (PRODUCT.md rule). Cache 15 min; refresh when the event's city differs from home.
- *World clocks:* `TimeZone` + `Calendar` — pure Foundation, no permissions.
- *Bridge:* extend `state` with `"day": {next:{title,start,loc,video,min}, ticks:[…], weather:{…}, clocks:[…], dayPct}` on the existing `push()`; commands `day:open` (open Event), `day:join` (open the video URL), `day:page`.
- *Hairline dayline:* pure CSS/SVG driven by `ticks` — no canvas.

**Interaction and motion.** The now-dot glides along the hairline with the page-side interpolation trick from the music clock (the page keeps time between 1 s pushes). When an event starts within 2 minutes, the countdown ring breathes once (respecting `prefers-reduced-motion` — static amber instead). Clicking the event row opens it in Calendar; clicking the video pill joins the meeting (Zoom/Meet/Teams URL patterns). The full page's week strip is keyboard-navigable (arrows between events).

**Settings (Dayline group).** Calendars to include (multi-select), "work hours" for the free/busy density, home city for weather, two extra clock cities, show/hide weather, countdown-ring behaviour, hairline on/off. Persisted like every other pref via `pref:day:*` commands into `UserDefaults`.

**Edge cases and privacy.** All-day events show as chips, not ticks. "Busy/No details" calendar permissions degrade gracefully (times only). A meeting starting *now* outranks the next-event slot (label "Now"). Location permission is already requested for Wi-Fi; weather-by-event-city never needs CoreLocation. Nothing about the calendar ever leaves the machine unless the user opens an event link.

**Data shapes and key routes.** `state["day"]` is one compact dict pushed on the 1 s pump while open: `{now: epoch, pct: 0.62, next:{id,title,start,end,loc,video,min}, ticks:[{t,kind:"event"|"allday"|"now"}], weather:{glyph,temp,hi,lo,city,until}, clocks:[{city,offset,dst}]}`. The hairline renders from `ticks` alone (12 lines of SVG). Commands: `day:open:<event-id>` (AppleScript `tell app "Calendar" to open`), `day:join:<event-id>` (extracts the first URL matching known meeting-host patterns), `day:page`, `day:refresh`. The EKEventStore change notification re-pushes within 1 s of any edit. Week-strip blocks are positioned purely by `start/end` percentages of the working window — no layout engine needed. Weather glyph strings are SF Symbol names mirrored as the same inline-SVG vocabulary the rest of Home uses (`.hi` 24×24 stroke icons).

**Rollout.** Phase 0: design lab (`Design/Dayline/dayline-lab.html`) with demo data labelled; Phase 1: `CalendarFeed` + card in both themes; Phase 2: hairline + countdown; Phase 3: weather provider + week page; Phase 4: join-links and `day:join` actions.

**Success criteria.** The author can answer "what's next and when do I have to move" in under a second without clicking; the hairline reads like the battery ring does; zero network traffic except the (optional) weather lookup.

---

## 2. Cabin — The Deep-Work Cockpit

**Concept.** Cabin turns the notch into a focus instrument. You start a **focus block** (pomodoro-style, or "until this task is done"), and the notch becomes a quiet companion: the closed notch itself glows faintly (a 2px ambient gradient under the notch strip, like the charging indicator on AirPods), the open box shows one ring — time-remaining as a slow breath — plus three guard rails: (1) Do Not Disturb is enabled (via Shortcuts/`shortcuts run`), (2) Slack-style interruptions are counted but deferred to the break, and (3) a **Claude burn guard**: if you're in a coding focus block and your Claude 5-hour window is draining faster than the block needs, Cabin warns *before* the window empties. Breaks open a tiny "breather" card (eye-rest timer, stand-up nudge, water). After the day, Cabin keeps a quiet streak: focus minutes, blocks completed, longest flow.

**Why it fits.** The notch is the only surface that can hold you accountable without being an app you can doomscroll. Cabin is "one idea per surface" taken literally: while focused, the notch *is* the timer, and everything else dims. It reuses existing assets: the ring language (device rings), the Claude window data (already in `claudeUsage()`), and the prefs/animation system.

**Surface and layout.** Two states. *Idle:* the Home card is a thin "Cabin" strip with the day's focus minutes and a **Start** pill (presets: 25/50/90 min, or "Deep" — open-ended with a soft 2 h cap). *Running:* the Home bento fades to a single centred ring card (time left, block name, guard-rail status dots: DND on, interruptions 3, Claude runway 62%) and the closed notch strip shows a hairline ambient glow whose colour is phase-coded (green flow, amber <10 min, grey break). The ring is the same SVG ring grammar as `.devc` — one round-capped stroke, product-render-free (time is the object).

**Architecture.**
- *Timer core:* `FocusEngine.swift` — a monotonic `DispatchSourceTimer`, persisted block state (survives relaunch: start/end epoch in `UserDefaults`), phase machine (focus → break → idle).
- *DND:* shell out to `shortcuts run "Focus On"` / `"Focus Off"` (user creates two one-action Shortcuts) or `defaults write com.apple.ncprefs`-adjacent automation — Shortcuts is the sandbox-friendly route. Guard rail reports `ok|missing-shortcut`.
- *Interruption counting:* the existing mouse/keyboard idle tracking (a `CGEventSource` idle-seconds read) distinguishes "left the Mac" from "kept typing" and counts *app switches* via `NSWorkspace.didActivateApplicationNotification` (defer-mode: count only).
- *Claude guard:* reuse `sensors.claudeUsage()`; predict window-exhaustion = remaining% × window length ÷ recent burn-rate (a small EWMA updated every 60 s Claude poll). Warn at <20 min runway.
- *Bridge:* `state["cabin"]`, commands `cabin:start:<preset>`, `cabin:stop`, `cabin:break`, `cabin:name:<text>`. Sound: none by default; optional a single `NSSound` "Tink" at phase changes.
- *Stats:* one JSON file in App Support (`cabin-log.jsonl`) — start/end, phase, interruptions, Claude runway — feeding the streak card.

**Interaction and motion.** The breath animation is a 4 s sine on the ring stroke opacity (`prefers-reduced-motion` → static). Breaks show a 20-20-20 eye-rest hint. Running blocks are sticky: `holdOpen` is *not* used (the notch must stay glanceable, not grabby), but the leave-close timer extends to 1.5 s while Cabin runs so the ring doesn't flash away.

**Settings.** Presets, auto-DND on/off, Claude guard on/off + sensitivity, ambient glow colour (meaning-coded only — green/amber/grey), break length, "Deep" cap, stats visible on/off.

**Edge cases and privacy.** Locking the Mac pauses the breath but not the clock (a focus block is wall-clock). If the Shortcuts app is absent, DND rail shows "manual" and Cabin never blocks starting. All stats stay local; nothing about app usage is stored beyond counts.

**Data shapes and key routes.** `state["cabin"] = {phase:"idle|focus|break", preset, end, name, left, dnd:"ok|manual|missing", interrupts, runway:{min,rate}}`. The ambient glow is one CSS class on the panel root (`.cabin-glow`) toggled from Swift via the existing style layer — no new windows. Focus-block transitions fire `GlanceRecorder` lane events (§9 interop). Block history JSONL records `{t0,t1,name,preset,interrupts,claudeAtStart,claudeAtEnd}` — enough for the streak card and the weekly retro later, small enough to ignore today.

**Rollout.** Phase 1: lab (`Design/Cabin/`) with the ring + breath; Phase 2: `FocusEngine` + card + prefs; Phase 3: DND bridge + interruption counter; Phase 4: Claude burn guard; Phase 5: streak/stats.

**Success criteria.** Starting a block is one click; while focused the notch feels like it's *holding space* (author's words for the vibe); the Claude guard fires before a real burnout at least once in testing.

---

## 3. Claude Ops Center — From Usage Ring to Mission Control

**Concept.** The Claude card shows two percentages. Claude Ops turns that into a full "where is my Claude going" cockpit: live session monitor (what Claude Code is doing *right now* per project), token economics (what the window costs, burn rate, predicted reset), budget guardrails (warn at configurable %, "quiet hours" where you cap spending), and a per-project breakdown (which repo eats the window). It is the Sessions tab's destiny: the existing Sessions stub becomes **Claude Ops**.

**Why it fits.** Claude usage is already the second card on Home — the author checks it constantly. The data already exists (`claudeUsage()` + the `~/.claude/projects` reader in `FolderData.sessions`). PRODUCT.md's brand rule — the object is the interface — maps beautifully: the "object" is the *window* itself, drawn as a physical vessel (the "Context tank" and "Runway" designs already explored in `Design/Claude/` labs — 162 named boxes of prior art to mine: Pendant, Runway, Orbit, Token anatomy, Week budget, Burn-down…).

**Surface and layout.** Home card stays as-is (one-second glance) but gains a tiny third line: "Runway 2h 40m · Burn 1.4×/h". The full **Claude Ops** page (Sessions tab): left = the vessel visualisation — a 5-hour window drawn as a capsule draining in real time with a runway forecast band (median of your last 7 same-hour burn rates), a reset countdown, and the weekly window as a second, shallower vessel; right = live sessions list (project colour dots from `config.json`, title from `ai-title`, message counts, "active now" pulse if mtime < 5 min), click to resume (`claude --resume` via `Shell.inTerminal`, existing action); bottom = a 7-day burn strip (one bar per day, tokens normalised) and model-mix donut if the JSONL logs record model names.

**Architecture.**
- *Data:* `ClaudeOpsFeed.swift` merges (a) `sensors.claudeUsage()` (60 s poll, already live), (b) a new token-cost reader: walk `~/.claude/projects/**/*.jsonl` tails like `sessionInfo` does, sum `usage.input_tokens/output_tokens` per record (cheap: tail-only, cached by mtime), (c) `sessions.list` route logic promoted from `FolderHost` into a shared reader both pages call.
- *Persistence:* `claude-ops-history.jsonl` (per-poll snapshots: pct, tokens, active sessions) for the 7-day strip; capped/rotated.
- *Bridge:* new `claude:*` routes on the Home bridge (`claude:resume:<id>`, `claude:open`) and topics on the Folder/Future Sessions host (`NB.push('sessions', …)`). State keys: `state["claudeOps"] = {runway, burn, sessions, week, mix}` at a 5 s cadence while the page is open (only then — cost control).
- *Warnings:* at `warnPercent` (config already has `warnPercent: 80`) show amber in the Home card; at "empty before meeting" (Dayline integration, optional) show red.

**Interaction and motion.** The vessel drains smoothly (page-side interpolation like the music clock). Hovering the forecast band shows "typical for this hour". Clicking a session expands inline (no navigation — one surface). Keyboard: ↑↓ through sessions, ⏎ resume.

**Settings.** Warn %, runway model (median vs conservative p25), quiet hours (no warnings), show model-mix, history retention (days).

**Edge cases and privacy.** Multiple Claude Code versions writing different JSONL shapes → the reader already tolerates unknown records; add a shape version marker. If usage API fails, the vessel shows "last known" with a stale dot — never fake numbers. Token data never leaves the Mac.

**Data shapes and key routes.** `state["claudeOps"] = {five:{pct,reset,len,runwayMin,burn}, week:{…}, sessions:[{id,cwd,title,messages,mtime,active,projectColor}], today:{tokens,byProject:[…]}, mix:[{model,pct}]}`. History file lines: `{t, five, week, tokens, sessions}` every 5-minute sample while any Claude surface is open (max ~288 lines/day, rotated after 30 days). Routes: `claude:resume:<id>`, `claude:new:<project>`, `claude:open`, `claude:hist:<days>`. The vessel SVG is a fixed 630×300 viewBox (matching the chosen lab) so lab pixels port 1:1 into `HomeHTML.swift` — the same "port the lab" workflow that produced the current Telemetry card.

**Rollout.** Phase 1: mine `Design/Claude/` labs for the chosen vessel (lab contract first); Phase 2: token reader + history log; Phase 3: Sessions tab → Claude Ops page; Phase 4: forecast band + warnings; Phase 5: model mix + quiet hours.

**Success criteria.** The author can predict their window exhaustion within ~15 min accuracy and resume any live session in one click from the notch.

---

## 4. NetPilot — The Network Lab Behind the Wi-Fi Card

**Concept.** The network card shows speed and VPN status. NetPilot is the whole flight deck: a latency instrument (continuous ping/HTTPS probes to your key endpoints — work VPN gateway, home server, 1.1.1.1 — drawn as tiny ECG traces), a **VPN server explorer** with real per-country latency (ping the NordVPN server IPs from their public API before connecting), speed-test history (every test ever run, charted), DNS switcher (fast/safe/custom resolvers), and a live port board for the dev servers with health checks (HTTP probe per configured `WatchPort`, green/amber/red).

**Why it fits.** The Wi-Fi/VPN card is already one of the densest and most-used. The "object" grammar extends: latency is an ECG line, a route is a line map (`Design Inspiration` seeded wayfinding diagrams — the "Line map" world from the dashboard lab contract: "Mac → Wi-Fi → VPN → UK" as a transit route with porcelain station dots). Colour stays meaning-only: green route secured, amber degraded, red down.

**Surface and layout.** Home card gains a 1px ECG strip under the speed row (default probe: gateway + 1.1.1.1). The **NetPilot** page (a new tab, or the network card expanding in place — lab both): top = the route line (Mac → Wi-Fi AP name → VPN exit city → Internet) with per-hop status dots; middle = the latency instrument row (one ECG per probe, labels, current/median ms); left-bottom = VPN explorer (country list from `api.nordvpn.com/v1/servers/countries`, per-country median ping sampled on demand from `…/servers` `station` IPs, favourites row from `nordRecents`); right-bottom = speed history chart (log-scale y, tests as dots) + DNS row (current resolver, switch buttons writing `/etc/resolver` or `networksetup -setdnsservers` with sudo via an admin helper — Phase 3 only).

**Architecture.**
- *Probe engine:* `NetProbe.swift` — `NWConnection` UDP/ICMP is limited in sandbox; use **TCP connect-time to known ports** (443/80) + HTTPS HEAD timing via `URLSession` (works today, no entitlement), and `networkQuality`'s `ping` fields for the gateway. 5 s cadence, ring buffer of 180 samples per probe (the same `T.hist` pattern as CPU).
- *VPN explorer:* extend `Sensors.vpnCountries()` with `vpnServers(country:)` (public API), sample up to 8 servers' connect-times, pick the fastest; `connectCountry` already accepts ISO codes — add `connectServer(station)`.
- *Speed history:* `net-history.jsonl` appended by `runSpeedTest()` (which already has `dl/ul`); chart in the page.
- *Port board:* reuse `devServers()` + add an HTTP probe (`HEAD http://localhost:<port>` with 300 ms budget) per `WatchPort` from config.
- *Bridge:* `state["netpilot"] = {probes:[…hist], route:[…], ports:[…], dns:"…"}`, commands `net:probe:<host>`, `net:connect:<code|station>`, `net:dns:<name>`, `net:test`.

**Interaction and motion.** ECGs scroll right-to-left at 1 px/sample; the route line animates a travelling dot while secured (slow, 6 s loop; disabled under reduced motion). Country rows show live ping as they sample (progressive fill). Everything must stay readable at a glance — the page's first viewport is the route + ECGs only.

**Settings.** Probe list (add host:label), sample cadence (5/15/30 s), ECG window length, DNS resolvers list, port probes on/off, history retention.

**Edge cases and privacy.** Probes are ICMP-free (no root); document that numbers are TCP/HTTPS timings, not true ping (label them "connect ms" — honesty rule). VPN explorer sampling must respect rate limits (≤1 probe/s). DNS switching is the only privileged action: Phase 3 gates it behind a helper-tool decision; Phase 1–2 stay read-only. Probe targets are user-configured; nothing auto-exfiltrates.

**Data shapes and key routes.** `state["netpilot"] = {probes:[{host,label,now,med,hist:[180]}], route:[{hop,label,state,ms}], ports:[{port,name,http:"up|down|?",ms}], dns:"1.1.1.1", test:{dl,ul,when}}`. History lines in `net-history.jsonl`: `{t, dl, ul, note}` appended by `runSpeedTest()` (which already computes both numbers). Routes: `net:test`, `net:probe:add:<host>:<label>`, `net:connect:<code>`, `net:sample:<code>` (on-demand country latency), `net:dns:<name>` (Phase 3). The ECG is a single `<svg>` polyline whose points string is rewritten each sample — no canvas, AA-safe in both themes.

**Rollout.** Phase 1: lab (`Design/WiFi:VPN:Telemetry/netpilot-lab.html` — extend the existing wifi-vpn labs); Phase 2: probe engine + ECG card + speed history; Phase 3: VPN explorer; Phase 4: port board; Phase 5: DNS switcher.

**Success criteria.** "Is it my network or the server?" answerable in one glance; fastest-country connect beats manual NordVPN app use.

---

## 5. Mac Doctor — Battery Health, Thermals and a Storage Cleaner

**Concept.** Telemetry shows *now*; Mac Doctor shows *health over time and what to do about it*. Four instruments: (1) **Battery doctor** — cycle count, health %, temperature-ish (from `ioreg`), charging discipline (an 80% charge-limit schedule via `pmset` on supported Macs, plus "you've been at 100% for 3 h" nudges); (2) **Thermal watch** — `ProcessInfo.thermalState` + top-3 CPU offenders, so "why are the fans on" is one glance; (3) **Storage cleaner** — the existing `StorageScan` tree becomes actionable: safe-list deletions (Xcode DerivedData, `~/Library/Caches`, npm/yarn/pnpm caches, Docker dangling images, old iOS backups) with one-click clean + reclaimed bytes; (4) a weekly **health report** card ("Battery lost 2% capacity this quarter, 14 GB reclaimed, peak memory 92% on Tuesday").

**Why it fits.** The ring/meter grammar is already there (telemetry card, storage card). Mac Doctor obeys balance-over-quantity: each instrument is one idea, one card, colour = meaning (green healthy, amber attention, red act). The cleaner is the first *write* capability on the Home side — it must be scrupulously safe-listed (PRODUCT.md: "nothing that isn't useful" and never dangerous).

**Surface and layout.** Home gains a compact "Doctor" strip inside the Telemetry card's detail view (no new bento card — telemetry's expandable tree already has the room): health dot + cycle count + thermal state. The **Mac Doctor** page: four quadrant cards — Battery (ring: health %, arc: charge limit band 20–80, timeline of last 24 h charge), Thermals (state chip + offender list with live CPU%), Storage cleaner (the `du` tree with checkboxes and a "safe" shield icon on allowlisted paths, "Clean 12.4 GB" pill), Report (week deltas, mini charts). Everything readable in one viewport at 800×343.

**Architecture.**
- *Battery doctor:* `system_profiler SPPowerDataType -json` (cycle count, health) + IOKit `AppleSmartBattery` keys via `ioreg -rn AppleSmartBattery` (temperature, `DesignCapacity` vs `AppleRawMaxCapacity`); charge-limit shell `pmset -c`/`-b` + `chargelimit` on supported hardware, otherwise nudge-only.
- *Thermals:* `ProcessInfo.processInfo.thermalState` (nominal/fair/serious/critical, KVO-able) + top offenders from `ps -Aro %cpu,comm` sampled 2 s while the page is open.
- *Cleaner:* extend `StorageScan` with `safeClean(paths:)` — only exact allowlisted directories (a hard-coded SafeList plus config opt-ins), `du` before/after, deletion to Trash (`NSWorkspace.recycle`) never `rm` (undoable — the safe default), progress pushes via `NB.push`.
- *Report:* append daily rollups to `doctor-log.jsonl`; the report card diffs them.
- *Bridge:* `state["doctor"] = {batt:{cycles,health,chg}, therm:"nominal", clean:{reclaimable}}`; routes `doc:clean:<id>`, `doc:trash`, `doc:limit:<pct>`, `doc:report`.

**Interaction and motion.** Cleaning animates the storage bar shrinking with the existing segmented-bar language. The charge-limit band draws as a shaded 20–80 arc around the battery ring (same ring grammar). Destructive-ish actions (even Trash) confirm with a second click and a 3 s undo toast.

**Settings.** Clean targets on/off per item, "always to Trash" (locked on), charge limit % + schedule, thermal alerts (chip turns amber at "serious"), report day (Mon default), retention.

**Edge cases and privacy.** On hardware without charge limits, hide the feature rather than fake it (no invented data). `pmset` needs no sudo for `-c`/`-b` on Apple silicon via `sudo`… actually it does — Phase 1 ships nudge-only, Phase 3 adds a privileged helper *or* documents the one `sudo pmset` command for the user's own shell profile. Docker/`podman` detection is optional. File contents are never read — only sizes and paths on the safe list.

**Data shapes and key routes.** `state["doctor"] = {batt:{cycles,health,design,raw,temp,chgLimit}, therm:"nominal|fair|serious|critical", top:[{proc,cpu}], clean:{items:[{id,label,path,gb,safe}]}}`. Routes: `doc:clean:<id>` (recycle + report reclaimed), `doc:cancel`, `doc:limit:<pct>`, `doc:report`. The SafeList is code, not config: `~/Library/Developer/Xcode/DerivedData`, `~/Library/Caches`, `~/.npm/_cacache`, `~/Library/Caches/pip`, `~/.cache`, `~/Library/Containers/com.docker.docker/Data/vms` (dangling images only via `docker image prune` with the daemon check), old `~/Library/Application Support/MobileSync/Backup` — each entry carries a display name and a size probe function. Anything not on the list cannot be cleaned from the UI, period. Daily rollup line: `{t, cycles, health, free, reclaimable, thermMax}`.

**Rollout.** Phase 1: lab; Phase 2: battery + thermal cards (read-only); Phase 3: cleaner with 3 safest targets (DerivedData, user caches, npm cache); Phase 4: charge-limit + nudges; Phase 5: weekly report.

**Success criteria.** "Why is my Mac slow/hot/full" answered without Activity Monitor; at least one genuinely useful reclaim per week; zero user data leaves the machine.

---

## 6. NotchDrop Workbench — The Tray Evolved

**Concept.** The Tray holds dropped files; NotchDrop makes the notch a **transformation bench**. Drops land in *zones* (Tray shelf, Project drop (copies into a configured project folder), Snippet catch (text → clipboard pipeline), Image bench (resize/compress/convert with live before/after sizes)). Plus: **watch folders** (a folder that auto-imports new screenshots/exports into the tray), **snippets** (clipboard items pushed through named transforms: minify JSON, base64, slug, upper/lower, markdown→HTML), and **recipes** (multi-step chains: "Drop 10 photos → resize to 1600px → zip → AirDrop to iPhone").

**Why it fits.** Drag-and-drop onto the notch is already NotchBox's most physical interaction (DropShield exists purely for it). The tray-port lineage (the "original" app) was clearly built as a shelf/workbench — this completes the thought. The conversion kernel (`TrayConvert`, `Thumbs`, `makePDF`, `zip`) already exists; recipes are orchestration over it. One idea per surface: the Tray page stays the shelf; the Workbench is a second mode toggled by what you're dragging (the DropShield already knows the payload type).

**Surface and layout.** While a drag is airborne, the open box shows **drop zones as four soft targets** in the tray row (Shelf / Project / Snippet / Image bench), each with an icon and a one-word label — the dragged file's shadow previews into the hovered zone (the object is the interface). The Workbench page (Tray tab's second mode, toggled or dropped-into): left = watch folders (folder icon, "12 new today", auto-import toggle); centre = recipe list (name, steps as a filmstrip of icons, run button, last-run result); right = snippet transforms (drop text → pick transform → output with copy/drag-out). Image bench is an overlay: before/after slider, size delta, quality slider, format pills.

**Architecture.**
- *Zones:* extend `DropShield`/`TrayHost` drag handling — on drop, `zone` is the hovered target; routes `wd:drop:{shelf|project|snippet|image}`, `wd:watch:list|add|remove`, `wd:recipe:run:<id>`, `wd:snippet:<transform>`.
- *Watch folders:* `DispatchSource` vnode watchers per folder (the DesignHost already has folder-watching patterns to copy); auto-import copies into the tray store via `Tray.store` and shows a count badge.
- *Transforms:* pure functions in a new `Transforms.swift` (JSON/strings/images) built on existing `DocConvert`/`CGImageSource` code (resize via `CGImageSourceCreateThumbnailAtIndex` with max pixel size — already the Thumbs approach).
- *Recipes:* a tiny JSON DSL in config.json (`[{name, steps:[{op:"resize",w:1600},{op:"zip"},{op:"airdrop",to:"iPhone"}]}]`) executed serially by `RecipeRunner`, progress via `NB.push('wd', …)`.
- *Persistence:* recipes/watch lists in `config.json` (existing hot-reload); outputs stay in the tray store.

**Interaction and motion.** Zone hover lifts the target 2px with the spring easing (`devFeel` respects it). Recipe runs show the filmstrip filling left-to-right. All actions support drag-out of results (existing `beginFileDrag`).

**Settings.** Default zone per payload type, watch-folder behaviour (import vs notify), image defaults (1600px, 80% quality, WebP off — macOS-native formats only), recipe management (in config.json at first; a Phase 4 editor in-page).

**Edge cases and privacy.** Huge drops (>50 items) stream progress and never block the tick loop (work on `bg`). Watch folders must be user-picked (NSOpenPanel semantics via drag-in) — never auto-watch Downloads without asking. Text snippets pass `Clipboard.classify` so OTPs and code are labelled before any transform.

**Data shapes and key routes.** `state["wd"] = {zones:[{id,label,count}], watches:[{path,unread,newToday}], recipes:[{name,steps,last}], bench:{img:{before,after,w,h,fmt}}}`. Routes: `wd:drop:<zone>` (payload already lands via the existing pasteboard path — the zone only decides the *treatment*), `wd:watch:add:<path>`, `wd:recipe:run:<id>`, `wd:snippet:<transform>`, `wd:undo:<id>` (Trash-based like the cleaner). Recipe DSL example: `{"name":"photos→iPhone","steps":[{"op":"resize","w":1600,"q":80},{"op":"zip"},{"op":"airdrop"}]}` — a full run is one `RecipeRunner` pass on `bg` with per-step `NB.push('wd', …)` progress. Image bench reuses `CGImageSourceCreateThumbnailAtIndex` for the "after" preview at full accuracy, then writes via `CGImageDestination`.

**Rollout.** Phase 1: lab of the zone overlay; Phase 2: zone routing + image bench; Phase 3: transforms + snippet mode; Phase 4: watch folders; Phase 5: recipes + filmstrip.

**Success criteria.** The 10-photo → resized → zipped → AirDropped flow runs as one recipe in under 30 s of attention; the author stops opening Preview/HandBrake for quick conversions.

---

## 7. Fleet — Your Other Mac in the Notch

**Concept.** The author has a MacBook and (per the Devices folder) other Apple hardware. Fleet makes the notch the **status plane for the household of machines**: the MacBook shows the Mac mini's uptime/CPU/running dev servers, the mini shows the MacBook's battery and whether it's charging at the desk, and both share a **LAN clipboard** ("copy on one, paste on the other") and one-shot commands (lock, sleep, run startup command, open the folder page's project). All over the local network, using the `PhoneLink` token pattern — no cloud.

**Why it fits.** NotchBox already renders devices as rings (iPhone, AirPods); a Mac is just another ring with a richer expand. The architecture is proven: `PhoneLink` is a token-authenticated local listener; Fleet generalises it into a small **pairing protocol** (each machine runs NotchBox, they pair by a 6-digit code shown in the notch, tokens in Keychain). "One idea per surface": the Fleet card is status only; commands live in the expanded page.

**Surface and layout.** Home: the Devices card grows a fourth ring slot when paired (peer Mac battery/health) — or a compact "Fleet" strip under Dev servers showing peer dots (green awake, grey asleep, amber needs attention) + "mini: 3 servers up". The **Fleet** page: two device plates side-by-side (product renders from `Devices/` — MacBook Air render + a mini render), each with ring cluster (battery, CPU sparkline, disk free), uptime, and one-shot buttons (Lock, Sleep, Wake-on-LAN magic packet, Open project X's dev server). Bottom = LAN clipboard history strip (last 10 shared clips, per-source badge) and pairing status.

**Architecture.**
- *Transport:* `FleetLink.swift` — mDNS `_notchbox._tcp` discovery (`NWBrowser`) + HTTPS-ish JSON over the existing `NWListener` pattern (token in header, pairwise tokens in Keychain as `local.notchbox.fleet.<peer>`). Messages: `status` (push every 5 s while the peer's notch is open), `clip` (pasteboard item), `cmd` (lock/sleep/wake/shell-with-allowlist).
- *Status payload:* exactly the sensors that are cheap: `cpu()`, `memory()`, `disk()`, `battery()`, `devServers()`, uptime (`sysctl kern.boottime`).
- *Clipboard handoff:* on local copy (the Clipboard poller already sees it), if "share to fleet" is on for that kind (text/images, never classified secrets/OTP — reuse `Clipboard.classify`/`isOTP`/`clipboardExclude`), POST to peers; receiving side writes via `Clipboard.writeOwn` and shows a "Pasted from mini" toast.
- *Commands:* allowlist only (lock: `pmset displaysleepnow` / CGSession lock via `"/System/Library/CoreServices/Menu Extras/User.menu/Contents/Resources/CGSession" -suspend`; sleep: `pmset sleepnow`; wake: WoL magic packet UDP 9 — no arbitrary shell, ever).
- *Security:* pairing handshake exchanges random tokens over the LAN (displayed QR/6-digit), tokens Keychain-stored; every request HMAC'd; 403 without; a "Forget peer" action wipes.

**Interaction and motion.** Peer rings animate with the same springs as local devices. A shared-clip arrival shows a 2 s notch-level toast (a hairline row under the notch strip — the guide-line real estate) and the Tray clipboard gains the clip with a peer badge.

**Settings.** Peers (pair/forget), share-clipboard toggles per kind, allowlisted commands, status push cadence, "battery alerts" (notify when the MacBook drops below 20% while you're at the mini).

**Edge cases and privacy.** Sleep drops the peer to "asleep" (last-known + timestamp, grey ring — never stale-as-live). Mixed Wi-Fi/Ethernet fine (mDNS). If a peer token is compromised, "Forget peer" + re-pair. Clips containing `isOTP` or password-manager origins never cross. The LAN listener must bind to the interface list explicitly and reject non-local sources (validate `remoteEndpoint` against RFC1918/link-local).

**Data shapes and key routes.** `state["fleet"] = {peers:[{id,name,kind:"mac"|"mini",battery,charging,cpu,mem,disk,uptime,servers,lastSeen,awake}], clips:[{id,from,kind,thumb,t}]}`. Wire format: one JSON message per connection `{type:"status"|"clip"|"cmd", token, body}` over TCP, same framing as `PhoneLink` but with the HMAC stamp. Routes: `fl:pair`, `fl:forget:<id>`, `fl:cmd:<id>:<lock|sleep|wake>`, `fl:clip:<id>`, `fl:share:<kind>:<0|1>`. The Devices card ring for a peer uses the exact `.quad` markup and `setRing()` path the AirPods rings use — the Fleet page plates simply enlarge the same object grammar with the `Devices/` product renders.

**Rollout.** Phase 1: protocol lab + threat model note; Phase 2: pairing + status card; Phase 3: commands; Phase 4: clipboard handoff; Phase 5: alerts + WoL.

**Success criteria.** The MacBook battery is visible from the mini in one glance; copy-paste between machines beats every alternative the author has tried; zero cloud dependencies.

---

## 8. Theme Studio — Make the Glass Yours (Without Breaking the Grammar)

**Concept.** NotchBox ships two themes (v5 light frosted, v6 dark glass) and a scatter of prefs. Theme Studio is a proper **appearance engine**: theme packs (each a named set of CSS variables + material spec — e.g. "OLED Night", "Warm Daylight", "Graphite", "Focus Grey"), a **layout editor** for the Home bento (drag cards, resize columns, hide cards), per-schedule themes (dark after sunset — it already can know the time), and export/import of a single `.notchtheme.json` file. Crucially, the studio constrains itself: palettes are pre-mixed for AA contrast and meaning-colours (ok/warn/bad) stay fixed — you can restyle the glass, never break the semantics.

**Why it fits.** "Everything must work in both themes" is a principle because themes are coming. The repo is full of proof: `StyleSpec` (native glass), `body.v5/v6` (CSS), `nanoColour` (10 iPod finishes), the dashboard lab's three "worlds" (Catalogue/Encoder/Line map). The author clearly loves exploring visual systems — Theme Studio turns that energy into a supported feature instead of one-off labs.

**Surface and layout.** Settings gains a "Theme Studio" row → full page: left = theme pack grid (cards rendering the *actual* Home at 40% scale in each pack — the Design page's SnapshotQueue pattern miniaturised); centre = the live editor (a `layout-editor.html`-style canvas — that lab already exists at the repo root with draggable boxes! — where cards snap to the bento grid); right = variable inspector (frosted tint, radius, sheen on/off, ink/mut/track sliders with live AA-contrast readout — a green ✓ only when ≥4.5:1). Export/Import buttons at the foot.

**Architecture.**
- *Theme model:* `ThemePack` Codable = CSS variable map (the exact `body.v5` key set) + `StyleSpec` fields (material, radius, border, tint, sheen) + name/author. Built-ins compile into a `themes.json` bundled resource; user packs live in App Support.
- *Application:* `__STYLE__` becomes `__THEME__` (an inline `<style>` built from the pack); native side swaps `spec` at runtime (the box material/appearance are already parameterised — hoist `spec` from a `let` to a settable property and restyle on change).
- *Layout:* `state["layout"] = [{id:"music",x,y,w,h}, …]` consumed by a CSS-grid-mapped bento (current absolute layout becomes a template with named slots); editor writes layout JSON to UserDefaults.
- *Scheduling:* a `ThemeScheduler` (sunset via `EventKit`… no — via `CoreLocation`+simple civil-twilight formula or a user-set time; keep it dumb: "dark at 19:30" default).
- *Bridge:* `state["theme"]`, commands `th:apply:<id>`, `th:save:<name>`, `th:export`, `th:import`, `layout:move:<id>:<x>:<y>`, `layout:hide:<id>`.

**Interaction and motion.** Applying a pack cross-fades the tint layer (0.28 s, existing curve) — the box never flashes. The editor drags use the spring easing and snap with a 4px threshold. Contrast meter updates live; a pack that violates AA simply can't be applied (principle enforcement in code).

**Settings.** Current pack, schedule, per-card visibility, sheen/material per pack, reduced-motion override.

**Edge cases and privacy.** Third-party packs are plain JSON — validated on import (unknown keys dropped, contrast-checked). Dark-vibrancy vs clear-glass is a *material* choice per pack (the `NotchStyle` enum generalises). Layout changes must not break `window.up` element ids — the editor moves DOM containers only.

**Data shapes and key routes.** `ThemePack` JSON: `{"name":"OLED Night","vars":{"--card":"rgba(255,255,255,.08)","--ink":"#fff","--mut":"rgba(255,255,255,.62)",…},"spec":{"material":"dark","radius":26,"border":0.5,"sheen":false}}` — exactly the keys the `body.v5`/`body.v6` blocks already define, so converting the two current themes into packs is mechanical. `state["theme"] = {id,packs:[…],layout:[…],schedule:{on,darkAt,lightAt}}`. Routes: `th:apply:<id>`, `th:save:<name>`, `th:export:<name>`, `th:import`, `layout:move:<id>:<slot>`, `layout:hide:<id>`, `layout:reset`. The layout model is a slot grid (4 columns × 3 rows of named slots) rather than free pixels — drags snap cards between slots, which keeps `window.up` element ids and the 800×343 canvas stable. Contrast checking is a pure function over the var set (WCAG relative-luminance) run on every slider change; the Apply button disables at <4.5:1 for `--ink`/`--card` pairs.

**Rollout.** Phase 1: formalise `body.v5/v6` into a pack schema + 4 built-ins (lab first); Phase 2: runtime theme application (native + CSS); Phase 3: layout editor (port `layout-editor.html`); Phase 4: scheduling; Phase 5: export/import.

**Success criteria.** A new theme ships in minutes from a JSON file; the AA guard makes bad themes impossible; the author's daily driver is a pack, not the default.

---

## 9. Glance Log — The Notch Remembers Your Day (Privately)

**Concept.** Glance Log is an automatic, local-only **day journal** written by the signals NotchBox already has: music listened to (track + times), Claude windows and sessions, VPN countries and durations, battery/charging events, focus blocks (from Cabin), network outages, and app-context changes (counts only). The payoff is a scrubbable **timeline** ("what was I doing at 15:42?") and gentle weekly retros ("You listened to 14 h of music, flow peaked 10:00–12:00, your VPN was in Germany all Tuesday"). One rule governs everything: *the log is a mirror, not a spy* — it records states and events, never document contents, never window titles, never keystrokes.

**Why it fits.** The product purpose is "understand state in a second"; Glance Log adds "understand the *day* in a second". The data is 90% free (the state pump already computes everything). The timeline is pure object-grammar: a hairline per stream (music = one line of covers, VPN = a coloured band, battery = a sawtooth), the same visual dialect as the Dayline hairline and NetPilot ECGs.

**Surface and layout.** Home card (optional, off by default — balance): today's strip — a 340×40 thumbnail of the day so far (coloured bands per activity class) + "since 10:00: 3h flow · 41 tracks". The **Glance Log** page: the timeline canvas — x = time (06:00–24:00, zoomable to any hour), lanes = streams (Music lane with album-art dots at track starts; Focus lane as solid blocks; VPN lane as coloured bands with country labels; Battery lane as the charge sawtooth; Claude lane as tank-fills; Network lane as gaps where the link was down). Click a moment → a popover summarising every lane at that timestamp ("15:42 — Brothers in Arms (Dire Straits), VPN Germany, battery 71% charging, Claude window 34%, focus block 'invoice' 22 min in"). Weekly view: 7 strips + a "retros" card of computed facts (each fact hover-proves its source data — no vibes-only claims).

**Architecture.**
- *Recorder:* `GlanceRecorder.swift` subscribes to the same sources the Overlay already polls (hooks into `refreshData`, `pushSpx`, `btChanged`, VPN state changes, FocusEngine phases) and appends compact events to `glance-log.jsonl` (App Support): `{t, lane, kind, data}` — a rolling day-file, one per day, zipped after 30 days (NSFileCoordinator-safe append via `FileHandle`).
- *Derived facts:* a tiny analysis pass (`GlanceStats.swift`) computed on open (music minutes, top artists, flow-block histogram, VPN geography, charge health interplay with Mac Doctor data).
- *Timeline UI:* DOM/SVG lanes, not canvas (crisp at all scales, AA-able); the art dots reuse the covers already downloaded by `SpotifyLive`.
- *Bridge:* `state["glance"] = {dayPct, counts}` (card); routes `gl:day:<yyyy-mm-dd>`, `gl:range:<a>:<b>`, `gl:moment:<t>`, `gl:export` (JSON or Markdown day report — the Markdown export doubles as the author's own "DESIX"-style log).
- *Privacy switches:* lane-by-lane recording toggles; a global "Pause today"; a "shred day" action (secure-delete the file).

**Interaction and motion.** Scrubbing is 1:1 with the pointer (no inertia — it's a precision instrument). The popover follows the moment line. Album dots lift 2px on hover with the standard spring. Reduced motion: instant state changes only.

**Settings.** Recording on/off + per-lane, retention days (30 default), zip-after days, export format, weekly retro day, card visibility.

**Edge cases and privacy.** No document/window/keystore ever recorded — enforced by the recorder's vocabulary (only the known lane kinds can be written). The log lives in App Support and is excluded from any sharing flow; export is explicit. If the user pauses, the lane shows "paused" rather than a gap-as-silence. Songs recorded as (title, artist, times) only.

**Data shapes and key routes.** Event line: `{t, lane, kind, data}` with a closed vocabulary per lane — music: `track{uri,title,artist,art}` / `paused`; vpn: `on{country,city}` / `off`; battery: `pct,charging`; focus: `block{name}` / `end`; claude: `five,week`; net: `down` / `up`. One JSONL per local day (`glance-2026-12-16.jsonl`), appended within the existing push cycle (recorder observes `state` mutations, adding no new polling). Routes: `gl:day:<date>`, `gl:moment:<t>`, `gl:export:<fmt>`, `gl:pause`, `gl:shred:<date>`, `gl:lane:<name>:<0|1>`. The popover at moment *t* is computed by replaying events up to *t* per lane — an O(events) pass the page can do itself from a pushed day array (`NB.push('glance', {day, events})`), so scrubbing never round-trips to Swift.

**Rollout.** Phase 1: recorder + JSONL (invisible, start accruing test data); Phase 2: timeline page lab (demo data labelled); Phase 3: timeline UI + popover; Phase 4: weekly retro + export; Phase 5: Home strip.

**Success criteria.** "What was I doing at 15:42 yesterday?" answered in two clicks; the weekly retro is genuinely interesting to the author for four consecutive weeks.

---

## 10. Listening Room — The Music Surface's Concert Wing

**Concept.** The iPod nano card is already the emotional centre of the Home page. Listening Room is the full music page behind it: a **concert mode** (LRCLIB-synced lyrics rendered as a karaoke-type ribbon with the cover's palette, dimming non-current lines), a **listening journal** (today's tracks, minutes, top artists of the week — from Spotify's `recently-played` endpoint and the local play log), **bookmarks** (mark the current timestamp of a track with a note — "that guitar break"), a **sleep timer** (fade volume over N minutes via AppleScript `sound volume`, then pause), and **output-aware controls** (which AirPlay/Spotify Connect device is active, switchable from the Web API `devices` endpoint). Everything real: lyrics = LRCLIB (already fetched in `SpotifyLive.fetchLyrics`), stats = real play events (labelled demo only in labs), no invented BPM/key/energy (PRODUCT.md hard rule).

**Why it fits.** The author rejected earlier music labs as "empty, messy or full of useless content" — Listening Room is the disciplined version: every element earns its place (lyrics you actually read, stats that describe *your* listening, bookmarks that are yours). The nano card stays the one-second surface; Listening Room is where you linger during a good record. The design language is proven in `Design/Music/` (labs 5–6, the iPod classic, wheel, case, dock explorations).

**Surface and layout.** Clicking the nano card (or a new "Music" tab entry on the right strip) opens Listening Room: left 40% = the object — the cover at large size with a soft plate tint (the `palette()` accent colours, already computed), transport beneath, output device pill ("Living Room"); centre = the **lyrics ribbon** — 6–8 visible LRCLIB lines, current line large (17px) in ink, others muted (11.5px), auto-scroll with a 0.2 s ease, palette-tinted gradient wash behind; right = the journal column (today's track list with art dots + minutes, weekly top-5 artists as small bars) and bookmark entry for the current track. Sleep timer as a small ring dial in the corner of the cover plate. When no lyrics exist (`lyricsState: "none"`), the centre becomes the queue (already polled in `SpotifyLive`) — never an empty hole.

**Architecture.**
- *Lyrics:* already in `SpotifyLive` (LRCLIB + `parseLRC` + `window.liveLyr()` hooks in the nano). Promote to a first-class page: add `lyricsState` cache warming on track change (done), line-index interpolation `liveLyrIdx(pos)` (done for the nano — reuse).
- *Journal:* `recently-played` Web API (needs no new scope — `user-read-playback-state` covers… actually recently-played requires `user-read-recently-played`; add it to `SpotifyLive.scopes` and re-consent) + the local `GlanceRecorder` music lane as fallback. Stats computed on open.
- *Bookmarks:* `music-bookmarks.json` in App Support: `{uri, pos, note, t}`; commands `lr:bookmark`, `lr:note:<text>`, `lr:goto:<id>`.
- *Sleep timer:* `SleepTimer.swift` — AppleScript `set sound volume` ramp (70→0 over N min) then `pause`; cancellable; ring dial state in `state["lr"]`.
- *Output devices:* Web API `GET /me/player/devices` + `PUT /me/player` transfer — only when connected.
- *Bridge:* `state["lr"] = {lyrics:[…], idx, journal:[…], marks:[…], sleep:{min,left}, devices:[…]}`, commands above + `lr:seek:<frac>` (reuse `seek:`), `lr:device:<id>`.

**Interaction and motion.** The ribbon scroll is smooth (0.2 s ease) but instant under reduced motion. The current line's tint lerps between palette colours as the cover blur shifts (0.6 s). Bookmarks drop a small tick on the seek bar (the `b` tick grammar from the Claude card). Sleep timer ring breathes slowly in its final minute (amber).

**Settings.** Lyrics on/off + font size (11.5/13/17px), ribbon vs static list, journal visibility, weekly-top window (7/30 days), sleep presets (15/30/45/60), output pill on/off, "auto-open Listening Room on track change" (default off).

**Edge cases and privacy.** LRCLIB misses → queue fallback (never fake lyrics). Instrumentals: "Instrumental" chip. Spotify free-tier limits on `transfer-playback`: hide rather than fail. All listening data is local except the two Spotify Web API reads the author already consented to.

**Data shapes and key routes.** `state["lr"] = {lyrics:{state,lines:[{t,s}]}, idx, journal:[{uri,title,artist,art,plays,minutes}], week:[{artist,minutes}], marks:[{uri,pos,note,t}], sleep:{min,left,vol}, devices:[{id,name,active,type}]}`. Routes: `lr:bookmark`, `lr:note:<text>`, `lr:goto:<id>`, `lr:sleep:<min>`, `lr:sleep:off`, `lr:device:<id>`, `lr:seek:<frac>`. Lyrics interpolation: `liveLyrIdx(pos)` (already implemented for the nano) advances the highlight; the ribbon's scroll position is a pure function of `idx` so any late `spx` push self-corrects. Journal refresh is a single `GET /me/player/recently-played?limit=50` every 5 minutes while the page is open, merged with the local play log so offline listening still counts.

**Rollout.** Phase 1: pick from `Design/Music/` labs (or lab the ribbon); Phase 2: lyrics ribbon page; Phase 3: journal + stats (needs `recently-played` scope); Phase 4: bookmarks + sleep timer; Phase 5: output devices.

**Success criteria.** Listening to a favourite record with the ribbon is better than with any lyrics app; the sleep timer becomes a nightly habit; the weekly top-5 matches the author's sense of their own week.

---

## Appendix — Cross-Cutting Engineering Notes for All Ten

- **State pump discipline:** every new module follows the established pattern — cheap reads at 1 s, expensive reads on open + slow cadences (20/60/90 s), heavy payloads on their own topic (`upx`, `tbTree`, `NB.push`), all background queues named `notchbox.*`.
- **Labs first.** Each plan's Phase 1 is a single-file HTML lab under `Design/<Area>/`, with demo data explicitly labelled until live data lands (PRODUCT.md rule), reviewed against both themes and the AA/11px rules.
- **Bridge growth:** prefer new string commands on the Home `cmd` bridge and JSON routes on `nb`/`nbf`/`nbd`; keep `TrayHost.clean()` sanitisation at every boundary.
- **Config:** anything user-shaped (projects, probes, recipes, themes) goes in `config.json` with Codable defaults, hot-reloaded on mtime — the existing mechanism.
- **No new dependencies, no network except documented endpoints** (Anthropic usage, NordVPN APIs, LRCLIB, Spotify Web API, optional weather), each with cache-free or cached-15-min discipline as appropriate.
- **Honesty:** every chart, ring and number is sourced from the tables in `CLAUDE.md` §7 or the plan's own architecture section; nothing is invented; derived metrics (runway, burn) show their method on hover.
