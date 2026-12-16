---
title: Install handup from compiled binaries and packages
description: Install handup binaries and desktop packages for Linux, macOS or Windows, plus the Android app. Choose a package, verify downloads, and run handup setup.
sidebar:
  label: Downloads and installation
---
# Downloads and installation

handup ships as compiled binaries and packages from its public release host,
[github.com/gethandup/handup](https://github.com/gethandup/handup/releases).
Downloads are public; you never need the application source, Git, Rust, Make or
an Android SDK.

A handup Personal license is $30 USD one-time plus tax where applicable, sold through Polar (merchant of
record): one person on their own machines, perpetual use and all future released
updates. Polar emails the order confirmation; click **handup license key** under
**Included benefits** to open the key in Polar's customer portal
([Find your key](license.md#find-your-key)). Refunds are available within 30 days of purchase; see the
[Terms](https://gethandup.dev/terms) and [Privacy Policy](https://gethandup.dev/privacy).
No hosted service, unlimited personal support or indefinite development is promised.

Every release works fully for a 14-day trial; then activate your key with
`handup license activate KEY` or **Settings → License**. Activation contacts
gethandup.dev once, after which the license works offline. See
[License and trial](license.md).

If checkout reports too many attempts, wait about a minute before trying again.
The server rejects the attempt before contacting Polar; nothing was charged.

**After installing, run `handup setup`.** It starts handup and connects your
agents; see the [quick start](index.md#quick-start).

## Platforms

| Platform | Package | Status |
| --- | --- | --- |
| Linux x86-64 / ARM64 | install script, Arch package, .deb, .rpm, Alpine .apk, tar.gz | Primary platform. |
| Linux desktop app, x86-64 | AppImage, .deb, .rpm | Beta; needs the CLI daemon installed too. |
| macOS Intel / Apple Silicon | Homebrew cask, tar.gz | Beta; not notarized. |
| macOS desktop app (universal) | .dmg | Beta; not notarized; needs the CLI daemon installed too. |
| Android | APK (sideload) | Beta companion app for the daemon on your computer. |
| Windows x86-64 | PowerShell install script, zip | Beta; CLI and daemon, no background service. |
| Windows desktop app, x86-64 | NSIS installer (.exe) | Beta; not code-signed; bundles the CLI daemon. |
| Self-hosted relay, Linux x86-64 / ARM64 server | tar.gz (from v0.1.7) | Optional; see [Self-hosted relay](#self-hosted-relay). |

There is no iPhone app yet. See [Windows](#windows) for the Windows beta.
Releases from v0.1.2 include the [web inbox](web.md) that iPhone and other
browsers use; v0.1.1 and earlier do not.

## Linux

### glibc distributions (install script)

For glibc-based Linux distributions, such as Debian, Ubuntu, Fedora and Arch.
Alpine uses musl; use the [Alpine APK package](#alpine) instead of this script.

```sh
curl -fsSL https://gethandup.dev/install.sh | sh
```

The script detects your OS and CPU (x86-64 or ARM64), downloads the matching
`handup_<version>_<os>_<arch>.tar.gz`, verifies it against the release
`checksums.txt` (SHA-256) and installs `handup` to `~/.local/bin`. When minisign
is installed and the release has a signature, it verifies that signature first
and refuses to install if it is invalid. Without minisign, or for older releases
without a signature, it prints a note and still checks SHA-256. It never uses
sudo and refuses to install if the checksum is missing or wrong.

| Variable | Default | Purpose |
| --- | --- | --- |
| `HANDUP_INSTALL_DIR` | `~/.local/bin` | Install directory (must be writable). |
| `HANDUP_VERSION` | latest | Release tag to install, e.g. `v0.1.0`. |
| `HANDUP_DESKTOP` | unset | `1` also installs the desktop app, same as `--desktop`. |
| `HANDUP_RELEASES_URL` | `https://github.com/gethandup/handup/releases` | Release host. |

`https://gethandup.dev/install.sh` redirects to the `install.sh` of the latest
release; the script is the same file the release publishes.

To also install the desktop app, pass `--desktop`:

```sh
curl -fsSL https://gethandup.dev/install.sh | sh -s -- --desktop
```

On x86-64 Linux this downloads `handup-desktop_<version>_amd64.AppImage`,
verifies it against `checksums.txt` and installs it as
`handup-desktop.AppImage` next to `handup` (it does not start it). Other CPUs
have no desktop build, so the script installs the CLI and says so.

### Arch Linux

Download `handup-<version>-1-x86_64.pkg.tar.zst` (or `-aarch64`), then:

```sh
sudo pacman -U ./handup-*.pkg.tar.zst
```

It installs the released binary as `/usr/bin/handup`. There is no AUR package.

### Debian and Ubuntu

Download `handup_<version>_amd64.deb` (or `_arm64.deb`) from the release, then:

```sh
sudo apt install ./handup_*.deb
```

### Fedora and RHEL

Download `handup-<version>-1.x86_64.rpm` (or `.aarch64.rpm`), then:

```sh
sudo dnf install ./handup-[0-9]*-1.*.rpm
```

### Alpine

Download `handup_<version>_x86_64.apk` or `handup_<version>_aarch64.apk` from the
release for your CPU. This Alpine APK contains a musl build; the glibc archive
used by the install script does not run on Alpine. It is not signed with an
Alpine key, so verify its checksum first (below), then:

```sh
sudo apk add --allow-untrusted ./handup_*.apk
```

### Desktop app

Download `handup-desktop_<version>_amd64.AppImage` (or the desktop `.deb`/`.rpm`
bundle), then:

```sh
chmod +x ./handup-desktop_*.AppImage && ./handup-desktop_*.AppImage
```

The desktop app is an inbox for the `handup` daemon; install the CLI with one
of the methods above as well. See [desktop](desktop.md).

## macOS

```sh
brew install --cask gethandup/tap/handup
```

The install script above also works on macOS. Builds exist for Intel and Apple
Silicon. Add `--desktop` to also install the desktop app (below). The binary is not notarized: the cask removes the download quarantine
flag for you.

### Desktop app

Download `handup-desktop_<version>_universal.dmg` (Intel and Apple Silicon),
open it and drag **handup** to Applications. The app is not notarized, so macOS
blocks the first open: remove the download quarantine flag once, then open it
normally:

```sh
xattr -dr com.apple.quarantine /Applications/handup.app
```

`install.sh --desktop` does this for you: it verifies the `.dmg` against
`checksums.txt`, copies **handup.app** to `/Applications` (or `~/Applications`
when `/Applications` is not writable) and prints the `xattr` command, without
opening the app.

Install the CLI as well (above); daemon notification banners on macOS need the
desktop app. See [desktop app on macOS](desktop.md#macos).

## Windows

Windows x86-64 is a beta. Each release has the desktop installer
`handup-desktop_<version>_amd64-setup.exe` and the CLI zip
`handup_<version>_windows_amd64.zip`; check them against `checksums.txt` like
the other downloads.

### PowerShell install script

In Windows PowerShell 5.1 or PowerShell 7:

```powershell
irm https://gethandup.dev/install.ps1 | iex
```

The script installs the CLI zip for your account only, with no administrator
prompt: it downloads `handup_<version>_windows_amd64.zip`, verifies it against
the release `checksums.txt` (SHA-256; also the release signature when minisign
is on `PATH`), unblocks `handup.exe`, unpacks it and the `share` folder
(the [web inbox](web.md)) to `%LOCALAPPDATA%\Programs\handup` and adds that
folder to your user `PATH`. Open a new terminal to pick up the `PATH`. When run
interactively it asks whether to also install the desktop app; that runs
`handup-desktop_<version>_amd64-setup.exe` after the same checksum check, so
SmartScreen can still ask once (see [Windows security warnings](#windows-security-warnings)).
Re-running it upgrades in place.

Set variables before the command, for example
`$env:HANDUP_VERSION = "v0.1.16"; irm https://gethandup.dev/install.ps1 | iex`:

| Variable | Default | Purpose |
| --- | --- | --- |
| `HANDUP_INSTALL_DIR` | `%LOCALAPPDATA%\Programs\handup` | Install directory. |
| `HANDUP_VERSION` | latest | Release tag to install, e.g. `v0.1.16`. |
| `HANDUP_DESKTOP` | ask | `1` installs the desktop app without asking, `0` skips it. |
| `HANDUP_RELEASES_URL` | `https://github.com/gethandup/handup/releases` | Release host. |

Or download the assets yourself from the [Windows downloads page](https://gethandup.dev/downloads?platform=windows)
or the [public release](https://github.com/gethandup/handup/releases/latest).
Do not run `install.sh` in PowerShell, Git Bash, MSYS or Cygwin: that script is
for Linux and macOS. Inside WSL, use the Linux instructions for your distribution.

### Desktop app

Run `handup-desktop_<version>_amd64-setup.exe`. It installs for your account
only (no administrator prompt) to `%LOCALAPPDATA%\handup`, adds a Start menu
entry and bundles `handup.exe` next to the app; the app starts the daemon on
launch. The installer is not code-signed, so Windows warns before the first
run; see [Windows security warnings](#windows-security-warnings).
Uninstall from Settings › Apps. See [desktop app](desktop.md) for what is
not supported on Windows yet.

### CLI

To install by hand instead of with the script above, unzip
`handup_<version>_windows_amd64.zip`, put `handup.exe` on your `PATH`
(or add `%LOCALAPPDATA%\handup` from the desktop install), keeping the `share`
folder beside `handup.exe` (it holds the [web inbox](web.md)), then start the
daemon in its own terminal unless the desktop app is running:

```powershell
handup serve
```

`handup ask` also starts it on demand (`daemon.autostart`). There is no
background service: `handup service install` is not supported on Windows; to
start handup at logon, run `handup serve` from a Task Scheduler logon task.
The terminal inbox (`handup inbox`) works; `handup ui` opens the desktop app
when `handup-app.exe` is next to `handup.exe` or on `PATH`.

Windows has no Unix socket: the CLI reaches the daemon on its loopback listener
(`daemon.listen`, default `127.0.0.1:7465`) with the bearer token in handup's
per-user state directory (`%APPDATA%\handup\data` unless `HANDUP_STATE_DIR` is
set). handup gives its data and state directories and the token an owner-only
ACL (you, SYSTEM and Administrators), repairs one it owns that other accounts
can read, and refuses to start on such a directory owned by someone else;
`handup doctor` reports whether they are private. Locking the ACL needs no
administrator rights: run `handup serve` from a normal, unelevated terminal.
Only one Windows user per
machine can run the daemon on the default port; give others a different
loopback `daemon.listen`, such as `127.0.0.1:7466`. The configuration file is
`%USERPROFILE%\.config\handup\config.yaml`. handup uses `HOME` when set and
falls back to `%USERPROFILE%`, so `handup setup`, `handup integrate` and
`handup skill install` work in a plain Windows session. The omp extension also
works on Windows: see [omp](agents/omp.md#optional-native-bridge-extension).

### Windows security warnings

handup's Windows builds are not code-signed, so Windows treats them as coming
from an unknown publisher. None of these steps need an administrator account.

1. **Check the download first.** In PowerShell, in the download folder:

   ```powershell
   Get-FileHash .\handup-desktop_<version>_amd64-setup.exe -Algorithm SHA256
   ```

   The hash must match that file's line in the release's `checksums.txt`
   (case does not matter). If it doesn't, delete the file and download it again.
2. **SmartScreen** shows "Windows protected your PC" and "Unknown publisher"
   when you open the installer: choose **More info**, then **Run anyway**. It
   asks once per downloaded file.
3. **CLI zip:** Windows marks files from a downloaded zip as coming from the
   internet. If Windows blocks `handup.exe`, unblock the zip before extracting:
   right-click it › **Properties** › **Unblock**, or run
   `Unblock-File .\handup_<version>_windows_amd64.zip`.
4. **Smart App Control** (Windows 11, Windows Security › App & browser control)
   blocks unsigned apps outright, with no **Run anyway**. If it is **On**,
   Windows will not run the Windows build; use handup inside
   [WSL](#linux) with the Linux instructions instead.
5. **Antivirus** may quarantine a new unsigned binary. Restore it from the
   antivirus's quarantine only if its hash matches `checksums.txt`.

### Known issues in v0.1.10 and earlier

These Windows bugs are fixed for the next release. Until you can upgrade:

- `handup serve` in a normal terminal fails with icacls exit 1300 while
  locking down its data folder. Run it from an administrator terminal.
- Requests with file previews, or text previews too large to send inline,
  fail with "Access is denied", as do `handup config set`, `handup remote`
  and changes saved in Settings. Edit `config.yaml` (above) directly instead:
  the daemon applies a saved file without a restart.
- `handup setup`, `handup integrate` and `handup skill install` need `HOME`
  set: run `$env:HOME = $env:USERPROFILE` first in PowerShell.
- The omp extension cannot reach the daemon (it looks for a Unix socket).
  Connect omp through MCP instead: `handup integrate mcp --client omp`
  (with `HOME` set as above).
- `handup ask`, `handup mcp`, `handup wait` and other commands that start the
  daemon on demand hang when their output is captured by a pipe, as in an
  agent's shell or a script, and `handup ui` does the same when it launches
  the desktop app. The background daemon keeps the pipe open, so the command
  never finishes. Start the daemon first so nothing has to start it: run
  `handup serve` in its own terminal, or open the desktop app.

## Android

Download `handup-android_<version>_arm64.apk` on the phone, allow your browser
to install unknown apps when Android asks, and open it. To pair it, turn on
remote access on the computer with `handup remote tailscale`, then run
`handup pair`. The app then updates itself; see
[Updates](#updates) and [mobile](mobile.md#install-android).

## Self-hosted relay

From v0.1.7, releases also include the optional
[end-to-end encrypted relay](relay.md) for your own Linux server:
`handup-relay_<version>_linux_amd64.tar.gz` or
`handup-relay_<version>_linux_arm64.tar.gz`. Choose the server's architecture,
not this computer's. Each is a static (musl) build with the `handup-relay`
binary, `LICENSE` and `THIRD_PARTY_NOTICES.md`; verify it like any other
download (below). The website's downloads page lists them under **Self-hosted
relay (Linux server)**. You need a relay only when a phone cannot reach your
computer over Tailscale or a [tunnel](remote.md#tunnel-mode); see [relay setup](relay.md#run-a-relay).

## Verify a download

Every release publishes `checksums.txt` with SHA-256 sums for the downloads.
Signed releases also publish `checksums.txt.minisig`. Install
[minisign](https://jedisct1.github.io/minisign/), put both files next to your
download, and verify the signature before checking the checksum:

```sh
curl -fsSLO https://github.com/gethandup/handup/releases/latest/download/checksums.txt
curl -fsSLO https://github.com/gethandup/handup/releases/latest/download/checksums.txt.minisig
minisign -Vm checksums.txt -P RWRmxfwgJLzyYHvZKxoWSd44lp0rN3pUKD4HVPJIfwntmiIFFWDPW8V/
sha256sum -c --ignore-missing checksums.txt          # Linux
shasum -a 256 --ignore-missing -c checksums.txt      # macOS
```

For an older release, replace `latest/download` with `download/<tag>`. The
install script and Homebrew cask verify checksums for you.

## After installing

```sh
handup setup           # service, every detected agent, agent skill; --dry-run previews
handup doctor --json
```

`handup setup` runs `handup service install`, `handup integrate all` and
`handup skill install`; see [first-run setup](cli.md#first-run-setup). See
[agent setup](agents/mcp.md) to configure one agent at a time.

To decide from a phone, iPhone or another computer, pair it over Tailscale
(or a [tunnel](remote.md#tunnel-mode)):
see [remote access](remote.md) for the Android app and
[use handup in a browser](web.md) for the web inbox (included from v0.1.2).

## Updates

handup checks for a newer release once a day. Every update is a new binary
release; see the [changelog](https://github.com/gethandup/handup/releases).
Update files are verified against the release signatures before anything is
installed. The check reads a small public file at gethandup.dev, which forwards
to GitHub Releases (the app asks GitHub directly if gethandup.dev does not
answer); it sends only the handup version.

- Desktop app: **Settings → Updates**, on by default. Linux AppImage and macOS
  installs download and install in the background, never during a Run, then
  offer **Restart to update**. On Windows the installer runs when you press
  **Restart to update** or quit the app. Linux `.deb` and `.rpm` installs, and
  every install with automatic updates off, show **Install vX.Y.Z**; the system
  asks you to authorize it. **Check now** looks immediately. To update by hand,
  install the newer AppImage, package or `.dmg` over the old one; on Windows,
  quit the app and run the newer installer.
- Android app: **Settings → Updates**, on by default. The first time, Android
  asks you to allow handup to install unknown apps; press **Allow installing
  updates**. After that the app downloads the update and installs it once you
  leave the app (the app restarts). To keep [Obtainium](https://obtainium.imranr.dev)
  in charge instead, turn automatic updates off. You can also install the newer
  APK by hand over the old one.
- Command line, install script: run `handup update` (`--check` only reports,
  `--json` prints JSON). It replaces itself, keeps the previous binary as
  `handup.backup.<date>` (newest three kept), restores it if the new binary
  fails to start, and restarts the daemon's user service. Re-running the
  one-liner still works; it upgrades only when the release is newer by SemVer
  precedence (a prerelease such as `v1.2.0-rc.1` is older than `v1.2.0`). To let
  the daemon do it when idle, run `handup config set updates.auto_install true`.
- Debian/Fedora/Alpine/Arch packages and Homebrew: `handup update` prints the
  command (`sudo apt install ./<file>`, `brew upgrade --cask handup`, …) and
  exits 7. Install the newer package file the same way, or run
  `brew upgrade --cask handup`.
- Windows CLI installed with `install.ps1`: run the `irm … | iex` command again;
  it upgrades in place (and prints "Already up to date" when current).
- The CLI bundled with the desktop app is updated with the app.
- Self-hosted relay: replace the `handup-relay` binary with the newer archive's
  and restart the relay.

The daemon posts one "update available" notice in the inbox per version. A
failed automatic update gives one notice per failed version; the details are in
**Settings → Updates** and `handup doctor`. After an app update, a **What's
new** card shows the release notes. Turn the daemon's check off with
`handup config set updates.check false`; see [privacy](https://gethandup.dev/privacy).
Crash reports are separate and opt-in: the daemon asks before sending one
(`crash_reports.auto_send`, off by default).

After updating the binary by hand (`handup update` already restarts the
daemon's user service):

1. Restart the daemon so it loads the new executable:
   `systemctl --user restart handup.service` on Linux, or
   `launchctl kickstart -k "gui/$(id -u)/com.handup.daemon"` on macOS.
   For a manually started daemon, stop it and run `handup serve --foreground`
   again. There is no `handup service restart` command.
2. Reapply the current integration with `handup integrate all` (or your chosen
   agent target) and refresh the bundled skill with `handup skill install`.
3. Restart your agent sessions and their handup MCP servers so they load the
   new binary and integration configuration; close and reopen the desktop app.
4. Run `handup doctor --json` and `handup version` to check the updated setup.


## Uninstall

Install script:

```sh
handup uninstall
```

or, without a working binary,
`curl -fsSL https://github.com/gethandup/handup/releases/latest/download/uninstall.sh | sh -s -- --yes`.
Both remove the binary from `~/.local/bin` (or `HANDUP_INSTALL_DIR`) plus
installer backups. Configuration and data are kept.

Packages: `sudo pacman -R handup`, `sudo apt remove handup`, `sudo dnf remove handup`,
`sudo apk del handup`, `brew uninstall --cask handup`. Run `handup service uninstall`
first if you installed the user service. Windows: uninstall the desktop app from
Settings › Apps. For the CLI, delete the folder `install.ps1` used
(`%LOCALAPPDATA%\Programs\handup`, or `HANDUP_INSTALL_DIR`) and remove it from
your user `PATH`, or delete the unzipped `handup.exe`.

## Source and documentation

The application source stays private. Buying a personal license does not grant
repository access or application-source modification rights. Public usage
documentation, machine contracts and [agent instructions](agents/skill.md) are
distributed separately from the application repository.

Some integrations and web assets necessarily include readable scripts; that is
not publication of the complete application source. Third-party components
retain their licenses, and distribution must satisfy their notice and any
applicable source-offer requirements. Their license texts ship as
`THIRD_PARTY_NOTICES.md`: in every CLI and relay archive, at
`/usr/share/doc/handup/THIRD_PARTY_NOTICES.md` from the Linux packages, and as a
bundled resource of the desktop app.
