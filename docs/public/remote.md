---
title: Set up remote approvals with Tailscale, a tunnel and device pairing
description: Connect your phone or another computer to handup with Tailscale, a Cloudflare tunnel or a relay, plus scoped device pairing. Configure remote access and notifications.
sidebar:
  label: Remote access
---
# Remote access

Approve requests from a phone or another computer. Remote access is off by
default: the daemon listens only on its unix socket (none on Windows) and
`127.0.0.1`.

For agent-specific remote approval workflows, see the product guides for [Claude Code](https://gethandup.dev/agents/claude-code) and [Codex](https://gethandup.dev/agents/codex).

| `remote.mode` | Use it for | How it works |
| --- | --- | --- |
| `off` | default | Unix socket plus the authenticated loopback API only |
| `tailscale` | **recommended** | Binds the tailnet IP (`tailscale ip -4`). Only your tailnet can connect, and each device still needs a paired token |
| `tunnel` | when Tailscale isn't an option | Serves plaintext on `127.0.0.1` only; a tunnel you run or a Cloudflare quick tunnel adds HTTPS and the public URL. Reachable from the internet, so it shows a warning |
| `direct` | **not recommended** | Reaches handup from the internet over TLS. `handup remote direct` sets it up for you: it opens ports on your router and gets a free Let's Encrypt certificate for `https://<your public IP>`, or for this computer's IPv6 address when your provider shares its IPv4 address. Or bind a LAN/public IP yourself. Needs `remote.direct.accept_risk: true` |

Phones that are not on your tailnet can use a self-hosted
[end-to-end encrypted relay](relay.md) instead (`remote.relay.url`, `handup
pair --relay`). The relay works with any `remote.mode`, including `off`, but
only the Android app pairs through it. To use a browser instead, see
[Use handup in a browser](web.md).

A remote listener accepts paired device tokens and named
[submit tokens](integrations/tokens.md). The loopback bearer token in
`$XDG_STATE_HOME/handup/token` never works on it. Device tokens view or decide
but cannot create requests or upload; submit tokens create, upload and read only
their own requests. Rules, the audit log, pairing, and device and token
management stay local-only.

## Tailscale (recommended)

[Tailscale](https://tailscale.com) puts your computer and phone on a private
network that only your devices can join, and it works from anywhere: home
Wi-Fi, mobile data, a café. The free Personal plan is enough. You don't need
to open ports, set up a router or learn any networking.

First-time setup takes about five minutes:

1. **Computer:** install Tailscale from
   [tailscale.com/download](https://tailscale.com/download) and sign in. On
   Linux, run `sudo tailscale up` and open the link it prints.
2. **Phone:** install the Tailscale app (Play Store or App Store) and sign in
   with the **same account**. Leave it connected.
3. **Check:** `tailscale status` on the computer lists both devices.
4. **Turn on remote access:**

   ```sh
   handup remote tailscale
   ```

   handup checks Tailscale, sets `remote.mode: tailscale`, restarts the daemon
   if needed, and prints the URL and the next step. On Linux and macOS it uses
   the user service when that service owns the running daemon; otherwise it
   stops the daemon and starts it again. If already enabled in both config and
   the running daemon, it does not restart.
5. **Pair:** run `handup pair` (or **Pair a phone** in the desktop app) and
   scan the QR code with the handup app; see [Mobile](mobile.md#pairing).

If the phone shows "Can't reach handup", check that the Tailscale app is
connected and that `tailscale status` shows the computer online. Run
`handup doctor` on the computer; see [Troubleshooting](#troubleshooting).

For manual setup, `handup config set remote.mode tailscale` still works, but
you must restart the daemon yourself:

```sh
systemctl --user restart handup.service                  # Linux
launchctl kickstart -k gui/$(id -u)/com.handup.daemon   # macOS
```

If you run `handup serve --foreground` yourself, stop it and start it again.
On Windows, switching a running daemon asks you to quit it and run
`handup serve` again.

The daemon discovers the tailnet IP with the read-only `tailscale ip -4` (or
set `remote.bind` to it) and serves the web UI and API on `remote.port`
(default 7466). HTML previews use a second port, `remote.preview_port`
(default 7467), which is a separate browser origin. Traffic between tailnet
devices is encrypted by WireGuard.

With `remote.mode: tailscale` and no `remote.bind`, the daemon starts locally
even if Tailscale is not connected yet (for example at boot, login or resume).
It logs `handup remote: waiting for Tailscale: …` and retries `tailscale ip -4`
every 5 seconds instead of exiting. The CLI, desktop app and agents can keep
using the local queue. Once Tailscale connects, the daemon binds the remote
listener automatically; pairing, the web UI and notification links become
available without restarting handup.

handup never runs `tailscale serve`, `tailscale funnel`, or any other command
that changes your Tailscale configuration. If you want a browser-trusted HTTPS
name, set it up yourself and tell handup the URL so pairing links and
Host/Origin checks use it:

```sh
tailscale serve --bg --https=8443 http://100.x.y.z:7466   # you run this, not handup
handup config set remote.public_url https://your-host.your-tailnet.ts.net:8443
```

Don't point `tailscale funnel` at a `tailscale`-mode listener: it publishes it to the internet without handup's warning. To reach handup from the internet through Funnel on purpose, use [tunnel mode](#your-own-tunnel).

### Troubleshooting

`handup remote tailscale` checks `tailscale ip -4` before writing config. If
Tailscale is missing, install it from
[tailscale.com/download](https://tailscale.com/download). If disconnected, run
`sudo tailscale up` on Linux, or open the Tailscale app and sign in on macOS
or Windows.

The `remote` row in `handup doctor` checks the tailnet address (or the
configured `remote.bind`) and whether a TCP connection succeeds on
`<tailnet IP>:remote.port` within 2 seconds. Missing or disconnected Tailscale,
or "nothing answers" on that port, produces WARN with a fix. If remote access
is already enabled and the daemon is waiting, connect Tailscale and let it
bind automatically; no handup restart is needed. If remote access is off,
connect Tailscale and run `handup remote tailscale`. A successful connection
does not prove that the phone can reach handup. With remote access off and
Tailscale connected, the row says so and suggests `handup remote tailscale`.

### Turn remote access off

Run `handup remote off` to set `remote.mode: off` and apply it with a daemon
restart if needed. Paired devices stay paired and can reconnect when you turn
remote access back on. A configured relay still works with mode `off`.

### When Tailscale isn't an option

- **Your phone already uses a VPN.** Android and iOS allow one active VPN at
  a time, so a work VPN, NextDNS, AdGuard or another VPN app stops Tailscale
  from connecting. Pause the other app while you approve, or use a relay.
- **Your work computer can't run Tailscale,** because device management
  blocks it or the computer is already on your company's tailnet (Tailscale
  joins one tailnet at a time).

In both cases, use [tunnel mode](#tunnel-mode) or run the
[end-to-end encrypted relay](relay.md) on a small Linux server. The relay
uses ordinary HTTPS, so it needs no VPN on the phone or computer, and it never
sees previews, decisions or keys. handup does not offer a hosted relay yet;
[tell us](https://gethandup.dev/support) if you need one.

## Pairing

`handup pair [--scope view|decide] [--name NAME] [--json]` prints a QR code in
the terminal. The desktop app shows the same code under **Pair a phone** (see
[Desktop app](desktop.md#pair-a-phone)); both use the local-only
`POST /v1/pair`, which answers 409 while remote access is off and recommends
`handup remote tailscale` or `handup remote tunnel --quick`.

While the daemon is waiting for Tailscale, non-relay pairing through the CLI,
desktop dialog or `POST /v1/pair` returns HTTP 409 with:

> remote access is waiting for Tailscale to connect; on Linux run `sudo tailscale up`, elsewhere open the Tailscale app

Connect Tailscale, then request a new pairing code once the remote listener
has bound. Local requests and decisions remain available while you wait.

For non-relay pairing with remote access off, the CLI checks Tailscale. On a
terminal with Tailscale connected it asks **Turn on remote access over
Tailscale now? [Y/n]**. Enter or **y** enables remote access and continues
pairing. Declining, using `--json`, or running without a terminal exits with
an error telling you to run `handup remote tailscale`; it does not enable
remote access. Without Tailscale, the error explains how to set it up or use
`handup pair --relay` with a configured relay.

The QR code encodes:

```text
http://100.x.y.z:7466/pair#code=<32 hex chars>&scope=decide&fp=&name=
```

- The one-time code (128 random bits) sits in the URL **fragment**, so it never reaches server or
  proxy logs. It expires after 2 minutes, works once, and is compared in constant time.
- `fp` is the SHA-256 fingerprint of the TLS certificate when TLS is on. Compare
  it with your browser's certificate details before you pair.
- The pairing page trades the code (`POST /v1/pair/exchange`) for a device token.
  Browsers receive it as an `HttpOnly; SameSite=Strict` cookie (`Secure` over
  HTTPS) that page scripts cannot read. API clients can request the token in
  the JSON response instead.

Tokens are `hu_` plus 64 hex characters (256 random bits). The daemon stores
only their SHA-256 digest, with the device name, scope, creation time, and last
use.

### Scopes

| Scope | Can |
| --- | --- |
| `view` | List and show requests, browse decision history and each request's audit trail, see storage usage, cleanup estimates and progress (`GET /v1/storage*`), see the [license](license.md) state (`GET /v1/license`), fetch blobs and previews, see YOLO mode and the shared [Auto-handled read watermark](cli.md#auto-handled-read-state) (`GET /v1/auto-read`), see [flooding sources and mutes](rules.md#floods-and-mutes) (`GET /v1/floods`, `GET /v1/mutes`), read a session's request counts (`GET /v1/sessions/summary`), and receive live events (including `auto_read.changed`). The web UI is read-only. The global audit log (`/v1/log`) stays local |
| `decide` | Everything `view` can, plus approve, deny, answer, cancel, [permanently delete requests](cli.md#delete-requests) (`POST /v1/requests/delete`), mark Auto-handled decisions read across devices (`PUT /v1/auto-read`), stop a command running in the desktop app (`POST /v1/requests/{id}/run/stop`), send server-built test requests/questions (`POST /v1/requests/test`), change [YOLO mode](rules.md#yolo-mode), clear a flooding source and add or remove mutes (`POST /v1/floods/dismiss`, `POST`/`DELETE /v1/mutes`, `DELETE /v1/mutes/{id}`), replace [keyboard shortcut overrides](cli.md#shortcut-api) (`PUT /v1/keys`), activate, import or remove the computer's license (`PUT`/`DELETE /v1/license`), and clean up storage or change history retention (`POST /v1/storage/cleanup`, its cancel, `PUT /v1/storage/retention`; the daemon log names the device) |
| `submit` | Create requests and upload blobs; show, wait for, and cancel only requests created by that token. Never decide, delete requests, list, send synthetic tests, change shortcuts, read/change YOLO mode, read/change Auto-handled read state, or read/change floods and mutes. See [integration tokens](integrations/tokens.md) |

Scoped allow (session, project, or always rules) writes local policy, so it is
available only on the machine itself. Remote decisions are recorded in the audit log as
`device:<id>`.

Deletion is available over remote HTTP and the relay tunnel to enabled
`decide` pairings, including via Inbox/History **Select** mode. It cancels
pending requests first, then permanently removes their request/audit rows
and unshared preview files. Waiting agents hear `cancelled`, not approval;
there is no Undo. View-only devices and submit tokens get 403.

`PUT /v1/keys` needs paired `decide` scope on remote HTTP and relay connections;
`view` and submit tokens get 403. It saves the computer's `keys:` config and
applies the complete override map live to all connected clients, not just the
calling device. `GET /v1/ui-settings` supplies current overrides and
`keys.changed` events update them; the daemon log names the device that changed
them. View devices can read the keys, but cannot edit them. Every config save
also emits `config.changed` (applied keys, restart-only keys, and any file
error; see [live reload](cli.md#live-reload)), which the web UI shows as a
header notice.

`POST /v1/requests/test` is available on the remote HTTP listener and encrypted
relay tunnel as well as locally. Only paired `decide` devices can call it
remotely; `view` devices and submit tokens get 403. Unlike arbitrary request
submission, it accepts no caller-supplied content. See the
[test request contract](cli.md#test-requests).

### Managing devices

```sh
handup devices list          # id, scope, name, enabled/disabled, push state, timestamps
handup devices list --json   # includes enabled and push booleans
handup devices disable ID    # pause access and push without unpairing
handup devices enable ID     # resume with the same device token
handup devices mute ID       # stop push notifications, keep API/event access
handup devices unmute ID     # resume push notifications
handup devices scope ID view # read-only; use decide to restore decision access
handup devices revoke ID     # immediate, permanent unpairing
```

Disabling rejects device requests and preview links with HTTP 403
(`device disabled`) and closes open event WebSockets with code 4403. Reconnects
are refused while disabled. Decisions already in flight cannot commit after
disable. Push delivery stops, but the stored push token and relay pairing are
kept; enabling resumes access and push without registering or pairing again.

Muting stops licensed push, self-hosted FCM delivery, and relay wake-ups without
closing event streams or blocking API access. Push defaults to on, including
for existing pairings.
Scope changes apply to the next call, including calls on already-open relay
connections; a device downgraded to `view` cannot decide.

Revocation takes effect on the next request (HTTP 401), and open event
WebSockets for that device close at once with close code 4401. A decision,
cancel or delete commits only if the device still exists, is enabled and has
`decide` scope inside the same database transaction, so a request already in
flight cannot approve or delete after its device loses authority. Request bodies are read only after the
token, CSRF, and scope checks pass, and must arrive within 10 seconds (1 MiB
max). Each remote listener serves at most 64 connections at once, and open
event WebSockets count toward that limit. Each paired device may hold at most
16 event subscriptions across listener sockets and relay streams combined; excess requests return
HTTP 429. Slots are released when sockets close. The server pings every 25
seconds and closes sockets that fail to return Pong for two ping intervals.
Connections that send no request
headers within 10 seconds (including the TLS handshake and idle keep-alive
connections) are closed. The API equivalents are local-only:
`GET /v1/devices`, `PATCH /v1/devices/{id}` with any combination of
`{"enabled": false, "push": false, "scope": "view"}`, and `DELETE /v1/devices/{id}`.
PATCH requires at least one field, accepts only `view` or `decide` scope, and
returns the updated device, 404 for an unknown id, or 400 for an invalid/empty
body or a scope change to a submission token. Unknown fields are rejected. None of these
management routes are available through the remote listener or relay tunnel.

## Web UI

Step-by-step browser setups (Tailscale, same computer, direct mode on your
network) are in [Use handup in a browser](web.md).

Releases from v0.1.2 include the web inbox files; v0.1.1 and earlier do not.
If files are missing, the listener answers HTTP 503:
`handup web UI files are missing; reinstall handup or set remote.web_dir`.
`remote.web_dir` defaults to empty (automatic discovery). The listener uses
the first candidate containing `index.html`, in this order:

1. `remote.web_dir`, if set.
2. `$HANDUP_WEB_DIR`, if set.
3. Paths relative to the daemon executable's directory: `../share/handup/web`,
   `share/handup/web`, `../lib/handup/share/handup/web`, then
   `../Resources/share/handup/web` (CLI and desktop package layouts).
4. `$XDG_DATA_HOME/handup/web`, or `~/.local/share/handup/web` when
   `$XDG_DATA_HOME` is unset.
5. The build-time source tree's `ui/dist` (development fallback).

A missing candidate does not stop the search. A `view` device sees a
read-only inbox.

The browser UI never executes command requests, even on the same computer as
the daemon. **Run** and **Run as admin** exist only in the local desktop app;
phone/web/relay clients only review and decide. The daemon rejects
`run_result` from paired-device credentials, including relay connections.
While a desktop runs a command, the browser shows its elapsed time and limit,
and a `decide` pairing can press **Stop** to ask that desktop to stop it
(`POST /v1/requests/{id}/run/stop`, on the remote listener and relay tunnel;
see [stop from another device](desktop.md#stop-from-another-device)).

The header's **Settings** button opens collapsible **Appearance**, **Decisions**, **Sync**,
**Read aloud**, [**Dictation**](#dictation), **Storage**, [**License**](license.md), **Test**, **Keyboard shortcuts**,
[**Help & feedback**](index.md#report-a-bug-or-request-a-feature), and **About** groups. **About** lists the
web UI's version, commit, build date and platform, the daemon's version (a paired
browser shows **see Settings › About on the computer**) and, when the daemon
reports it, the license state; **Copy** puts it all on the clipboard for a bug
report. **Decisions** contains the undo window,
approve button side, and **Swipe cards** on narrow screens; window focus and
**Show output after Run** are desktop-app-only. **Sync** holds **Resync while
open** (Off, 10s, 15s, 30s, 1m, 5m; default 15s, saved per browser): while the
tab is visible the inbox quietly refetches only pending requests on that timer; it also
resyncs when the tab regains focus or the network comes back. **Storage** shows the computer's
disk use and retention; a `decide` pairing can also clean up and change
retention, a `view` pairing points to the desktop app or `handup storage clean`. **Test** offers **Send test request** and **Send test question**
to the connected daemon (requires `decide` scope). **Keyboard shortcuts** lists
the keys this pairing can use (no decision keys on a `view` pairing, no rule
or Run keys from a browser) and, on touch screens, the swipe and tap gestures.
With a fine pointer and `decide` scope, select a key and press its replacement;
conflicts are refused inline, and **Reset**/**Reset all** restore defaults.
Touch/coarse-pointer and `view` devices keep a read-only list. Overrides save to
the connected computer and update all clients live, not just this browser.
In the feedback/reply box, `Ctrl+Enter` (`⌘+Enter` on macOS) sends **Approve**
with feedback, or **OK** with a notice reply; plain Enter inserts a newline.
See [desktop keys](desktop.md#keys) for the full shortcut table.
**Settings → Appearance → Layout**, beside **Density**, opens a page with previews: **Split**
(default) puts the list beside the request in windows at least 56rem (896px at 100% zoom)
wide, or shows list then request on phones and narrower windows; **Stacked** puts the list above the request on any screen; **Focus**
shows one request at a time; **Rail** uses an icon column with risk dots on
desktop or a horizontal chip strip on phones. Focus and Rail offer **‹ ›**,
**N of M**, and **Queue** to open the full list sheet; desktop Focus also shows
**Next: title**. Density applies inside every layout.

**Settings → Appearance → Zoom** (**−**, **+**, **Reset**) or `Ctrl+=` / `Ctrl+-` /
`Ctrl+0` (`⌘` on macOS) scales text, previews and images in 10% steps from 70% to
200%. Zooming in raises the Split width needed, so a narrow window at large zoom
shows one pane. Zoom saves per browser, like layout, and is never sent to the daemon.

Drag the Split or Stacked divider with a mouse or touch to resize, including
on phones. Arrow keys adjust a focused divider; double-click, double-tap, or
Enter resets it. The Layout page offers **Reset sizes** after resizing.
Split width is 240–640px (default 380px), narrowed so the request keeps at
least 36rem; Stacked height is 15–75% (default 38%).
Layout and pane sizes save per device in the browser's localStorage, not the
daemon config; see the [desktop guide](desktop.md) for the other Settings controls.

Inbox search opens from the filter row's search icon or `/`, hidden by default.
It matches a case-insensitive substring in title, summary, folder, repo, branch,
agent or session title, ANDed with filters; an empty result shows **No matches**.
`Esc` in the field or **×** clears and closes it; Inbox reset clears both search
and filters, while History reset keeps search. `/` searches both Inbox and History,
not Auto-handled. See [Inbox filters](desktop.md#inbox-filters).

**Mark read** in Auto-handled syncs to every device connected to this daemon,
separately for each computer, and survives restarts. `GET /v1/auto-read` needs
`view`; `PUT /v1/auto-read` needs `decide` on both remote HTTP and relay tunnels.
Only a higher watermark emits `{type:"auto_read.changed", at}`. See the
[read-state API](cli.md#auto-handled-read-state).

Browser protections on the remote listener:

- A **Host** allow-list (the listener address, `remote.public_url`, and
  `remote.web_origin`) blocks DNS rebinding.
- An **Origin** allow-list applies to every request that sends an Origin.
  Cookie-authenticated state changes and WebSocket upgrades must send an
  allowed Origin.
- A **CSRF** check: cookie-authenticated `POST` requests must also send
  `x-handup-csrf`. Its value is derived from the token and exposed to page
  scripts through the non-HttpOnly `handup_csrf` cookie.
- A strict CSP on the app (`default-src 'self'`, `frame-ancestors 'none'`).
- HTML and file previews load from the separate preview port using short-lived
  capabilities bound to the device and request. They get the same sandbox and
  CSP as the desktop app: `sandbox="allow-scripts"` without
  `allow-same-origin`, and network blocked unless `previews.html.allow_network`.
  A revoked or disabled device's preview links stop working.
  Non-HTML files inside `files` bundles stream from disk with byte-range support
  (`206` for a satisfiable range, `416` otherwise; `Accept-Ranges: bytes` on
  successful responses). HTML is still read whole to inject the CSP meta tag.
- Blobs (`/v1/blobs/{hash}`) are agent-supplied, so they never run as the app
  origin. Every response carries `Content-Security-Policy: sandbox;
  default-src 'none'` and `X-Content-Type-Options: nosniff`. Anything other
  than passive images, audio, video, PDF, and plain text (for example HTML,
  SVG, or XML) is sent with `Content-Disposition: attachment`. In the web
  inbox, **Open** on such a file, HTML included, downloads it instead of opening
  a tab, so agent-supplied HTML never runs as the inbox origin; the inline
  preview stays in the sandboxed frame. The desktop and Android apps hand the
  file to a browser or other app.
  `GET /v1/blobs/{hash}/poster` (a JPEG frame of a video blob) is view scoped
  like the blob itself and carries the same headers.

### Read aloud

In a browser with Web Speech synthesis, the speaker button (**Read aloud**) in
a pending request's header reads the agent, title, shortened summary, risk,
questions and, by default, numbered options—not previews, diffs or tool input.
Click **Stop reading** to stop. Changing or deciding the request or leaving
its view stops playback; History has no read-aloud button.

**Settings → Read aloud** saves voice, **Speed**, **Pitch**, **Read options** and
scope per device; **Test voice** plays a sample. Search the voice picker by name,
language name or code, or **Natural**/**Online** labels. **This request** is the default;
**Whole queue** reads the visible pending requests after the open one, selecting
each in turn. **Read new requests** is off by default; when enabled, it can read
a newly arrived request while handup is open and idle, but not the requests
already waiting at first load. Browsers may require a user gesture before
speech can start.

The web UI uses the browser's Web Speech backend and available voices; the
native [desktop](desktop.md#read-aloud) and [Android](mobile.md#read-aloud) apps
use `tauri-plugin-tts` instead. Unsupported browsers hide the request button
and explain the limitation in Read aloud settings. On Linux, install
`speech-dispatcher` and a voice such as `espeak-ng` if the browser offers no
voices. Online voices send the spoken text to the voice provider.

### Dictation

In a browser with speech recognition, a mic button (**Dictate**) sits beside
the free-text answer to a question, **Feedback for the agent** and **Reply to
the agent**, text fields an agent asks you to fill in, and an email draft's
**Subject** and **Body** (not the raw JSON editor). Click or tap it, speak, then
press it again (**Stop dictation**). The words are added to the end of the
field and stay editable; nothing is sent until you submit. Starting dictation
stops read aloud first. The browser asks for microphone permission the first
time.

The web UI uses the browser's own speech recognition (Web Speech
`SpeechRecognition`); some browsers, such as Chrome, send the audio to their
own speech service. **Settings → Dictation** sets the **Language** (**Detect
automatically** by default). Browsers without speech recognition show no mic,
and Settings → Dictation says **Not available in this browser**. Cloud speech
providers and on-device models are only in the
[desktop](desktop.md#dictation) and [Android](mobile.md#dictation) apps.

## Tunnel mode

Tunnel mode reaches handup from the internet without Tailscale or a VPN on the
phone. The daemon serves the remote API and the preview listener in plaintext
on `127.0.0.1` only, and a tunnel in front of it provides HTTPS. handup
refuses a non-loopback `remote.bind` and `remote.tls.enabled: true` in this
mode. Every device still needs a paired token, but the URL is reachable by
anyone on the internet, so keep pairing codes private and prefer Tailscale
when you can.

The CLI prints this warning and asks **[y/N]**; without a terminal, pass
`--yes`. The daemon prints it at every start, and `handup doctor` reports it
as a WARN on the `remote` row:

> Your tunnel URL reaches handup from the internet. Anyone who gets a paired device's token, or a pairing QR code within its 2 minutes, can approve what your agents do, including running commands on this computer. Keep pairing codes private, revoke lost devices with `handup devices revoke`, and prefer Tailscale when you can.

Every new pairing in tunnel or direct mode also posts an info notice, **New
device paired: NAME**, with the client IP and the `handup devices revoke ID`
command. Check it, and revoke a device you don't recognize.

### Quick tunnel (no account)

```sh
handup remote tunnel --quick
```

The daemon starts two `cloudflared tunnel --url` [Cloudflare quick
tunnels](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/do-more-with-tunnels/trycloudflare/)
(one for the API and web UI, one for previews). They are free and need no
Cloudflare account, only `cloudflared` (see [Install cloudflared](#install-cloudflared)).
The command sets `remote.mode: tunnel` and
`remote.tunnel.quick: true`, restarts the daemon, and prints the
`*.trycloudflare.com` URL once the tunnels are ready, after a few seconds.
Until then `handup pair` returns HTTP 409 with "waiting for the Cloudflare
quick tunnel".

The URL changes on every daemon restart, so paired devices must pair again.
If `cloudflared` exits, remote access stays down until the daemon restarts.
Quick tunnels fit trying handup out; for something stable, use your own tunnel.

#### Install cloudflared

| System | Command |
|---|---|
| macOS | `brew install cloudflared` |
| Linux | Your distribution's `cloudflared` package (Arch: `sudo pacman -S cloudflared`), or the [Cloudflare package repository](https://pkg.cloudflare.com/) for Debian, Ubuntu and RHEL |
| Windows, other | A binary from [cloudflared releases](https://github.com/cloudflare/cloudflared/releases/latest) |

Cloudflare's [downloads page](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/downloads/)
lists every package. The daemon looks for `cloudflared` on its `PATH`, then in
`/opt/homebrew/bin`, `/usr/local/bin`, `~/.local/bin` and `~/bin`, because a
login service may start it with a shorter `PATH` than your shell.
`handup remote tunnel --quick` refuses to switch while `cloudflared` is
missing. In quick mode, `handup doctor` adds two rows: `cloudflared` (FAIL
when it is not found) and `tunnel` (WARN while the daemon has no tunnel URL).

### Your own tunnel

```sh
handup remote tunnel https://handup.example.com --preview-url https://preview.example.com
```

Start the tunnel yourself, then give handup its public URL. The command sets
`remote.mode: tunnel`, `remote.public_url`, `remote.tunnel.preview_url` and
`remote.tls.enabled: false`, clears `remote.bind`, and restarts the daemon.
The URLs must be `https://` origins without a path.

- Forward `public_url` to `127.0.0.1:<remote.port>` (default 7466).
- Forward `--preview-url` to `127.0.0.1:<remote.preview_port>` (default 7467).
  It must be a different origin from `public_url`. Without it, HTML and file
  previews don't load on paired devices.

Any tunnel that forwards HTTPS to a local port works: a Cloudflare named
tunnel, Tailscale Funnel, ngrok, or a reverse proxy such as Caddy or nginx.
A reverse proxy must append the client address to `X-Forwarded-For` so rate
limits can tell clients apart; see [Rate limits](#rate-limits).

```yaml
remote:
  mode: tunnel
  public_url: https://handup.example.com
  tunnel: { preview_url: https://preview.example.com }   # or { quick: true } with no URLs
```

If you set these keys by hand, restart the daemon yourself. Switching back
with `handup remote tailscale` clears `remote.public_url`; `handup remote
off` turns the listener off and keeps devices paired.

Paired devices keep their tokens. The pairing link and Host/Origin checks use
the tunnel's URL; `GET /v1/ui-settings` reports it to local callers as
`remote_url`, which stays `null` until the listener is up (and for paired
devices).

## Direct mode (not recommended)

Direct mode serves handup over TLS on an address the other device can reach,
with no Tailscale or tunnel in between. Anyone who can reach that address and
obtain a device token can approve what your agents do. At every start the
daemon prints this warning, `handup doctor` reports it, and every UI shows it
as a persistent red banner (`remote_warning` in `GET /v1/ui-settings`):

> Anyone who can reach this port and obtain a device token can approve arbitrary actions your agents take, including running commands on this machine. Prefer `tailscale` mode. Never port-forward without TLS; use short token lifetimes and revoke unused devices.

### Automatic setup

```sh
handup remote direct          # --yes skips the prompt
```

The command checks that the internet can reach this computer before it
changes anything:

1. Finds this computer's LAN address and default gateway, and its stable
   global IPv6 address if it has one (a temporary privacy address is not used,
   because it changes daily).
2. Asks the router for its internet address and to open ports: NAT-PMP or PCP
   first, then UPnP IGD.
3. Asks an echo service which public IPv4 address the internet sees, and, if the
   computer has an IPv6 address, which IPv6 network the internet sees it from.

IPv4 through the router comes first. When IPv4 cannot be reached, the command
uses this computer's own IPv6 address instead. That happens when the router
answers none of the port-opening protocols (turn on UPnP or NAT-PMP in its
settings and retry), when your provider shares one public address between
customers (carrier-grade NAT), when the router sits behind another router, or
when the router's address differs from the one the internet sees. IPv6 is used
only if the internet sees the computer from the same IPv6 network as its
address; if your provider rewrites IPv6 prefixes, or IPv6 does not reach the
internet, the command says so and does not use it. The check is done by the
command; the daemon does not run the echo itself.

It refuses, with a hint to use `handup remote tunnel --quick` or
[Tailscale](#tailscale-recommended), when neither IPv4 nor IPv6 works. IPv4
is still required: the computer's main network connection needs an IPv4 address
and router, and IPv6-only networks are not supported.

A computer that has a public address itself, and any computer using IPv6, needs
`remote.port` set to `443` first (`handup config set remote.port 443`; binding a
port below 1024 may need extra permission). IPv6 has no port translation, so the
certificate check reaches port 443 directly.

IPv6 limits: only devices that have IPv6 can open an `https://[<IPv6>]` address.
Mobile data works on most carriers; Wi-Fi that is IPv4-only does not. Most home
routers block incoming IPv6; see **Router firewall for IPv6** below.

It then prints the direct-mode warning above, a reminder to let TCP
`remote.port` and `remote.preview_port` through the computer's own firewall
(`ufw: sudo ufw allow <port>/tcp`), and a Certificate Transparency
notice, and asks **[y/N]**; without a terminal, pass `--yes`:

> Every certificate is published in public Certificate Transparency logs, so anyone can see that this address serves HTTPS.

Your public IP address therefore becomes publicly listed as an HTTPS server.
Decline if that matters.

After you accept, the command sets `remote.mode: direct`,
`remote.direct.accept_risk: true`, `remote.direct.auto: true` and
`remote.tls.enabled: true`, clears `remote.bind`, `remote.public_url`,
`remote.tls.cert` and `remote.tls.key`, restarts the daemon like the other
modes, and waits up to 3 minutes for the URL while printing the daemon's setup
status (for example `getting a certificate for <ip>`). Then run
`handup pair`; the link is `https://<public IP>/pair#code=…`
(`https://[<IPv6>]/pair#code=…` over IPv6).

What the daemon does while `remote.direct.auto` is on:

- **Listens** on `::` at `remote.port` and `remote.preview_port`, which accepts
  IPv4 and IPv6 connections. Where IPv6 is turned off on this computer it
  listens on `0.0.0.0` instead. A firewall on this computer must allow both TCP
  ports (see **Firewall** below).
- **Opens router ports.** With IPv4, it maps external `443` to `remote.port`,
  and `remote.preview_port` to itself. The leases last 1 hour and are renewed
  every 5 minutes; they are removed when the daemon stops, and lapse by
  themselves within the hour if it dies. With IPv6, it asks the router to let
  TCP `443` and `remote.preview_port` in to this computer (PCP). That is best
  effort: most home routers ignore it, see **Router firewall for IPv6** below.
- **Gets a certificate** for the IP address from Let's Encrypt (its short-lived
  profile, valid about 6 days) with the tls-alpn-01 challenge on port 443. No
  account email is needed. It renews automatically at about half the
  certificate's lifetime and swaps the new certificate in without a restart.
  Certificate and account files live under `$XDG_STATE_HOME/handup/tls/acme/`
  (`0600`). Pairing links carry no certificate fingerprint, because phones
  and browsers trust the public CA.
- **Publishes** `https://<public IP>` as the remote URL (`https://[<IPv6>]` for
  an IPv6 address) and rechecks the address every 5 minutes. If IPv4 stops
  working or comes back, it switches and posts the notice below.

If your provider changes the public IP, the daemon gets a new certificate for
it and posts an inbox notice, **Your public address changed**. Devices paired
with the old address must pair again with `handup pair`.

Failures (router stopped answering, port 443 not reachable, certificate
refused) back off for up to an hour between tries and show as
`direct mode is not working: …`. The message is `remote_status` in
`GET /v1/ui-settings` (local callers only), and `handup doctor` shows it in
a `direct` row: OK once ready, WARN otherwise.

**Firewall.** A common cause of "the certificate authority could not
reach https://<ip>:443" even though the router forwards correctly is a firewall on
this computer (`ufw`, `firewalld`, Windows Defender Firewall, the macOS
firewall) dropping the connection. Let in TCP `remote.port` and
`remote.preview_port` (default 7466 and 7467), for example:

```sh
sudo ufw allow 7466/tcp && sudo ufw allow 7467/tcp
```

The router forwards external 443 to `remote.port`, so the firewall sees the
connection on `remote.port`, not 443 (on a computer with its own public IP,
IPv4 or IPv6, allow 443). The daemon retries by itself, up to an hour later; rerunning
`handup remote direct` restarts it to retry at once.

**Router firewall for IPv6.** Over IPv6 nothing is forwarded, so the certificate
authority and your devices reach the computer only if the router lets the
connection in. Most home routers block incoming IPv6 by default. If the
certificate check fails with an IPv6 address, open the router's IPv6 firewall
settings (often called IPv6 pinhole, port opening or "allow incoming") and allow
TCP `443` and `remote.preview_port` (default 7467) to this computer's IPv6
address. Use the stable address `handup remote direct` printed, not a
temporary one.

Phones on the same Wi-Fi reach an IPv4 address `https://<public IP>` only if
the router supports NAT loopback (hairpinning). If pairing fails at home but
works on mobile data, that is why. IPv6 addresses have no such problem.

To turn it off, run `handup remote off`: the daemon restarts, stops listening
and removes the router mappings; paired devices stay paired. `handup remote
tailscale` also leaves automatic direct mode and clears `remote.tls.enabled`
and `remote.direct.auto`.

### Manual setup

Use this for a LAN address, or a public address with your own certificate.
handup opens nothing on your router.

```yaml
remote:
  mode: direct
  bind: 192.168.1.20          # LAN address; plaintext non-loopback binds are refused
  direct: { accept_risk: true }
  tls: { enabled: true }      # self-signed cert generated and persisted; or set cert + key
```

The daemon refuses to start in direct mode without `accept_risk: true` and TLS,
and it refuses plaintext listeners outside loopback and the tailnet. When `tls.cert` and
`tls.key` are empty, handup generates a self-signed certificate under the state
directory, reuses it across restarts, and pins its fingerprint in the pairing
QR code. `remote.bind` is required here; with `remote.direct.auto` it must be
empty (the daemon listens on `::`, which also accepts IPv4, or on `0.0.0.0` where
IPv6 is turned off).

### Rate limits

In every remote mode, and per peer IP:

- 5 pairing exchanges per minute. Every attempt counts, even before its body arrives.
- 10 failed authentications per minute. After that, requests get HTTP 429 until the window passes.

In tunnel mode the TCP peer is the tunnel on loopback, so handup charges the
client IP from the rightmost `X-Forwarded-For` entry, the one your tunnel
appended. Earlier entries a client supplied are ignored.

## Notification backends

`notifications.backends` accepts `desktop`, `ntfy`, `fcm`, and `push`; the
default is `[desktop, push]`. Explicit backend lists replace that default. Every
backend follows `on_new_request`, `on_high_risk` (high risk bypasses
`quiet_hours`), `on_expiring`, `remind_every`, and `quiet_hours`. Delivery runs
in the background with bounded timeouts (10 seconds; FCM 15 seconds per HTTP call), and failures are logged without
blocking the queue.
Requests without a deadline do not emit `on_expiring` notifications.
`remind_every` (off by default) re-notifies while they wait for the human.
Every backend also follows the per-source `notifications.burst` limit and
runtime mutes; see [floods and mutes](rules.md#floods-and-mutes).

```yaml
notifications:
  backends: [desktop, push, ntfy]
  ntfy: { server: https://ntfy.sh, topic: "", token_env: HANDUP_NTFY_TOKEN, include_content: false }
```

**push** is the licensed gateway backend for the official Android app, live at
`https://push.gethandup.dev`. It requires an installed [signed license](license.md)
and a paired phone with a proof-of-possession device ticket; a trial alone does
not enable it. Only verified phones get woken. The app obtains its ticket by
receiving a silent FCM verification push and registers it with the daemon.
You do not need a Firebase service-account key on your computer.

| Key | Default | Meaning |
| --- | --- | --- |
| `notifications.push.url` | `https://push.gethandup.dev` | Gateway base URL; requires HTTPS (loopback HTTP only for local tests) |
| `notifications.push.payload` | `wake` | `wake` omits the request title; `title` includes the redacted title; neither sends previews |

The daemon submits the signed license, registered phone tokens and device tickets,
and request metadata (type, id, and risk) to the gateway, which verifies each
ticket before forwarding the notification data to Google FCM.
With the default `wake`, neither gets request titles or
preview content. `title` opts into sharing the redacted title with both.
Decide/cancel/expire send a `resolved` message even during quiet hours;
invalid/unregistered tokens are removed. If both `fcm` and `push` are listed,
`fcm` takes precedence and the gateway is not used, even if FCM credentials fail.
The gateway logs one line per request with its route, HTTP status, outcome,
latency and delivery counts, never tokens, tickets, licenses, IDs, titles or IP
addresses; Cloudflare Workers Logs keep these lines for 3 days.
`handup doctor` shows the push route, verified and unverified phones, whether
the gateway answers, and the last delivery result (`push-last`); see
[Android push](mobile.md#official-app-licensed-push-gateway).

**fcm** delivers Android native notifications to registered paired devices.
Configure `notifications.fcm.service_account` with a Firebase service-account
JSON key path and `notifications.fcm.payload` with `title` (default) or `wake`
(generic title). Payloads contain only request id, risk, and redacted title,
never previews. Decide/cancel/expire also send cancellation messages, independent
of quiet hours. Invalid/unregistered provider tokens are removed automatically.
For every pairing, the app registers at `PUT /v1/devices/self/push` with
device-token auth (view or decide scope), over the remote listener or encrypted
relay tunnel. The JSON body is `{"platform":"fcm","token":"…","ticket":"…"}`;
`ticket` is optional (or `null`) and at most 256 characters. Token-only
registration remains valid for self-hosted FCM, but the licensed gateway
requires a ticket bound to that token. `DELETE` on the same endpoint removes
both token and ticket; device revocation removes the daemon registration.
A phone paired through a [relay](relay.md#push-notifications) also registers
its token with the relay channel. Both daemon backends can therefore notify
relay-paired phones; relay wake-ups remain a separate path and do not require
gateway tickets. See [Android notifications](mobile.md#notifications) for
official-app push and self-hosted Firebase project requirements.

**ntfy** publishes JSON to `<server>/` with the topic, the redacted title, and
the deep link `handup://r/<id>` as the message. When remote access is on, the
click URL opens `<web UI>/#/r/<id>`. Priorities: 5 (urgent) for high risk, 4
for medium, 3 for low. Preview content is never sent unless
`include_content: true`, which adds the summary, inline preview text and email previews. If the
environment variable named by `token_env` is set, its value is sent as a bearer
token. handup refuses to send that token over plaintext `http://` to anything
other than loopback: the notification is skipped and a warning is logged. Use
a hard-to-guess topic, or better, a self-hosted server. Anyone who knows a
public topic can read it.

Lifecycle webhooks and local commands are configured separately under top-level
`hooks:`. They run independently of notification policies and also receive
decisions, cancellations, and expirations. See [event hooks](integrations/hooks.md)
for signing, templates, migration, and automation recipes. The old
`notifications.webhook` configuration and `webhook` notification backend are
removed; loading them reports a migration hint.

## Keys

| Key | Default | Meaning |
| --- | --- | --- |
| `remote.mode` | `off` | `off`, `tailscale`, `tunnel`, or `direct`; `handup remote tailscale` / `tunnel` / `direct` / `off` applies the change, or set manually and restart |
| `remote.bind` | empty | Listener IP; tailscale discovers it when empty; tunnel uses `127.0.0.1` when empty and accepts only loopback; direct requires it unless `remote.direct.auto` (then empty: it listens on `::`, which also takes IPv4) |
| `remote.port` | `7466` | API and web UI |
| `remote.preview_port` | `7467` | Separate preview origin |
| `remote.public_url` | empty | Externally visible origin for pairing links and Host checks; required in tunnel mode unless `remote.tunnel.quick` |
| `remote.web_dir` | empty (automatic discovery) | Built web inbox directory; see [lookup order](#web-ui) |
| `remote.web_origin` | empty | Extra trusted browser origin |
| `remote.tls.enabled` | `false` | TLS on the remote listener (required for direct, refused in tunnel) |
| `remote.tls.cert`, `remote.tls.key` | empty | Your PEM cert and key; empty generates a self-signed pair (with `remote.direct.auto`, must be empty: Let's Encrypt supplies the certificate) |
| `remote.direct.accept_risk` | `false` | Required for direct mode |
| `remote.direct.auto` | `false` | Direct mode: the daemon opens router ports and serves a Let's Encrypt certificate for your public IPv4 address, or this computer's IPv6 address when IPv4 cannot be reached (IPv6 needs `remote.port` 443); set by `handup remote direct`. Needs empty `remote.bind`, `remote.public_url`, `remote.tls.cert` and `remote.tls.key`. Listens on `::` (IPv4 too), or `0.0.0.0` where IPv6 is off |
| `remote.direct.acme_directory` | empty | With `remote.direct.auto`: ACME directory URL; empty uses Let's Encrypt production. Must be `https://` |
| `remote.tunnel.quick` | `false` | Tunnel mode: the daemon runs Cloudflare quick tunnels with `cloudflared`; `remote.public_url` and `remote.tunnel.preview_url` must be empty |
| `remote.tunnel.preview_url` | empty | Tunnel mode: https origin that forwards to `remote.preview_port`; without it HTML and file previews don't load |

Every `remote.*` key (relay included) applies only after a daemon restart;
`handup remote tailscale` and `handup remote off` handle this for mode changes
on Linux and macOS. Manual changes show **Restart daemon to apply** until
then. Other settings, such as `notifications.*`, apply when the config is
saved ([live reload](cli.md#live-reload)).

The Android app is a native client of the same remote listener; see
[mobile.md](mobile.md). Self-hosted FCM push and the end-to-end encrypted
[relay](relay.md) (FCM/APNs wake-ups) are implemented; the licensed `push`
gateway is live for verified official-app phones with an installed signed
license. Native APNs delivery from the daemon is not implemented.
