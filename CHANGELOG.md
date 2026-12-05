# Changelog

## 0.25.1 (unreleased)

Run means run, Allow means allow.

- Run (and Run once in…) starts the agent with one press. The "Run with Paseo agent" confirmation
  and its setting, Confirm before running, are gone; a stored value is ignored. The start notice
  names the provider and mode, for example "claude/claude-sonnet-5-5, Auto mode".
- Allow on a permission in the card answers with one tap; the Confirm allow step is gone. Allow
  still waits until masked typed text is shown, and is still offered only when the card can show
  everything the permission would allow.
- The other two-step confirmations stay: Stop, and the image download in the settings.

## 0.25.0 (unreleased)

Bitwarden is removed from the signed-in Server browser. The signed-in browser itself (neko, Log in
to sites, Take over, the fail-closed takeover guard of 0.24.2, the DevTools and MCP filters, the
relay) stays as it was.

### Removed: Bitwarden

- **The Bitwarden image variant** (`signed-in-bitwarden/`: the pinned release, its install script,
  the policy overlay), the `-bw` image tags, the per-install extension signing key and the BuildKit
  secret that carried it.
- **The settings:** the Bitwarden row, Download and enable / Download Bitwarden again, Turn Bitwarden
  off, Apply the Bitwarden choice now, Lock Bitwarden now, the recommended Bitwarden settings and the
  pin note; the `signed-in.bitwarden` RPC and the `bitwarden` part of `signed-in.status`.
- **The vault lock:** the lock tool (`server-browser/bitwarden-lock.mjs`), the daemon's lock check,
  lock now, lock on release, its back-off and browser-restart rules; the relay's lock mode
  (`BP_LOCK_ON_RELEASE`, `lockPending`/`lockGeneration`/`lockFailed`, `POST /bp/locked` and
  `/bp/lock-failed`); the run's "being secured" and "the owner has to act" states and texts. The
  takeover guard now knows only released, owner and unavailable; it fails closed exactly as in
  0.24.2 (starts held, only a valid fresh release opens, sequence order, epochs, bootId, withheld
  results). A status from an older relay that still says `securing` or `lockFailed` holds as the
  owner's control.
- **The card's** Lock Bitwarden now / Restart browser panel and its Bitwarden takeover hint.
- **Bitwarden-only filtering:** the DevTools filter's click, tap and keyboard checks on extension
  frames and hiding extension content-script worlds. Kept as generic hardening: extension targets
  stay hidden (also a target or frame of the run that turns into an extension page after it was
  attached: it is taken away from the run), navigation to
  `chrome-extension://` pages and the whole `Extensions.*` domain stay refused, and the MCP filter
  still refuses tool calls that name an extension page.
- **The agent prompt's** password-manager paragraph, and the smoke test's Bitwarden checks.

### Changed

- **No extensions at all.** The signed-in image's policy now carries the hardening of the former
  variant: every extension blocked (`ExtensionInstallBlocklist: ["*"]`), an empty force-install list,
  no install sources, no external extensions, developer mode off, the Chrome Web Store blocked; and
  `chrome-extension://*` stays blocked by URL.
- **Restart the signed-in browser** in the settings is now a generic action (`signed-in.control`
  `restart`: a graceful stop, logins kept, then a start); the "takeover state cannot be confirmed"
  text points there.

### Migration (automatic, fail safe)

- **Settings:** stored `bitwarden` and `bitwardenConsent` values are ignored (the schema drops
  unknown keys; no version bump, nothing breaks on an old document).
- **A browser still on the Bitwarden image** is never handed to a new run or session (Run says the
  browser is in use; a new session of a run gets none), and it starts again with the plain image as
  soon as no run holds it, also with a viewer connected (logins kept). A run that held it through the
  update keeps it while nothing happens (its old relay still pauses it after a takeover).
- **The pause is never lifted on that browser with a relay alone** (its vault may be unlocked in
  memory): when its relay waits for a vault lock and no viewer is connected (checked at the daemon's
  start and every idle check), when its relay is gone, or on a new viewer key, the whole signed-in
  browser restarts on the plain image. The run's MCP container goes first, so **that run loses its
  browser** (as with Restart browser; start it again) and none of its calls reach the old browser;
  neko stops gracefully (logins kept, in-memory keys gone). An unreadable image counts as Bitwarden.
  A pre-0.25.0 relay on a plain browser is restarted alone, without the lock.
- **State directory:** the signing key (`signed-in/bitwarden-key.pem`, also a temp file of it) and
  the variant's build contexts are deleted; the `browser-prompt-signed-in:*-bw*` images are removed
  with `docker rmi` (no force: an image a container still uses stays until a later check). Every
  file, folder and image is its own best-effort step; what is left is retried at the idle checks, at
  most 5 rounds per daemon start; it never fails a start.
- **Profile:** at the browser's next start its start script removes what every recorded Bitwarden
  build (`.bp-bitwarden-ids`, plus the first 0.23.0 store id where it left traces) left in the
  profile: extension data directories, IndexedDB and File System entries, the shared extension
  databases and its preference entries. After the first pass whose preference cleanup succeeded (at
  most 3 passes otherwise) it removes `.bp-bitwarden-ids` and its markers and never runs again.
  Site logins and cookies are
  never touched. (The DevTools clearing of the extension origins' storage is gone with the lock tool;
  Bitwarden's vault cache lives in Local Extension Settings, which the script removes.)

## 0.24.2 (unreleased)

Plugin registry review of 0.24.1: the signed-in browser's takeover guard now fails closed.

- **Tools start paused and open only on a confirmed release.** The run's takeover guard
  (`createControlGuard`) used to start open and treat a missing `ownerControl` as release; without
  Bitwarden it also opened after 3 failed reads. Now, for every signed-in run (with or without
  Bitwarden): the guard starts held; only a 2xx relay status whose JSON body is an object with
  `ownerControl` strictly `false` releases; a missing or non-boolean `ownerControl`, a non-object
  body, a non-2xx status, a timeout or an unreachable relay holds (unknown = paused); one failed or
  invalid read after a release holds again, and no number of failures opens it; a release older than
  3 seconds without a newer one holds (checked at every call and result, also between polls); older
  results are still ignored by sequence number. The first read finishes before Playwright MCP starts
  and before any agent message is read. A call while held is refused; while the state is unavailable
  the agent is told to wait about 5 seconds and try again. `BP_CONTROL_FAIL_CLOSED` is gone (it is
  always fail closed), and the signed-in MCP container and its launcher refuse to start without the
  relay's takeover address. The relay's `GET /control` already returns an explicit boolean
  `ownerControl`. The clean Server browser has no takeover guard and is unchanged.
- **Release counted from the relay's read, on a monotonic clock.** The relay's `GET /control` now
  also returns `sampledAgoMs` (age of its last read of neko), `bootId` and a control `epoch`
  (grows at every held period and lock request); a release without them is invalid. Its 3 s
  lifetime (poll timeout + 2 poll intervals + 1 relay read interval) counts from the relay's read,
  with `performance.now()`; a clock that goes backwards holds. The relay reads neko and the run reads
  the relay every 500 ms (was 1 s), and the relay reads again right after a control request it
  forwards.
- **neko's host counts without a viewer, and control is not taken over REST without one.** The relay
  holds whenever neko last reported a host (until a reset or a new read clears it), and refuses a
  REST control take, request or hand-over from a session without its own viewer WebSocket.
- **Request ids are tracked strictly.** Ids must be strings or numbers; a request whose id is in flight
  (or was given up on) is refused before Playwright MCP sees it, so a reused id can no longer clear
  the mark of a call that overlapped a takeover; answers to untracked ids, second answers and answers
  without an id are dropped. Requests other than initialize, ping, tools/list and tools/call are
  refused. Lines over 8 MB (32 MB from Playwright MCP) are dropped whole.
- **A relay blip no longer looks like a takeover, and its results are never released.** The result
  of a call that was in flight while the status was unavailable or stale (or while the relay
  restarted) is always withheld with "the browser status could not be confirmed while this call
  ran… take a snapshot before you repeat it", never released later. Only a real `ownerControl:
  true`, or an epoch that moved between two good polls, withholds with the owner-control text; the
  relay's epoch also moves for every viewer WebSocket that opens or closes and before and after
  every control request it forwards.
- **Unsure is not a takeover; neko reads are short.** When the relay cannot read neko while a viewer
  is connected it still pauses the run, but reports `known: false`: the run treats that as
  unavailable (results of calls in flight are withheld with the unconfirmed text, not "the owner
  has taken over"), and it does not move the epoch. The relay's reads of neko's control state and
  the login before them give up after 1.5 s (were 10 s). Over-long lines are answered with an error
  when their id can be read (start of the agent's message, end of Playwright MCP's answer), in the
  clean Server browser too.
- **Last review round.** The run compares its in-flight calls with the state right before it applies
  each new relay read (a release that went stale in between is no longer skipped). The id of a call
  given up on stays retired until Playwright MCP answers it, never by age. A duplicate id is refused
  before `logging/setLevel` is answered. The relay reports `ownerControl: true` while it forwards a
  control request and until a read of neko that began after it.
- **Notifications and methods.** A `tools/call` without an id is dropped; of the agent's
  notifications only initialized, cancelled and roots/list_changed pass; from Playwright MCP only
  tools/list_changed, cancelled, roots/list and ping (progress and log messages are dropped).
  `logging/setLevel` is answered by the filter. A request without an answer in 10 minutes gets an
  error; its id, like a cancelled one, stays retired for 10 minutes (never evicted early; at 1000
  retired ids new requests are refused).
- The poll and both directions of the stdio filter moved into `mcp-filter.mjs`
  (`createControlPoller`, `createRunFilter`) and have behavioural tests.
- **A failed signed-in setup gives back what it replaced.** When the MCP server setup of a signed-in
  run fails after its claim, the admission and starting window the claim replaced (an earlier session
  of the same run) are restored instead of dropped; with none to restore, its starting entry goes as
  well, so the browser is no longer reported busy for up to 2 minutes. With two setups of the same
  run failing at once, the nearest earlier admission whose setup did not fail comes back (never a
  failed one), and a release that happened during the setup is not undone.

## 0.24.1 (unreleased)

Follow-ups from the review of the redesigned card (0.24.0).

- **A stale close no longer drops a newer session.** The close and archive events carry no time or
  session, so a close of an older session could arrive after a refresh or resume admitted a new one
  for the same run, dropping its slot (the Server browser cap and the signed-in browser's one run at
  a time were briefly bypassable) and removing its containers. The hook now ignores an event about an
  agent the daemon shows as live again, keeps the slot of a run admitted after the event was seen,
  and removes only the older sessions' containers (the new session is kept). The status read is made
  only for runs this plugin has a browser for, with a 5 s limit.
- **Stop** keeps the card showing the run stopped even if saving that mark fails; it then logs a
  warning and says so in a short notice (after a reload the card may show the run as going).
- The README screenshots and tour were re-recorded for the redesigned card.

## 0.24.0 (unreleased)

- **Redesigned card.** One filled button per state. **Run** is a split button: the main part runs
  the steps in your default browser and names it; its chevron opens **Run once in…** with every browser (signed-in and clean Server
  browser, Paseo browser, and Claude in Chrome tab with a Claude provider). A row runs once and does
  not change the default; **Change the default…** opens the settings. The default is the browser you
  had as your usual way before 0.24, else the **Paseo browser**; the signed-in Server browser (your
  logins) is the default only when you choose it, and a Claude in Chrome choice without a Claude
  provider falls back to the Paseo browser.
- **Send to ChatGPT** and **Send to Claude** replace the Desktop, Web and Chrome tab buttons. Where
  they open is a setting (Settings › Send to: ChatGPT desktop app, ChatGPT web or copy only; Claude
  desktop app or copy only). Until you choose, your usual way from before 0.24 decides, so nothing
  changes on the update. On a phone the Send buttons have their own row and there is no Send to
  Claude (no Claude app link there, as before). After a send, the card says it does not report back.
  Claude's Chrome tab is a Paseo agent run, so it moved to Run once in….
- **Stop** (new): while a run is going, **Watch** (the agent's view, or the signed-in browser's
  viewer for a signed-in run) and **Stop**. Stop asks for a second press, then archives the run's
  agent, the same stop the mode guard uses, and only a run this chat's card recorded (never the
  chat's own agent); its history stays in Paseo. The run record is marked stopped, so the card shows
  it as stopped (not done) after a reload and on other devices.
- A run that is stopped or closed frees its Server browser slot or the signed-in browser at once
  (before, a run stopped in its first two minutes held it until then), and its containers are removed
  also after a daemon restart when a card recorded it as a browser run.
- **Needs you**: an amber panel with the question or permission and, for a signed-in run, a
  full-width **Take over the browser**. The owner prompt box and its exact-action Allow checks are
  unchanged.
- **Done**: full contrast with a green border, folded to a summary line with **Run again**; **Show
  steps** brings back the steps and the Send buttons. **Copy steps** and **Mark done** / **Not done**
  are in a quiet last row in every state.
- The step bar has one segment per step (up to 12). The card shows the latest screenshot by default
  (beside the status in a wide card); one per step is under Advanced › Thumbnails. A choice saved
  before is kept; an owner without saved plugin settings now gets Latest only instead of All steps.
- **Settings**: three groups (Run, Send to, Signed-in Server browser) with everything else under a
  collapsed **Advanced**. The new choices live in their own host settings document (`card`), so the
  `preferences` document keeps version 18 and an older plugin version ignores them. Once you pick a
  Run default or a Send to target there, it no longer follows the old usual way (there is no "as
  before" choice to go back to). Buttons are at least 44 high on any touch screen (iPad included).
- The Command Center's Open last browser prompt in ChatGPT goes where Send to ChatGPT goes.

## 0.23.1 (unreleased)

Follow-ups from the reviews of the Bitwarden work (0.23.0). Fail closed on lock, fail safe on wipe.

- **Restart for a failed lock decided after the checks:** whether Chromium is restarted for a lock
  that could not be verified is decided only after the lock and reload rounds failed, with the relay
  asked again then and compared with what it said before: never while a viewer is connected or you
  hold control, and not when a viewer was used, a takeover began or ended, the relay started again
  meanwhile, or the relay stopped answering. The run then stays paused and is told you have to act.
- **Lock backoff forgotten when it no longer applies:** the growing pause after failed locks is reset
  once nothing is pending and when the relay started again (the relay's status now names its start,
  `bootId`), so an old pause never delays a lock that is needed now.
- **Signing key file:** written atomically (a new 0600 file in the same directory, flushed, renamed,
  the directory flushed; the temp file removed on any failure), read through `O_NOFOLLOW` descriptors
  (fstat, fchmod: no check-then-read race; a symlinked directory or key is refused; an empty or
  truncated key is an error, never a reason to make a new key and id),
  and the file (0600) and its directory (0700) are tightened again on every daemon start, not only
  when the key is made. A key that is not a regular file of the daemon user is refused; then, like an
  unreadable key, the browser keeps the image it runs (no switch to "no Bitwarden" on a guess).
- **Unknown settings keep the vault:** the daemon's view of the settings is one tested function; not
  ready, invalid, a failed read or a Bitwarden value that is not a boolean count as unknown (keep what
  runs), only an explicit off turns Bitwarden off and removes its data.
- **A failed pin probe is never "no Bitwarden":** the daemon reads the installed build from neko's
  pin file with a probe that reports "no pin file" itself. A docker exec error, a timeout or an
  unparseable pin keeps the run paused ("cannot read the Bitwarden pin; staying paused") unless the
  running image is certainly a plain one, and the cleanup of earlier builds then clears nothing (it
  used to clear the current build's data too). With the relay down, an image name that cannot be
  read counts as possibly Bitwarden (the vault is locked).
- **Any Bitwarden image fails closed:** a Bitwarden variant that this daemon would not build now (an
  older one still running after a plugin update) still gets a relay that locks on release, the lock
  while the relay is down, and a fail-closed run guard; the owner's consent alone also makes the run
  guard fail closed.
- **Start script:** the installed build's id is dropped from `.bp-bitwarden-dbs-cleared`, so its
  shared extension databases are cleared again if it ever becomes stale later. This changes the
  signed-in image: after this update, Bitwarden has to be downloaded again (and you log in to it again).
- **Wording:** the settings, README and SECURITY.md say that a plugin update that changes the browser
  image (not only a newer Bitwarden pin) can require downloading Bitwarden again and logging in again,
  and no longer say that each build gets its own extension id.

## 0.23.0 (unreleased)

- **Bitwarden in the signed-in Server browser (optional, off by default).** Settings › Signed-in
  Server browser › **Download and enable Bitwarden**, then **Confirm download** (the daemon refuses a
  download that is not confirmed): the daemon builds a variant of the signed-in image with the
  Bitwarden Password Manager release pinned in `signed-in-bitwarden/bitwarden.json` (2026.11.0 from
  Bitwarden's GitHub releases; size and SHA-256 checked; the same files as the Chrome Web Store
  build), packed unchanged into a CRX signed with this install's key, and Chromium force-installs it
  by policy from a local update manifest (it never updates itself; every other extension is blocked,
  developer mode off, the store blocked). Use it while you hold control: unlock it, fill logins from
  the inline menu, toolbar popup or shortcut, and use it for passkeys.
- The agent never gets it: the DevTools filter hides every `chrome-extension://` target and the frames
  Bitwarden puts into its pages (also one that commits to an extension page after it attached),
  refuses navigation to extension pages, clicks and taps on extension frames, keys while the focus
  is in one (read in the filter's own isolated world), and the `Extensions` domain; while you hold
  control it refuses everything that acts on or reads a page. The MCP filter refuses tool calls that
  name an extension page; the agent is told never to open or use the password manager.
- Every time you release control (or close the viewer), Bitwarden is locked before the run goes on:
  the relay keeps the run paused until the daemon has called Bitwarden's own lock through Chromium's
  DevTools (from a short-lived locked-down container, not the agent's filter) and verified that no
  account is unlocked; otherwise a reload of the extension, then a browser restart. Only a verified
  lock lets the run continue; the card and the settings show a pending or failed lock and offer
  **Lock Bitwarden now** and **Restart browser**. With Bitwarden, the run's takeover guard fails
  closed when the relay cannot be asked, and the daemon locks the vault anyway.
- **Turn Bitwarden off** uninstalls it and removes its data from the profile at the browser's next
  start. The extension is signed with this install's key (made once, kept 0600 in the plugin's state
  directory, given to the image build only as a BuildKit secret), so its id and Bitwarden's local
  data survive new images and pins; a new pin asks for a new confirmation (the consent names the
  release's SHA-256). The signed-in image is rebuilt once (its start script changed).
- A lock that cannot be verified is reported to the run ("the owner has to act"), retried after a
  growing pause, never while you hold control, and the browser is restarted for it only with no
  viewer connected. Unknown settings never switch the browser's image.
- A running signed-in browser started from an older image (after a plugin update, or Bitwarden turned
  on or off) is stopped gracefully and started again with the right image as soon as no run holds it;
  meanwhile the settings show **Update pending**.
- The settings show the recommended Bitwarden settings first (vault timeout 1 minute with Lock, never
  "Never", no PIN, autofill on page load off, no card or identity suggestions), which Bitwarden offers
  no policy for.
- Smoke test: with Bitwarden (on unless `SMOKE_BITWARDEN=0`), the pin, force-install and policies,
  that the agent cannot see, attach to, open, click or type into any extension target or frame (also
  a real Bitwarden frame in its tab), the verified lock (also with a page holding fullscreen and the
  keyboard), releasing control from WebKit (iPad, iPhone, desktop Safari) locking the vault, a relay
  that goes away during a run, a new pin under a run, and turning Bitwarden off.

## 0.22.3 (unreleased)

- Signed-in browser on an iPad with a hardware keyboard (Magic Keyboard): after **Request
  controls**, typing now reaches the page. neko's client takes keys only from a hidden text field
  over the video, and on touch devices it never focused that field: its tap handler cancels the
  touch (so the tap did not focus it either) and it focuses on hover only without touch. Only the
  keyboard button focused it, and that also opened the on-screen keyboard. The signed-in image now
  loads a small script (`signed-in/viewer.js`): on touch devices a tap or click on the video, and
  getting control, focus that field without opening the on-screen keyboard (`inputmode="none"`), so
  keys from a hardware keyboard work right away (Shift, Backspace, Enter, Tab, arrows; Cmd
  shortcuts arrive as Ctrl, as before). The keyboard button still opens the on-screen keyboard.
- Typing no longer loses capitals and symbols that arrive without a Shift key press (the on-screen
  keyboard's text, dictation): neko sent "T" without Shift and the remote desktop typed "t", so a
  password typed on the on-screen keyboard came out wrong. A one-line hook in neko's key handler
  (patched in the image; the build fails if neko's code does not match) holds Shift around such
  keys unless Shift, Caps Lock (for letters), Ctrl, Alt or Meta is down already; Shift is always
  released again. Known limit: neko never reports the remote desktop's Caps Lock (it sends the
  local one only when a mouse or trackpad enters the video), so with the remote Caps Lock on, a
  capital from the on-screen keyboard comes out lowercase.
- The field sets autocorrect, autocapitalize, spell check and writing suggestions off, which asks
  iOS not to change or suggest from what you type (best effort).
- The viewer's stylesheet and script are served under content-hashed names
  (`bp-viewer-<hash>.css/.js`), so a browser never uses a cached copy from an older image.
- The image is rebuilt once (new tag); the owner downloads it again with the two-press consent.
- Smoke test (WebKit): on the iPad a hardware keyboard types right after a tap, without the
  keyboard button (Shift, Backspace, arrows, Enter); the keyboard button opens the on-screen
  keyboard on the iPad and iPhone and its text keeps capitals and symbols; desktop Safari types as
  before; still no refused request and no "Blocked" toast.

## 0.22.2 (unreleased)

- Signed-in browser on an iPad (Safari): no more "Blocked by the browser-prompt relay." toast, and
  you can type. The viewer logged you in to neko as an admin, so on a tablet or computer neko showed
  its admin buttons (the mouse and lock icons at the top lock the room's controls and logins; the
  settings tab had room toggles and a broadcast field), and the relay refused each of them. You now
  log in as a regular member that can watch and take control, so neko no longer shows them; take
  control with **Request controls** at the bottom, as before. Only the relay's own service login is
  an admin. neko's screen resolution menu (an admin action) is gone with them; the relay still
  switches to a portrait stream for phones.
- The on-screen keyboard button now shows on iPads: neko showed it only on screens up to 768 px
  wide, so an iPad could tap into the page but not type. The signed-in image links a small
  stylesheet (`signed-in/viewer.css`) that shows it on touch screens of any width. The image is
  rebuilt once (it is tagged with a hash of its build context).
- Safari fetched neko's `site.webmanifest` without the viewer cookie and got a 401; the relay now
  answers that one path itself with a constant manifest.
- The relay also logs a write it refuses for a missing or foreign Origin (method and path only).
- Smoke test: the viewer checks now also run in WebKit (iPad as iPadOS Safari reports itself,
  iPhone, desktop Safari), press every neko control those layouts show, and require no refused
  request and no "Blocked" toast; taps and typing must reach the agent's page.

## 0.22.1 (unreleased)

- When a signed-in Server browser run waits for you (a login or a 2FA code), the card shows a
  full **Take over the browser** button right above the question, not only the small link in the
  status line.

## 0.22.0 (unreleased)

- New: Paseo › **Server (signed in)** on the card (desktop and phones), and as a usual way to start.
  It runs the agent in your own persistent, signed-in Chromium on the Paseo server, so you never
  need the Mac: log in to sites once (2FA included) under Settings › Signed-in Server browser ›
  **Log in to sites**, and while a run goes, the card's **Take over** opens that browser live on
  your phone or computer to log in, enter a code or solve a captcha. You accepted that these login
  sessions live on the Paseo server, in a Docker volume only this browser uses.
- The browser is [neko](https://github.com/m1k1o/neko) 3.2.0 with Chromium 155 (Apache-2.0),
  pinned by digest, with three overrides in `signed-in/`: DevTools on its own loopback only,
  Chromium's sandbox on, session restore; a start script that sends every request (loopback too)
  through the filtering proxy and refuses to start without it; a policy that keeps cookies, allows
  DevTools for the agent and turns off the forced extensions, password manager, autofill, sync,
  downloads and file pickers.
- One stack per plugin instance, started on demand and stopped after 30 minutes without a run or
  viewer: an internal network, the Server browser's proxy sidecar (same filter), neko (internal
  network only, `SETUID`/`SETGID`/`CHOWN`/`SYS_CHROOT` only, `no-new-privileges`, Playwright's
  seccomp profile, read-only root, only the profile volume, limits, no log, metrics off), and a
  relay published only on the Tailscale address (the launcher's bind address).
- A signed-in run gets the same pinned, filtered Playwright MCP as a Server browser run, attached
  over the DevTools protocol from a container in neko's network namespace, with the same gate
  (labels, one-time ticket, the card's run record marked `browser:signed-in`) and sweep. One run at
  a time; a second press says the browser is in use.
- The owner's viewer: Paseo asks the daemon for a one-time link (HMAC-signed ticket in the URL
  fragment, valid once for 5 minutes); the relay trades it for an HttpOnly, SameSite=Strict cookie,
  logs in to neko for you with a generated password, never hands neko's token to the browser,
  forwards only the client files, the WebSocket and the control routes, refuses `/metrics`, `/health`
  and neko's management APIs, and checks Host and Origin (also on the WebSocket). A phone gets a
  portrait desktop (720×1280) while it watches. WebRTC runs over ICE-TCP on the next port.
- Settings › **Signed-in Server browser**: status, **Download and build** (two presses, like
  0.21.1), Log in to sites, Stop now, **Log out of everything** (two presses: removes the profile
  volume and makes new keys), **New viewer key** (two presses), the viewer port (default 5301) and
  an optional https address for `tailscale serve`.
- A prompt variant for signed-in runs: the browser is signed in to your accounts, so work only in
  its own tabs on the sites of the steps, and never type credentials: on a login, 2FA or captcha it
  asks you to press Take over and answer "done", then continues. All other rules of a run stay.
- The Server browser image now also holds the relay, so its tag changes: press Download and build
  under Settings › Server browser once more (the base image is usually still there, so this is
  quick).
- Settings stay rollback-safe: "signed-in" is added to the usual ways without a version bump, and the
  signed-in browser's own settings live in a new `signed-in` settings document older versions
  ignore.
- Security review fixes: the viewer cookie has a random name and a random path per relay start, lasts
  2 hours at most and 20 minutes without use, and is bound to the login's address; CORS headers from
  neko are dropped; failed tickets are counted per address; a ticket is used up only once neko let
  the owner in; tickets are signed with a key salted per relay start. Chromium's internal pages
  (`chrome://`, `chrome-untrusted://`, `devtools://`, `view-source:`, `about:` but `about:blank`) are
  blocked by policy, the address bar uses the native suggestion popup, and metrics reporting,
  background mode, component updates, domain reliability, crash reports and sync are off. No STUN
  or TURN servers. While the owner holds control in the viewer, the run's MCP filter pauses every
  tool call (the relay tells it, through an unpublished port). The relay and proxy stop themselves
  after 7 days. The browser is always stopped gracefully (45 s to write cookies). SECURITY.md says
  how to stop and wipe a stack left running after removing the plugin.
- Second review round: signed-in runs no longer get `browser_evaluate`, `browser_console_messages` or
  `browser_network_requests` (their own allowlist, 17 tools; the prompt's list matches). A
  DevTools-protocol filter in the run's container hides the owner's tabs (open at attach, opened
  while the owner holds control, and their popups) and refuses closing the browser. The takeover
  guard fails closed when unsure (the relay reports held while it cannot read neko's state with a
  viewer connected; the run keeps a held state through failed reads for 10 s and opens only after
  3 in a row), polls one at a time, and withholds results that arrive during or overlap a takeover;
  the relay resets control when the last viewer leaves. Bad tickets are delayed by 500 ms instead of
  a lockout. The takeover port listens only on the relay's internal-network address. One run at a
  time is checked and claimed atomically. A missing relay or proxy is restarted alone (neko keeps
  running; Chromium finds the proxy by name), and the relay's 7-day exit waits for viewers to leave.
  `browser_install` is named among the turned-off tools.
- Final review round: the takeover guard holds only while a viewer is connected (no endless pause when
  neko's control state cannot be read; a control left held without a viewer is reset, retried).
  The DevTools filter is an allowlist: the run sees only pages it created and their popups opened
  while the owner does not hold control; restored tabs, tabs the owner opens (also while no client
  is connected) and every other target stay hidden; more targeted commands and the all-cookie
  commands are refused. `javascript:` and `data:` URLs are blocked by policy. The agent asks the
  owner to log in in a new tab, which it cannot see.

## 0.21.1 (unreleased)

- The Server browser image is downloaded (about 2.6 GB) and built only when you choose to:
  Settings › Server browser › **Download and build**, then **Confirm download**. Pressing Server
  browser on a card never starts a download any more; until the image is there it says how to set
  it up.

## 0.21.0 (unreleased)

- New: Paseo › **Server browser** on the card, next to Paseo browser. It starts a Paseo agent with
  its own headless Chromium in a throwaway Docker container on the Paseo server, driven by a pinned
  Playwright MCP, so no desktop app is needed (on phones it is the only agent way that works without
  your Mac). That browser is not signed in to any of your accounts: for public pages and checks. A
  run that needs a login or a secret stops and says to use the Paseo browser; it never asks for or
  types credentials.
- Per session, a launcher on the server creates an internal Docker network with no route out, a
  proxy sidecar (the only container with a way out, serving only that network) and the browser
  container on the internal network, and removes all three when the session ends. Both containers
  have no host mounts, every capability dropped, no new privileges, a read-only root file system, an
  unprivileged user, memory, CPU and process limits and no log. Chromium's own sandbox runs, with
  Playwright's seccomp profile and CAP_SYS_CHROOT in the bounding set only.
- The sidecar's proxy refuses `*.ts.net` and other local names, tailnet (100.64.0.0/10), private,
  loopback, link-local, reserved and IPv6 local addresses, and the server's own addresses, also when
  a public name resolves to one of them, and connects only to the addresses it checked. SECURITY.md
  lists what is and is not blocked.
- `file://` navigation is blocked. The MCP stream is filtered with an allowlist of the tools the
  agent is told about (Playwright MCP's `browser_run_code_unsafe`, `browser_file_upload` and
  `browser_drop` are also denylisted), and batches and non-object messages are dropped. The
  launcher re-checks every docker command of its plan before running it.
- At most 3 Server browser runs have a browser at once, checked for the ticket and on every session
  open, failing closed when Docker cannot be asked; the button says why when the limit is reached.
  Leftover containers and networks of this plugin instance (a killed launcher, a daemon restart) are
  removed when the plugin starts and every 10 minutes once 2 minutes old, a run's earlier ones when
  its session reopens, and all of a run's when it is closed or archived. Resources of another daemon
  or without the instance label are never touched. Each container stops after 2 hours idle and 12 hours in
  total; the agent then reports the step it reached.
- The image (`browser-prompt-server-browser:pw1.65.1-mcp0.0.84-<hash>`, never `latest`) is built
  locally from `server-browser/` (from 0.21.1 only after Download and build in the settings): Playwright 1.65.1 base image pinned by digest, and
  `@playwright/mcp` 0.0.84 on the same Playwright 1.65.1 from a lock file. Settings › Server browser
  shows ready, building, failed or Docker missing, with a Build button; `npm run server-browser:image`
  builds it by hand. Until it is ready the button explains why and starts nothing. The release
  checklist in SECURITY.md and the README bumps the image on every release.
- The browser's MCP server is added only to Server browser runs a card started: the plugin's run
  labels plus `browser-prompt-browser: server`, with a one-time ticket on the run's first session
  and its run record (marker `browser:server`) after that. Other agents get nothing.
- Server browser runs get their own preamble: only the `mcp__server-browser__browser_*` tools, never
  the Paseo browser tools, shell or files, with the same rules for risky actions, questions to the
  chat, step lines and the report; rule 3 there stops at any secret instead of asking you to type it.
  Screenshots after each step use Playwright's `browser_take_screenshot` and show on the card; there
  is no tab cleanup.
- **Usual way to start** offers Server browser on desktop and on iOS and Android. The settings
  version stays 18 (no migration needed).
- **Rollback:** an older version of the plugin cannot read settings whose usual way is "Server
  browser". Before you go back to 0.20.x, set **Usual way to start** (desktop and iOS/Android) to
  another way; otherwise the older version shows the settings as invalid until you reset them.
  Remove the image with `docker image rm browser-prompt-server-browser:<tag>`.
- The card's permission box shows Playwright's element, target and option fields, and masks keys
  typed with `browser_press_key` like `browser_keypress`.

## 0.20.5 (unreleased)

- Fixed: the card no longer offers an Allow button whose text it cannot show exactly. A long
  "Always allow …" rule cut at 80 characters (200 for plan actions), a label changed for display
  (invisible characters, look-alike letters, extra spaces or line breaks), or an action with its own
  id but no label is left out. When no Allow is left, the card offers only Deny and Open run.
- Fixed: extra details Paseo attaches to a permission request now count. A detail the card does
  not show, or one that differs from what the card shows, means Deny only. A shell command's
  working directory is shown as Directory, so those requests keep Allow.
- Right before sending an answer, the card reads the run again and sends it only when the request
  still looks exactly as shown and the pressed button is still offered. Otherwise nothing is sent
  and the card shows the request as it is now.
- Fixed: a plan's "Implement" could also approve prompts the plan asks to allow (`allowedPrompts`)
  without showing them. They are now shown, one per line, and anything else in a plan request the
  card does not show (other fields, or a plan text that differs from the one shown) means Deny only.
  Plans as Claude and Codex send them today keep Allow.
- Fixed: more hidden characters count as changed text, among them the invisible "tag" characters
  that can smuggle text, more variation selectors, the Braille blank and unusual spaces and line
  separators. A command or button with them gets Deny only.
- Allow and Confirm allow stay disabled until you have tapped Show on every piece of masked typed
  text.
- The card shows the exact tool name (the friendly name stays the title), so a look-alike tool from
  another server cannot pass for Paseo's. A cut or changed tool name, or a request part that is not
  an object, means Deny only.
- A question the card cannot show exactly (more than 4 questions or 8 options, or text cut or
  changed for display) offers only Open run. Otherwise the answer sends the option labels exactly as
  the agent wrote them.
- Files to upload are shown one per line, so a file name with a comma cannot look like two files.
- Fixed: two identical lines on the card (for example the same allowed prompt twice) no longer
  share a key, so both show.
- Known limits now in the docs: the rule list behind an "Always allow" button is not shown beyond
  the button's text, and look-alike letters from other alphabets pass unchanged.

## 0.20.4 (unreleased)

- The Paseo browser agent is told what to do when `browser_list_tabs` fails or times out: not
  retry it or ask the owner, but go on with `browser_new_tab` (asking the owner only when that
  fails too) and mention the failure in its report. Closing tabs at the end then counts only the
  tabs it opened itself. The Chrome tab path is unchanged.

## 0.20.3 (unreleased)

- Fixed: a copy of a block that started an earlier run now follows a newer run of the same steps
  started from another copy, so pressing Run on it while that run goes no longer starts a second
  one. A card's own new run shows only until its record is saved.
- Fixed: a run is recorded on its card as soon as the agent exists, before its permission mode is
  checked. A failed mode read no longer shows "Could not start" for an agent that is running
  without a record (no mode guard, no report back, Run open for a duplicate); the read is retried,
  and a mode that cannot be read counts as unverified, which the server's guard checks again at
  every turn and permission request.
- Fixed: a run whose card record drops out (a sixth run of the card, past 200 in total, or Clear on
  **Agent links on cards**) keeps its mode guard and report back while the daemon runs, once the
  server saw the record. Clear now asks for a second press (**Clear anyway**), since runs may still
  be going.
- Fixed: a run lock granted after the card stopped waiting (5 s) is handed back at once instead of
  blocking every start of that block for 3 minutes; handing a lock back is tried once more on
  failure.
- The ChatGPT and Claude desktop launcher is set up again when a button needs it after it was off
  (no Tailscale yet, port in use), at most every 5 s, doubling to every 5 minutes, without a setting
  change or daemon restart.
- Fixed: **Update now** pressed while a check runs installs after that check instead of returning
  that check's result and installing nothing.
- Fixed: a dropped (stale) question gives back exactly its own slot, also when a later question of
  the run was counted while it waited.
- Fixed: a timeline read started when the live stream was replaced or restored is cancelled with
  the stream and dropped when the card follows another run, so an old run's steps and screenshots
  never land on a new run.
- Fixed: recording a run retries against the newest settings any card rendered, also when the
  starting card unmounted meanwhile (it reused that card's stale revision); done marks too.
- The launch confirmation names the modes the provider may move between (Oh My Pi: it must stay in
  "ask"), instead of always "Auto, Always Ask and Plan".
- Docs: the Claude desktop button uses the launcher too; the card hides the Chrome tab button
  without a Claude provider and the Desktop buttons on phones; the Claude in Chrome provider
  default; agent link limits; the `runs` record markers; the settings order; Close tabs covers
  `tabs_close_mcp`; the state directory honors `$XDG_STATE_HOME` and holds `archived-runs.json`;
  stale questions; misplaced doc comments moved to their code.

## 0.20.2 (unreleased)

- ChatGPT Web no longer prefills the URL when the steps hold a Stripe (`sk_live_`, `rk_live_`,
  `sk_test_`), GitLab (`glpat-`), Google (`AIza…`) or Twilio (`SK…`) key, a run of 32 or more hex
  characters, a URL with a user and password, an AWS secret access key, a `Bearer` token, or a value
  after `password:`, `secret=`, `token:`, `api key:`, `pwd:`, `passcode:`, a JSON key such as
  `"token":`, or a name such as `authToken`, `access_token` or `private_key`. Names such as
  `Secret: DEPLOY_TOKEN`, placeholders and ordinary step text still prefill. A prompt too long for
  the URL is no longer scanned, and every check runs in linear time on long input.
- Links in agent messages with a control character (U+0000 to U+001F, U+007F) are no longer opened.
- The mode guard skips an agent without browser run labels for 60 seconds instead of reading it on
  every turn and permission request; recorded runs are still checked every time.
- **Mark done** and **Undo done** retry a save that lost a race against newer settings; when that
  keeps failing, the card says so and shows the saved state again instead of a mark that was never
  stored.
- With **Collapse repeated blocks that are done** off, a card reads the chat only while a run of its
  steps is going (so a copy still does not start a second run), not for every card.
- OVERVIEW.md matches 0.20 (the Claude ways, the usual-way options, Close tabs, Archive and the
  Claude in Chrome provider settings); the plugin description names the Claude ways; `files` no
  longer lists files that do not exist.

## 0.20.1 (unreleased)

- Fixed: a run whose question waited for a busy chat no longer loses its report. When the owner
  answered the run directly and it finished, that turn was taken for a duplicate, so the report was
  never sent and the run was not archived (fixed for turns that carry a turn or message id, as Paseo
  sends them). A question the run has moved past is now dropped: the chat does not get it, it does
  not count against the run's questions, and the finished run gets no redirect notice that would
  start a new turn. That includes a run already busy with a new turn the owner started (or waiting
  on a permission in it) when the chat frees up or the wait times out, so neither the chat's answer
  nor a redirect notice steers into the owner's turn.
- Fixed: running a card again keeps the earlier run's record (up to 5 per card), so a run that is
  still going stays under the mode check, can still ask the chat and still reports back. Before,
  the newer run replaced it, and the earlier run was neither checked nor heard from again. Each run
  takes a place in the host's 200 remembered agent links.

## 0.20.0 (unreleased)

- New order: **Paseo** (Paseo browser) first, then **ChatGPT** (Desktop, Web), then **Claude**
  (Desktop, Chrome tab), each with its mark. Copy and Mark done have their text again.
- New: Claude › **Desktop** opens the Claude desktop app with the steps prefilled through its
  documented `claude://claude.ai/new?q=` link, via the same launcher page as ChatGPT Desktop. The
  prompt asks Claude to use Claude in Chrome; you press send.
- Removed: the ChatGPT **Extension** button. A usual way stored as "extension" becomes ChatGPT
  Desktop. **Chrome** is now **Chrome tab**.

## 0.19.5 (unreleased)

- ChatGPT **Desktop** and **Web** ask for ChatGPT's own computer use (`@Computer`) again, not the
  Chrome extension (since 0.16.1 their prompt started with `@Chrome`). Only the **Extension** button
  speaks to the ChatGPT Chrome extension.

## 0.19.4 (unreleased)

- New README tour (GIF, MP4 and the X cut) of the current card, recorded with
  `scripts/demo/record.sh` in the isolated demo daemon: 57 s, GIF 4.3 MB.

## 0.19.3 (unreleased)

- New README screenshots of the current card (grouped buttons with the ChatGPT and Claude marks, the
  gear) and settings, from `scripts/demo/record.sh --stills`. The demo scripts find the card by its
  ChatGPT group and the provider field by its exact name. The tour GIF and video are still from 0.10.

## 0.19.2 (unreleased)

- Fix (registry review): the launch confirmation could describe another run than the one it starts.
  With Oh My Pi in ask mode as Provider and a Claude provider for Chrome, pressing Chrome said "asks
  before every new tool" while the run started in Claude Auto mode. The press now resolves the launch
  once, including the automatically chosen `claude-chrome`; the confirmation names that provider and
  model and says who approves actions in its mode, and Start uses exactly that config.
- Only the latest press of an agent button counts, and those buttons wait while the launch resolves.
- The confirmation says a run starts in its mode and may move between Auto, Always Ask and Plan.

## 0.19.1 (unreleased)

- The button groups show their name next to the mark: "ChatGPT", and "Claude" (or "Paseo agent" for
  another provider). The marks are in their brand colors.

## 0.19.0 (unreleased)

- The card's buttons are grouped: ChatGPT (its mark, then **Desktop**, **Web** and **Extension**) and
  the Paseo agent (the Claude mark when it runs Claude, then **Paseo browser** and **Chrome**), with
  icon buttons for copy and done. The groups sit side by side when there is room and wrap otherwise.
  The marks are the Paseo app's own provider icons.

## 0.18.1 (unreleased)

- Docs only. README, OVERVIEW and SECURITY describe the current card: a button per way to run, the
  usual way highlighted, the gear, the ChatGPT extension, Claude in Chrome and its provider. The
  README's screenshots are still from 0.10 and say so.

## 0.18.0 (unreleased)

- New button, **ChatGPT extension**: copies the steps with a header for the ChatGPT Chrome extension
  and says to open its side panel, paste and send. Nothing outside the extension can open its panel or
  hand it a prompt. Desktop only; also a choice for **Usual way to start**.

## 0.17.3 (unreleased)

- Claude in Chrome uses the provider `claude-chrome` by itself when the daemon has it and **Claude in
  Chrome provider** is empty, so the setting is only needed for another name. Tested from a terminal
  on paseo-box: with the owner's own Claude login the extension opened a tab in Chrome.

## 0.17.2 (unreleased)

- **Usual way to start** also offers Paseo browser and Claude in Chrome, so either can be the highlighted
  button. The Command Center can only open ChatGPT, so with one of these it opens the ChatGPT app (on
  iOS and Android it copies).

## 0.17.1 (unreleased)

- A settings icon on the card opens the plugin's settings page.

## 0.17.0 (unreleased)

- New setting, **Claude in Chrome provider**: the Paseo provider for the Claude in Chrome button. The
  extension only connects when the agent uses its Claude account, and a host can run agents on another
  one. Add a provider for the extension's account to the daemon's `config.json` and name it here.
  Empty keeps the Provider setting.

## 0.16.1 (unreleased)

- The prompt for ChatGPT now starts with `@Chrome` and asks for the ChatGPT extension in Chrome, not
  computer use. You still press send: ChatGPT's links fill in a prompt and never send it, and the
  extension cannot be started from outside.

## 0.16.0 (unreleased)

- The card offers every way to run a prompt, so you choose per prompt: **ChatGPT app**, **ChatGPT
  web**, **Paseo browser**, **Claude in Chrome**, **Copy** and **Mark done**. The usual way is
  highlighted (the start mode settings, now "Usual way to start"). There is no ChatGPT app button on
  iOS and Android, and no Claude in Chrome button with a provider other than Claude.
- The **Browser** setting from 0.15.0 is gone; a stored value is dropped. The run's status line says
  which browser it uses.

## 0.15.2 (unreleased)

- The steps show once, on the card. The raw `browser-prompt` block no longer stays in the message
  above it. While a block is still being written it shows as plain text, then becomes the card.

## 0.15.1 (unreleased)

- Fix: 0.14.0 and 0.15.0 could not be installed. The RPC added for archived runs had a name with
  capitals, which Paseo refuses (`Invalid plugin RPC method`), so the update stopped and the older
  version kept running. It is now `run.archived`, and a test checks every RPC name against the SDK.

## 0.15.0 (unreleased)

- New setting, **Browser**, under Run with Paseo agent: Paseo browser (the default) or Claude in
  Chrome. With Claude in Chrome the run starts with the CLI's `--chrome` flag and works in your real
  Chrome with every account you are signed in to. It follows the Permission mode setting, so Auto mode
  is its default too: a model classifier approves browser actions and the extension skips its own
  check per site. Always Ask stays available.
- A run in Chrome gets its own rules: only the extension's tools, only the sites in the steps, its
  own tab, and a report quoting the error when no browser is connected. It takes no screenshots, so
  the card shows none. Tabs close after success with the extension's own tool.
- Text a permission request would type through `form_input` or `computer` is masked on the card, like
  `browser_fill`.
- It needs a Claude provider, Chrome open, and the extension signed in to the same Claude account and
  organization as the agent. Not tried yet from a card in the running app.

## 0.14.0 (unreleased)

- New setting, **Archive the agent after a successful run** (off by default). A run started with it
  on ends a fully successful report with a fixed last line. The plugin then archives the agent, once
  the chat got the report or notice, or right away when Report back is off. A run that fails, stops,
  asks a question or leaves something for you stays open, and so does one whose report could not be
  sent or that got a follow-up turn.
- The line is left out of the report to the chat. The card keeps showing an archived run as done (the
  daemon keeps the ids in `archived-runs.json`); its screenshots, time and tokens show until the card
  reloads, because reading an archived agent would load it again.

## 0.13.2 (unreleased)

- The toast after starting a run is shorter and goes away sooner: "Paseo agent started." for 3
  seconds instead of 5. The card already shows the run's status, and on narrow screens its note that
  the desktop app must be open, so the toast no longer repeats them. Paseo's toast API has no close
  button, so the toast has no X.

## 0.13.1 (unreleased)

- Fix: a stopped run could turn up as done, because the plugin woke it. Reading a closed agent's
  timeline makes the Paseo daemon load it again, so it goes from closed to idle. The card now skips
  the read when a run goes from running to closed during the session (the settle read had no check)
  and when the run is not in the app's agent cache yet, which covers closed runs while the app
  starts and archived runs: every card read first asks for the run's status with `refresh()`, which
  loads nothing, and reads only when the run is neither closed nor archived. A run that closes
  between that check and the read is still woken, and so is an unloaded run stored as idle, which
  a daemon that was killed leaves behind. Both come from reading the 0.14.0 daemon source, not from
  a live test.
- Report back does the same: a completed or failed turn of a run that is closed or archived by then
  is not read. Where a report would have gone, the chat gets a short notice instead, from the
  outcome in the turn-ended event: "It was closed or archived, so its report was not read." The
  error text of a failed run goes only to a chat that may get a report. The run is claimed, so a
  later turn does not report again. Canceled turns stay unreported.
- A question whose run closed in the meantime, for example during the wait for a busy chat, is not
  forwarded and the run is not told: the send would have loaded it and started a turn. The question
  stays in the run's own chat. If the run's status cannot be read, the notice goes out as before.
- A card that skipped its read for a closed run reads once when something else, such as the owner
  opening the agent, loads the run again.

## 0.13.0 (unreleased)

- The card shows one small line for a "Run with Paseo agent" run under the step progress: the time
  since the run started (including time it waited for the owner) and the last turn's tokens, e.g.
  "Running · 2m 14s" or "Took 3m 02s · last turn: 36 in · 701k cached · 4.6k out". While the run
  starts or runs its icon spins (still with reduced motion) and the time counts up once a second in
  that line only, corrected for a client clock ahead of or behind the daemon's; once it ended the
  line shows the total. Start and end come from the run agent (`createdAt` and the latest timeline
  entry), so they survive a reload; an ended run whose end is unknown (a stopped run, a failed
  read) shows just its state, without a time. Tokens are the daemon's `lastUsage` from the
  timeline read the card already does, shown as reported (input, cached input when non-zero,
  output; never added up); they appear when a turn completes, are cleared while a follow-up turn
  runs, and are missing for runs from before a daemon restart. No cost is shown, no new setting.

## 0.12.0 (unreleased)

- The server hooks (report back, questions, the mode guard) register through `addLifecycleHook`
  (`server/hooks.ts`): `server.addHook` with the new names (`agent.turn.after`, `agent.turn.before`,
  `agent.permission.before`) when the daemon has it, else the deprecated `server.on` names, which
  Paseo removes after 2027-04-30. Daemons up to 0.14.0 have only `on`. Behaviour is
  unchanged: the handlers return at once, report back runs in the background, and unloading the
  plugin removes the hooks. The demo stand-in model does the same.
- The `@getpaseo/plugin` devDependency is now 0.14.0. It only provides types for development; the
  runtime floor stays Paseo 0.11.4 (`requirements.paseo` `>=0.11.4`), since every SDK export the
  plugin uses at runtime exists in 0.11.4 and `addHook` is detected, not required.

## 0.11.0 (unreleased)

- New setting **Close tabs after a successful run** (on by default, also for existing settings;
  settings schema v13). When every numbered step succeeded with no failed, skipped or blocked step
  and nothing left for the owner, the agent closes the browser tabs it opened itself with
  `browser_new_tab`, as its very last action after the last step (and its screenshot) and before
  its report, and names their hosts in the report. Tabs that were open when the run started (it
  lists them first, refining rule 2) stay open, also when the run used them, as do tabs a step says
  to leave open and tabs it cannot tell it opened; any run that falls short leaves every tab open so
  the owner can see where it stopped. Like the other rules this is an instruction in the agent's
  prompt, not enforced: it depends on the provider and model, which may close the wrong tab or none. Closing is not a step: no step marker, no screenshot, so step
  progress and thumbnails are unchanged. Off: the prompt has no close rule, as before.

## 0.10.3 (unreleased)

- Docs: README, OVERVIEW and SECURITY say plainly that the browser-only rule and the secret rules
  are instructions in the agent's prompt, not a tool sandbox, so how well they hold depends on the
  selected provider and model; the permission mode and the mode guard are what the plugin enforces.
- Fix: without "Confirm before starting", two copies of the same block pressed within the second
  before the run record arrives could both start a run. The daemon now keeps an in-flight lock per
  chat and block: only the first press starts a run, a second copy shows that run (or says it is
  starting). A failed start frees the lock at once; a start that never reports back frees it after
  3 minutes, and a started run is named in it for 10 seconds, unless that run has already ended
  (Run again then starts a new one). If the daemon does not answer within 5 seconds, the card
  starts without the lock and logs why.
- Auto-update re-reads the consent and the install's remote right before it installs, so turning
  auto-update off (or the install moving to another repository) while a check runs installs
  nothing. Update now is unchanged.
- `.coderabbit.yaml` for CodeRabbit reviews (chill profile, no PR description summary, lockfile,
  demo scripts and docs media skipped).

## 0.10.2 (unreleased)

- Docs only. README, OVERVIEW and SECURITY describe 0.10.1 as it is: a complete Settings section in
  the order of the settings screen, auto-update off until you consent for the named repository
  (Check now, Update now), repeated blocks as full cards ("Also shown earlier in this chat") with
  done copies collapsed behind Show, the answer-on-card details, and no stale version notes.
- New screenshots: `repeat-done.png` (a done copy opened with Show above a collapsed one),
  `settings-general.png` (with Collapse repeated blocks that are done) and `settings-updates.png`
  (the consent text with Enable auto-update and Not now); `asking.png`, `done.png`,
  `settings-run.png` and `settings-agent.png` re-captured.
- `scripts/demo/record.sh --stills`: `DEMO_PLUGIN_GIT` / `DEMO_PLUGIN_REF` install the plugin over
  Git so the Updates screenshot shows a real Git install, and a second demo chat asks for the same
  steps three times for the repeat screenshot.

## 0.10.1 (unreleased)

- Repeated blocks are full cards again: a later copy of a block that is not done has all its
  buttons and a note, "Also shown earlier in this chat", and shares the first's done mark and run.
  A copy of a done block collapses to "✓ Already done · Show"; Show opens it in place, with Undo
  done. The one-line "↑ Same step as above", the scroll to the first card and its toast are gone
  (scrolling failed in long chats).
- Copies share the newest run of their content in the chat (run records now carry the content key);
  a copy can start a run only while that run is not going, so no duplicate runs.
- The setting is now "Collapse repeated blocks that are done" (same stored value, on by default);
  off shows every copy as a plain full card.

## 0.10.0 (unreleased)

- Self-update needs explicit consent. Auto-update is off by default; the settings screen names the
  Git repository the plugin was installed from and says that newer plugin code from it will be
  downloaded and installed automatically, with **Enable auto-update** and **Not now**. Consent is
  stored with that remote and is void when the install's remote changes. Without consent nothing is
  checked or installed automatically (also on a card's first render, and when settings cannot be
  read); **Check now** only reads the remote, and the new **Update now** installs the commit it names
  only when pressed. Update settings version 2: an `autoUpdate` stored before 0.10.0 (on by default
  then) is turned off and asks again.

## 0.9.1 (unreleased)

- Fix: after the first card started a run, its repeats turned back into full cards (identical blocks
  share a run key). The run record now names the block it was started from, and only that block
  counts the run as its own; records without the name belong to the first card.
- Blocks match only when their key, normalized length and a second, independent hash all match.
- A failed whole-chat read is retried after 2, 8 and 30 seconds instead of leaving every card full
  for the session.
- Less jumping while the chat is read: a block that repeats an earlier block of the same message
  shows as a repeat at once (also for providers without message ids).
- Flash listeners no longer leave empty entries behind.

## 0.9.0 (unreleased)

- Merge repeated blocks (new setting, on by default): a block with the same title and steps as an
  earlier one in the same chat (NFKC, whitespace, line endings, blank lines and step-number spacing
  ignored) shows as one line, "↑ Same step as above", or "✓ Already done" once the first is done.
  Pressing it scrolls to the first card in the web and desktop app (and flashes it), or says to
  scroll up. Repeats have no buttons and never start a run. Which block is first comes from the
  chat's timeline (one read per chat per app session, plus tail reads for new messages), placed by
  message id, so a virtualized list that renders newer cards first does not change the answer.
- Done marks are per block content in a chat (`<agentId>:<key>`); old marks still count and move to
  the new form when their card renders. Settings schema v12.
- Fix: two messages with browser-prompt blocks no longer show the later message's cards in both.
  Card and segment ids now name their message.

## 0.8.1 (unreleased)

- Fix: "Paseo agent needs you" and the answer box now appear on Paseo 0.14. Paseo does not set a
  live agent's `attentionReason` for a pending permission, so the card watches the run's stream for
  `permission_requested` / `permission_resolved` and reads `pendingPermissions` from the run's
  snapshot when it opens a running run, on those events and after an answer.
- Thumbnails fill their tiles: each is a 16:10 window onto the host's fixed 320 px image box
  (`thumbnailFrame`), instead of a small picture centered in a tall empty tile; unclipped when the
  host's box measures differently. Larger tiles: up to 260 px in a row, 180 px in the scroll strip,
  320 px alone.
- browser_keypress text that is more than one key name (typed characters, not Enter or Control+A)
  is masked like typed values.
- README: "How it works" with screenshots of each stage (`docs/screenshots/`); the listing's
  `media` adds three of them after the GIF.
- The tour is re-recorded with the new features: thumbnails per step, a question and a permission
  answered on the card. New X cut `docs/assets/browser-prompt-tour-x.mp4` (1280×720, H.264 High;
  not in the package).
- `scripts/demo`: `record.sh --stills` captures the README screenshots; the stand-in run shows
  stand-in page screenshots (example.com and iana.org rendered by the recorder's own Chromium,
  stored as demo-daemon attachments) and asks the owner a question and a permission. The scenario
  follows example.com as it is today (step 3 opens its "Learn more" link; the agent asks the chat
  before following it to iana.org).

## 0.8.0 (unreleased)

- Answer on the card: when the run waits for the owner (AskUserQuestion or a permission request),
  the card shows the question and its options, or the permission with what it would do (tool,
  command, URL, element, masked typed value, files, plan text), in a warning-bordered box and sends
  the owner's choice with Paseo's `respondToPermission` after Send or Confirm allow. Allow is offered
  only when every input field is shown in full and unaltered; buttons appear only for this card's
  verified run. Free-text answers open
  the run. Only the owner's click answers; nothing is forwarded to the chat.
- `thumbnailLayout` ignores non-finite widths and counts.
- The card's "Paseo agent needs you" status is shown in the theme's warning color.

## 0.7.0 (unreleased)

- One screenshot thumbnail per step on the card, with "Step N" above it and the latest highlighted
  with an accent border. Each screenshot belongs to the step marker before it; the last one per
  step is kept (path strings only, at most 20 steps). The layout follows the card's width: a row
  when all fit, a horizontal scroll strip when some do, the latest alone on very narrow screens.
- New setting **Thumbnails**: All steps (default) or Latest only. Settings schema v11.

## 0.6.6 (unreleased)

- The README tour GIF is the listing's interface image: `media` in `paseo-plugin.json` and in the
  npm package `files` (the MP4 stays out of the package).
- `scripts/demo/record.sh`: copies only committed files into the demo daemon, uses a private work
  directory (mode 700) and runs the recorder as your user instead of opening the directory to
  everyone, pins the Paseo image to the recorded release (`PASEO_VERSION`, default 0.14.0), and
  installs the recorder's dependencies from a lockfile with `npm ci`.

## 0.6.5 (unreleased)

- README tour: `docs/assets/browser-prompt-tour.gif` (linking to the `.mp4`) with captions, recorded
  in the real Paseo web UI against an isolated, throwaway Paseo daemon in Docker. The agents' replies
  are scripted stand-ins from a demo-only provider plugin; `scripts/demo/record.sh` re-records it.

## 0.6.4 (unreleased)

- Paseo cannot capture a browser tab the desktop app is not showing ("The tab has not painted
  yet"), and no plugin API can show the run's tab. Rule 10 now tells the agent to try one
  screenshot and, on that error, take no more for the run (no retry, no question to the owner)
  and note it in its next step line. The card shows a hint that screenshots need the run's browser
  tab visible in the Paseo app.

## 0.6.3 (unreleased)

- Chat-bound text (reports, questions, error text and titles) defuses every `![` left after image
  stripping into `!\[`, so nothing can render as an image there, even with deeply nested alt text
  and a remote URL. Image stripping now also removes images whose alt text holds one level of
  `[...]`. Both stay linear (tested with 100k-character adversarial input).

## 0.6.2 (unreleased)

- Image stripping for chat text and the screenshot checks are linear in their input: alt text no
  longer spans `[`, `<img` tags stop at `<`, attachment paths only match at the start of a token,
  stripping input is cut at 20,000 characters (chat text is cut to 4,000 or 1,500 afterwards) and
  image-message checks skip anything over 4,096 characters. Adversarial input such as 100k
  characters of `![` took seconds before and now takes milliseconds on every path (tested).

## 0.6.1 (unreleased)

Security fixes for the 0.6.0 live screenshot (0.6.0 accepted any http(s) or absolute image source):

- The thumbnail only uses Paseo's own attachment file (`file://` or absolute path, `<sha256>.<image
  ext>` inside `paseo-attachments[-suffix]`), from the first message after the screenshot call when
  it is a lone image; remote URLs are never loaded.
- Reports, questions and error text to the chat are text only: image messages are skipped, and
  inline and reference Markdown images, `<img>` tags, `file://` URIs and attachment paths are
  removed. The final report no longer includes a screenshot path.

## 0.6.0 (unreleased)

- Live screenshot on the card (setting **Show live screenshot**, on by default): the agent takes a
  viewport screenshot after each numbered step (never of pages showing secrets), and the card shows
  the latest one as a thumbnail under the progress bar that opens the run when pressed. Uses the
  host Markdown component, so it needs a Paseo 0.13+ app; older apps show no thumbnail.
- Settings schema v10.

## 0.5.1 (unreleased)

- The card's done button reads **Mark done** instead of "Done ✓", so it no longer shows two
  checkmarks next to its Check icon. **Undo done** is unchanged.

## 0.5.0 (unreleased)

- Step progress on the card (setting **Show step progress**, on by default): the agent writes
  `[browser-prompt step N/M] …` before each numbered step, and the card shows "Step N of M · …" with
  a progress bar (done = full bar ✓; failed, needs you and waiting for the chat keep the last step).
  Markers are read from the run's timeline without polling: one read when the card shows the run,
  the live stream only while the agent is running, and one read when it settles.
- The card shows "Waiting for the chat's answer" for an idle run whose latest turn is a question,
  instead of done.
- Question detection ignores leading step marker lines; a final message starting with a marker is
  still the report.
- Settings schema v9.

## 0.4.0 (unreleased)

- Background start: new setting **Open the agent when started** (off by default). The agent works
  in the background and the card shows its status and an Open link.
- **Talk to the chat** (on by default): the browser agent can ask the chat that showed the card
  about the task by ending its turn with a `[browser-prompt question]` message. The plugin forwards
  it, escaped and framed as untrusted text, through the report-back delivery; the chat answers with
  the Paseo send_agent_prompt tool. Question turns are never taken as the final report.
- **Max questions to the chat per run** (default 10, 0 to 50, 0 works like off). After the limit,
  with talking off, or when the chat is not available, the agent is told to ask the owner, at most
  twice per run; a later question turn is handled as the run's report, so a run cannot loop.
- The fixed preamble now states the hard rule: secrets and confirmations of destructive, security,
  billing, merge or publish actions are always asked of the owner and never accepted from the chat.
  Rules renumbered: page differs is rule 4, final report rule 6, Auto mode rule 7, chat rule 8.
- Settings schema v8 with the three new settings; a malformed stored question cap is clamped.
- Removed the mock screenshots (`docs/screenshots/`) and their references in `paseo-plugin.json`
  (`media`), the README and the npm package files. They were not captures of the real app; real
  screenshots will be added once they can be taken from a running Paseo app.

## 0.3.2 (unreleased)

- Mode guard: only agents a card recorded in the host `runs` setting are checked and stopped, the
  same check report back uses. An agent that only carries the plugin's labels is never archived.
- The settings screen never stores a refused permission mode (Save stays disabled, and the save
  handler checks again).
- Documentation fixes for the 0.3.1 default.

## 0.3.1 (unreleased)

- Claude **Auto mode** is now the default for Run with Paseo agent. Always Ask (`default`) and Plan
  stay selectable; bypass, accept-edits and similar modes are still refused and fall back to the
  default mode. Settings schema v7 moves a stored Always Ask (or empty) mode to Auto mode once; a
  later choice of Always Ask sticks.
- Mode guard: drift between Auto, Always Ask and Plan is no longer acted on; only runs in a refused
  mode are stopped (archived). The `browser-prompt-mode` label is no longer written or read.
- The Auto mode note in settings is neutral; the launch confirmation still mentions Auto mode.
- Report back is unchanged: a source chat in Auto mode gets only the status-only notice.

## 0.3.0 (unreleased)

- Run with Paseo agent can use Claude **Auto mode** (`auto`, a model classifier reviews permission
  prompts) as an explicit opt-in. The default stayed Always Ask (superseded in 0.3.1, where Auto
  mode became the default); bypass and accept-edits modes are still refused. Settings show a warning for Auto mode, the confirmation names it, and the safety
  preamble gets an extra rule: an approved tool call is not the owner's approval, so the agent must
  ask with AskUserQuestion before secrets, destructive actions, merges, payments and security changes.
- Mode guard: the card checks the mode a new run actually uses, and the server re-checks on every
  turn start and permission request. A run outside the allowed modes is stopped (archived) and the
  card shows an error; the plugin SDK has no way to set the mode back.
- Report back: a source chat in Auto mode still gets only the status-only notice.
- New label `browser-prompt-mode` on runs.

## 0.2.0 (unreleased)

- Report back to chat: when a browser agent started from a card finishes or fails, the agent whose
  chat showed the card is told. New setting **Report back to chat**: Auto (default) forwards the
  report only to chats in an ask-first mode and a status-only notice to others; Always forwards it
  to any chat; Off sends nothing.
- Reports are escaped (NFKC, invisible characters removed, every `<` and `>` escaped), fenced and
  framed as untrusted output, capped at 4,000 characters.
- Once per run, persisted across plugin reloads; only runs a card recorded, in the same workspace;
  never to another browser run.
- A busy chat is never interrupted on purpose: deliveries to one chat are serialized and wait until
  it is idle with no pending question or permission, for up to two hours.
- Browser agents carry `browser-prompt-source` and `browser-prompt-card` labels; card run records
  note when the most-recent-workspace fallback was used.
- Settings schema v6: `reportBack` is `auto | full | off` (a v5 boolean migrates to `auto` / `off`).
- Card status labels: running…, needs you (question or permission), done ✓, failed.

## 0.1.0 (unreleased)

First public release.

- Cards for `browser-prompt` blocks with Start in ChatGPT, Copy, Done and Run with Paseo agent.
- ChatGPT desktop app launcher bound only to the host's own Tailscale address or 127.0.0.1;
  one-time ids, prompt never in the launcher URL or logs.
- Run with Paseo agent: ask-first permission modes only (per-provider allow-list), fixed safety
  preamble always included.
- Self-update on use for Git installs: `https://` remotes only, fast-forward only on the tracked
  branch.
- MIT license, security policy, listing overview and screenshots; dependencies pinned and locked.
