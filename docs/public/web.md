---
title: Pair a browser to review handup approval requests
description: Open the handup web inbox on a paired browser to review agent requests. Configure access, inspect previews, answer questions and approve or deny actions.
sidebar:
  label: Use handup in a browser
---
# Use handup in a browser

The web inbox lets you review and decide agent requests from a web browser on
another computer, a phone or an iPhone, served by the handup daemon on your
computer.

> **Included from v0.1.2.** Release packages include the web inbox files.
> v0.1.1 and earlier do not include them; upgrade to use a browser.
> The [desktop app](desktop.md) and [Android app](mobile.md) also work without
> a browser.

## What the web inbox does

A paired browser shows the same inbox as the desktop app: pending requests with
their previews, history, and Settings. With **decide** access it can approve,
deny, edit and approve, answer questions, cancel, permanently delete requests,
and stop a command that the desktop app is running. **View** access is read-only.

In **Feedback for the agent** or **Reply to the agent**, `Ctrl+Enter`
(`⌘+Enter` on macOS) sends your text with the primary decision: **Approve**
on an approval request, **OK** on a notice. Plain Enter inserts a newline.
The label shows the focus key and send shortcut at medium and wider widths;
the shortcut also works on narrower screens. See [desktop keys](desktop.md#keys)
for editing and question shortcuts.

Inbox and History use the same [combinable filters as desktop](desktop.md#inbox-filters):
one sideways-scrolling row of request-type chips with counts in Inbox, or
outcome chips with colored dots in History. Nothing picked shows everything.
**Filters** opens a bottom sheet on phones or a small dialog on desktop
(Inbox: **Type**, **Agent**; History: **Outcome**, **Type**, **Agent**,
**Has files**). Picks within a section match any of them; across sections they
must all match. Sheet-only picks show as removable chips after a divider and
are counted on the Filters button; the reset icon appears while filters or an
Inbox query are active. Swipe or use the mouse wheel to scroll the row.

The Inbox filter row's search icon or `/` opens a focused search field, hidden
by default with no setting. It matches a case-insensitive substring in title,
summary, folder (`cwd`), repo, branch, agent, or session title, ANDed with
chip/sheet filters. No matching pending requests shows **No matches**.
`Esc` in the field or **×** clears and closes it; reset clears both search and
filters. `/` also focuses History search; History reset keeps its search.
The Auto-handled view has no search.

With **decide** access, a row's **⋮** button in Inbox or History opens its menu;
right-click or long-press opens the same menu. **Delete** asks to delete just
that row; **Select** enters multi-select with that row checked, replacing the
old header Select button. Checkboxes and row taps toggle picks. **Select all**
picks currently shown matches (**Select all loaded** in History while more
pages remain), **Clear** unchecks them, and **Done** or `Esc` leaves select mode.
`x` picks or unpicks the cursor row, entering select mode if needed; `Delete`
or `Backspace` asks to delete picked rows, or the cursor row if none are picked.
Deletion always opens an inline confirmation: **Delete N** permanently removes
the requests, or **Keep** goes back without deleting. Pending requests are
cancelled first so waiting agents hear **cancelled**, never approval; their
request/audit rows and unshared preview files are then removed. There is no Undo.
Results/errors stay inline, and approval/denial/Run actions and decision swipes
are paused while selecting. View-only pairings cannot delete. See
[select and delete](desktop.md#select-and-delete-requests).

Preview tabs, file bundles and multi-file diffs have Previous/Next buttons and
an **n of N** counter, wrapping at either end. `[` / `]` cycle files within the
current preview, or preview tabs when there are no multiple files; `{` / `}`
always cycle preview tabs. The built-in keys work in Inbox and read-only
History, without taking brackets typed in fields; the buttons work on touch
screens too. See [desktop keys](desktop.md#keys).

For multiple attachments, switch between **Detailed view** and **Show all files**
in the request header (icon only in narrow panes). The browser remembers the
view per request and **Raw** and collapse settings per file card. Each multi-file
request takes the current defaults when it arrives. Later changes won't affect
requests already in the inbox, even unopened ones. The browser saves view
preferences for up to 256 requests across reloads.

Every file preview has **Open**, **Download** and **Copy** (see
[desktop previews](desktop.md#previews)). In a browser, **Open** shows
images, audio, video, PDF and plain text in a new tab; HTML and other types the
daemon serves as an attachment are downloaded instead, so agent HTML never runs
as the inbox page (it still renders in the sandboxed preview frame). Inline text,
Markdown, code, diff, JSON and HTML previews get the same row and download a copy
named after the preview (`preview.md`, `<title>.html`, …). See
[web UI security](remote.md#web-ui).

Unread automatic decisions open through **N auto-handled · View** above the
list, with **← Inbox** and **Mark read**, not an Auto-handled tab. Marking read
syncs across every device connected to the same daemon and survives daemon
restarts; each computer's read state is separate. `decide` access is required
to update shared read state, while `view` access can follow it.

On a phone in **Split** layout, if the request you last opened is resolved on
another device while you are on the list screen, the list moves on immediately.
After the last pending request, it shows **All clear** rather than an empty list.

A browser never runs commands. **Run** and **Run as admin** exist only in the
desktop app. Scoped allow rules, pairing, device management and the audit log
also stay on the computer itself. See [Web UI](remote.md#web-ui) for every
setting and the browser protections.

Where the browser supports it, you can also [read requests aloud](remote.md#read-aloud)
and [dictate](remote.md#dictation) answers and feedback with a mic button beside
text fields. Dictation uses the browser's own speech recognition, so some
browsers, such as Chrome, send the audio to their speech service; the words
stay editable and nothing is sent until you submit. Cloud speech providers are
only in the desktop and Android apps.

There is no native iPhone app. On an iPhone, use the web inbox in Safari.

## Choose a setup

| Where the browser is | Setup | Notes |
| --- | --- | --- |
| Phone, iPhone or another computer, anywhere | [Tailscale](#tailscale-recommended) | **Recommended.** Only your own devices can connect |
| Phone, iPhone or another computer, anywhere, without Tailscale | [Tunnel mode](#through-a-tunnel) | Reachable from the internet through an HTTPS tunnel; shows a warning |
| The computer that runs handup | [Desktop app](#on-the-same-computer) | A browser here needs Tailscale or a self-signed certificate |
| Another device on the same network, without Tailscale | [Direct mode](#on-your-network-without-tailscale) | **Not recommended.** Self-signed TLS and a permanent risk banner |
| Phone or computer anywhere, without Tailscale or a tunnel | [Automatic direct mode](#from-the-internet-without-tailscale-or-a-tunnel) | **Not recommended.** Your router forwards ports to handup (or, over IPv6, must let them in); Let's Encrypt certificate for your public IP; works behind carrier-grade NAT only through IPv6 |
| Anywhere, through the [relay](relay.md) | Not supported | Relay pairing links pair only in the Android app |

Every setup uses two ports on the computer: `remote.port` (default 7466) for
the inbox and API, and `remote.preview_port` (default 7467) for HTML and file
previews. `remote.*` changes apply when the daemon restarts:

```sh
systemctl --user restart handup.service                  # Linux
launchctl kickstart -k gui/$(id -u)/com.handup.daemon   # macOS
```

If you run `handup serve --foreground` yourself, stop it and start it again.

## Tailscale (recommended)

Tailscale connects your computer and your other devices on a private network
that only you can join. Set it up once by following
[Tailscale setup](remote.md#tailscale-recommended): install Tailscale on the
computer and on the device with the browser, and sign in to the same account
on both.

1. Turn on remote access:

   ```sh
   handup remote tailscale
   ```

   handup reads the computer's tailnet address with `tailscale ip -4`, applies
   the mode with a daemon restart if needed, and prints the URL. It never
   changes your Tailscale configuration. For manual setup or Windows restart
   instructions, see [Tailscale setup](remote.md#tailscale-recommended).
2. Pair the browser:

   ```sh
   handup pair                 # approve and deny
   handup pair --scope view    # read-only
   ```

   It prints a QR code and a link like
   `http://100.x.y.z:7466/pair#code=…&scope=decide`. Scan the code with the
   phone's camera, or open the link on the other device. The link works once
   and expires after 2 minutes.
3. The **Pair this device** page shows the access you are granting and an
   optional device name. Press **Pair**. The browser opens the inbox and stays
   paired.

If remote access is off, `handup pair` on a terminal offers to turn it on when
Tailscale is connected: **Turn on remote access over Tailscale now? [Y/n]**.
Enter or **y** enables it and continues pairing. With `--json`, no terminal,
or a declined prompt, run `handup remote tailscale` first. Without Tailscale,
set it up before browser pairing; `--relay` is only for the Android app.

Bookmark `http://100.x.y.z:7466/` (the address from your pairing link) to come
back later. On an iPhone, Safari's **Share → Add to Home Screen** gives it an
icon.

Traffic between tailnet devices is encrypted by WireGuard, so the address uses
plain `http://`. Use the IP address from the pairing link: handup refuses other
host names, such as your MagicDNS name, with `host not allowed`. For an HTTPS
name, run `tailscale serve` yourself and set `remote.public_url`; see
[Tailscale](remote.md#tailscale-recommended). To publish handup to the internet
on purpose, use [tunnel mode](#through-a-tunnel) instead of `tailscale funnel`.

## Through a tunnel

Tunnel mode serves handup on `127.0.0.1` and lets an HTTPS tunnel carry it
to the internet, so a browser anywhere needs no Tailscale. Anyone who gets a
pairing link within its 2 minutes, or a paired device's token, can approve
what your agents do, so keep pairing links private. handup prints a warning
and asks for a yes.

1. Turn on remote access, with a free Cloudflare quick tunnel (needs
   [`cloudflared`](remote.md#install-cloudflared)
   installed, no account) or with a tunnel you run:

   ```sh
   handup remote tunnel --quick
   handup remote tunnel https://handup.example.com --preview-url https://preview.example.com
   ```

   The tunnel must forward the first URL to `127.0.0.1:7466` and the preview
   URL to `127.0.0.1:7467`. Without `--preview-url`, HTML and file previews
   don't load. A reverse proxy must append `X-Forwarded-For`.
2. Run `handup pair` and open the printed `https://…/pair#code=…` link in the
   browser, or scan its QR code, then press **Pair**.

A quick tunnel's address changes whenever the daemon restarts, so pair the
browser again afterwards. See [tunnel mode](remote.md#tunnel-mode) for
details. When you finish, `handup remote off` stops serving it.

## On the same computer

Use the [desktop app](desktop.md) (`handup ui`) on the computer that runs
handup. It is the only client that can run commands and create allow rules.

The daemon's local API (`127.0.0.1:7465`) does not serve the web inbox. To use a
browser on the same computer anyway:

- **With Tailscale**, follow [Tailscale](#tailscale-recommended) and open the
  pairing link in a browser on this computer.
- **Without Tailscale**, run direct mode on `127.0.0.1`. handup requires TLS
  and the risk acknowledgement even on loopback, so the browser warns about a
  self-signed certificate and the inbox always shows a red risk banner:

  ```sh
  handup config set remote.direct.accept_risk true
  handup config set remote.tls.enabled true
  handup config set remote.bind 127.0.0.1
  handup config set remote.mode direct
  systemctl --user restart handup.service   # macOS: see above
  handup pair
  ```

  Open the `https://127.0.0.1:7466/pair#code=…` link, check the certificate
  fingerprint as described in [direct mode](#on-your-network-without-tailscale),
  accept the browser's warning, and press **Pair**.

## From the internet without Tailscale or a tunnel

`handup remote direct` makes handup reachable at `https://<your public IP>`
through your router, with a free Let's Encrypt certificate, so a browser
trusts it with no certificate warning:

```sh
handup remote direct
handup pair
```

The command checks your router (NAT-PMP, PCP or UPnP) and public IPv4 address.
If IPv4 cannot work (carrier-grade NAT, a second router, a router without port
opening) and the computer has its own IPv6 address that the internet can see, it
uses that instead, at `https://[<IPv6>]`; otherwise it refuses with a hint. It
shows the risk warning and a notice
that Let's Encrypt publishes the certificate in Certificate Transparency logs,
so your IP address becomes publicly listed as an HTTPS server, then asks
**[y/N]** (`--yes` skips). Over IPv4 the daemon forwards router ports 443 and 7467
and renews the certificate and the port leases on its own. Over IPv6 nothing is
forwarded: the daemon asks the router to let the ports in, and most home routers
ignore that, so allow TCP 443 and 7467 to this computer in the router's IPv6
firewall settings. IPv6 needs `remote.port` set to 443, and only browsers with
IPv6 can open the address. Anyone on the internet
can reach the page, so keep pairing codes private; a device still needs a
paired token. If your provider changes your public IP, the inbox shows **Your
public address changed** and browsers must pair again. Over IPv4, a browser on the home
Wi-Fi needs router NAT loopback; if the link fails there, try mobile data. If
the computer runs a firewall (ufw, firewalld, Windows or macOS firewall), let in
TCP ports 7466 and 7467 first (`sudo ufw allow 7466/tcp && sudo ufw allow 7467/tcp`),
or the certificate check fails.
`handup remote off` turns it off and removes the router mappings. See
[Direct mode](remote.md#automatic-setup) for details.

## On your network without Tailscale

Manual direct mode listens on a network address over TLS with a self-signed
certificate. Anyone who can reach the port and gets a device token can approve
what your agents do, including running commands on your computer. Prefer
[Tailscale](#tailscale-recommended). Do not forward this port from your router
yourself; for internet access use the automatic setup above.

1. Find the computer's network address (for example `192.168.1.20`) and set
   these keys in this order. handup rejects `remote.mode direct` before
   `accept_risk` and TLS are on, and a network `remote.bind` before TLS is on:

   ```sh
   handup config set remote.direct.accept_risk true
   handup config set remote.tls.enabled true
   handup config set remote.bind 192.168.1.20
   handup config set remote.mode direct
   systemctl --user restart handup.service   # macOS: see above
   ```

   With no `remote.tls.cert` and `remote.tls.key`, handup creates a self-signed
   certificate for `localhost`, `127.0.0.1` and the bind address, and reuses it
   after restarts. At start the daemon prints the listening address, the
   certificate's SHA-256 fingerprint and a risk warning; `handup doctor`
   reports the same warning.
2. Pair with `handup pair` (or `--scope view` for read-only). The link looks
   like `https://192.168.1.20:7466/pair#code=…&fp=…`.
3. Open the link on the other device. The browser warns that the certificate
   is not trusted. Compare its SHA-256 fingerprint (in the browser's certificate
   details) with **Expected certificate fingerprint** on the handup page and
   with the fingerprint the daemon printed. Continue only if they match, then
   press **Pair**.

The other device must reach ports 7466 and 7467 on the computer; allow them in
the computer's firewall for your local network only. Every handup screen shows
the risk warning as a red banner while direct mode is on. To use your own
certificate, set `remote.tls.cert` and `remote.tls.key`; see
[Direct mode](remote.md#direct-mode-not-recommended).

## Relay

The [relay](relay.md) does not serve the web inbox. `handup pair --relay`
links pair only in the Android app; a browser that opens one does not pair.

## Manage paired browsers

```sh
handup devices list               # every paired browser and phone
handup devices scope ID view      # make one read-only
handup devices disable ID         # pause it without unpairing
handup devices revoke ID          # unpair it now
```

A revoked browser shows **Device not paired** and needs a new `handup pair`.
To stop serving the web inbox, run `handup remote off`; paired browsers stay
paired. See [Managing devices](remote.md#managing-devices).

## Troubleshooting

| You see | Fix |
| --- | --- |
| `handup web UI files are missing` (HTTP 503) | Reinstall handup v0.1.2 or later, or set `remote.web_dir` to your installed web inbox files. `handup doctor` shows the same warning in its `web-ui` row, or the folder it found |
| `host not allowed` | Open the address from the pairing link, or set `remote.public_url` for your own host name |
| **Device not paired** | Run `handup pair` again: each link works once, for 2 minutes |
| The page does not load | Run `handup doctor` on the computer: the `remote` row warns if Tailscale is missing/disconnected or nothing answers on the tailnet port. Check Tailscale on both devices (`tailscale status`); in direct mode, check the firewall allows ports 7466 and 7467 (automatic direct mode: its `direct` row shows what is stuck; on the home Wi-Fi it needs router NAT loopback, so try mobile data); in tunnel mode, check the tunnel is running and forwards to `127.0.0.1:7466` |
| `handup pair` answers that remote access is off | Run `handup remote tailscale` (or `handup remote tunnel --quick` without Tailscale), then `handup pair` |
| `handup pair` says it is waiting for the Cloudflare quick tunnel | The daemon is still starting `cloudflared`; retry in a few seconds. If it never comes up, run `handup doctor`: its `cloudflared` row fails when the program is not found (see [Install cloudflared](remote.md#install-cloudflared)), and its `tunnel` row warns while the daemon has no tunnel URL. Then check the daemon log |
| A quick tunnel's link stopped working after a restart | The address changes on every daemon restart; run `handup pair` and pair the browser again |
| HTML and file previews don't load through a tunnel | Add `--preview-url` for a tunnel that forwards to `127.0.0.1:7467` |
| `handup pair` says remote access is waiting for Tailscale | Connect Tailscale on the computer (`sudo tailscale up` on Linux, or open the Tailscale app elsewhere), then retry pairing. With Tailscale mode enabled and no `remote.bind`, the daemon keeps serving locally and binds the remote listener automatically; no handup restart is needed |
