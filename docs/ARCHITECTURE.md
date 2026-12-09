# Architecture

This document records how Claude Desktop behaves on macOS, the options that
were evaluated, and why `claude-instance` works the way it does. Findings are
from Claude Desktop 7.37095.0 (Electron 45.3.3, Chromium 156) on macOS 27.3
beta, Apple Silicon, inspected on 2026-11-28.

## Goal and constraints

Two copies of the real Claude Desktop app, each signed in to its own account,
running at the same time, each with its own Dock icon, Cmd-Tab entry and
Spotlight entry. The original installation must stay untouched, no tokens may
be handled, and the solution should be as small as possible.

## How Claude Desktop is built

| Aspect | Finding |
|---|---|
| Bundle | `/Applications/Claude.app`, `com.anthropic.claudefordesktop`, arm64, Developer ID `Anthropic PBC (Q6L2SF6YDW)`, notarized, hardened runtime |
| Runtime | Electron 45.3.3. Main code in `Resources/app.asar`, second archive `ion-dist.asar` |
| Electron fuses | cookie encryption **on**, embedded asar integrity validation **on**, only-load-app-from-asar **on**, run-as-node / `NODE_OPTIONS` / inspect arguments **off** |
| Data folder | Electron `userData` = `~/Library/Application Support/<app name>`; app name = `productName` "Claude" from `app.asar/package.json` |
| Single instance | `app.requestSingleInstanceLock()` per data folder; a second process on the same folder hands over and quits |
| Entitlements | apple-events, allow-jit, audio-input, bluetooth, camera, print, usb, location, photos, **virtualization** (Cowork VM), plus team-bound `application-identifier`, `team-identifier`, `keychain-access-groups` (WebAuthn/Touch ID, Microsoft identity, Secure Enclave device key) and, since 18.57950, `associated-domains` (`webcredentials:claude.ai`), backed by `embedded.provisionprofile` |
| URL schemes | `claude://` (deep links, fallback for sign-in callbacks) and `msauth.com.anthropic.claudefordesktop://` (Microsoft SSO) |
| Sign-in | `ASWebAuthenticationSession` (Apple's sign-in sheet) for `/sso/authorize`. The sheet hands the `claude://` callback straight back to the app that opened it, without Launch Services. Only if the sheet is unavailable or fails does Claude fall back to the system browser, whose `claude://` callback is routed by Launch Services |
| Updates | Electron `autoUpdater` (Squirrel.Mac, JSON feed). Squirrel only installs an update whose code signature satisfies the running app's designated requirement |
| Keychain | Chromium `OSCrypt` item, service "Claude Safe Storage", account "Claude Key"; encrypts cookies and stored tokens |
| Helpers | `Claude Helper (*)` apps (Electron), `Contents/Helpers/*` (disclaimer, chrome-native-host, app-cu-helper, …), native Node modules in `app.asar.unpacked` (Cowork VM via Virtualization.framework, computer use, node-pty) |

### Ways to relocate the data folder

- **`--user-data-dir=<dir>`** (Chromium switch, handled by Electron): honoured.
  Claude's code knows about it (its reset-app-data logic checks for the switch)
  and does not include it in its list of refused command-line switches
  (`remote-debugging-*`, `host-rules`, `disable-web-security`, …).
- **`CLAUDE_USER_DATA_DIR`** environment variable: present in the code but
  deleted from the environment at startup in signed builds unless a signed
  developer token is present. Not usable.
- Changing the app name (`productName` in `app.asar`): would move the data
  folder, logs and keychain item. **Blocked**: Electron 45 stores a SHA-256
  digest of the `ElectronAsarIntegrity` dictionary inside the Electron
  Framework binary (`__DATA_CONST,__asar_integrity`). Editing `app.asar`
  requires editing `Info.plist`'s integrity hash, which then fails that digest
  check (`FATAL: Failed to get integrity for validatable asar archive`). Fixing
  it would mean patching and re-signing the Electron Framework and every
  helper. Rejected as too invasive.

With `--user-data-dir`, everything Claude keeps per account (cookies,
`config.json` tokens, conversations cache, MCP config, extensions, Cowork VM
bundle, Claude Code binaries, Code-tab sessions, scratch workspaces) lives in
the chosen folder. Logs stay in `~/Library/Logs/Claude` (Electron's `logs`
path follows the app name), and Claude marks the launch as "userData
relocated", which only disables Claude in Chrome's *local pairing* for
enterprise hybrid deployments.

## Why a full copy is needed

| Approach | Separate Dock icon | Problem |
|---|---|---|
| Launcher app running the original with `--user-data-dir` (buck-0x, tschannik, swissgrammie) | No | The running process belongs to `Claude.app`: same name, icon and bundle ID in the Dock and Cmd-Tab; notifications, permissions and URL handling are shared |
| Unmodified clone (valid Anthropic signature) | Same icon | Same bundle ID: launching it from the Dock without arguments opens the *original's* data folder |
| Clone with its own bundle ID, re-signed (this tool, cgclark) | **Yes** | Needs re-signing; see below |
| Swapping sign-in files between folders (AI-Native-Lab) | n/a | Copies authentication cookies and tokens; ruled out by the project's rules |

macOS identifies a running app by the bundle its executable lives in, so a
distinct Dock tile requires a distinct bundle. Editing that bundle's
`Info.plist` invalidates Anthropic's signature, so the copy is re-signed.

## The copy

`claude-instance install` produces:

```
Claude 2.app                      APFS clone of Claude.app
└── Contents
    ├── Info.plist                edited (see below)
    ├── MacOS
    │   ├── Claude                Claude's binary, re-signed
    │   └── claude-instance-launcher   new bundle executable (sh)
    ├── Resources
    │   ├── claude-instance       copy of the tool, for self-updating
    │   ├── claude-instance.icns  hue-shifted Claude icon
    │   └── …                     unchanged (app.asar etc.)
    └── Frameworks, Helpers       unchanged, Anthropic signatures intact
```

### Info.plist changes

| Key | Value | Why |
|---|---|---|
| `CFBundleIdentifier` | `local.claude-mac-instances.<name>` | Own identity for Launch Services, Dock, notifications, permissions, preferences, Squirrel |
| `CFBundleDisplayName` | e.g. `Claude 2` | Name in Dock, Cmd-Tab, Spotlight (together with the bundle file name) |
| `CFBundleName` | unchanged `Claude` | Electron derives the helper-app names (`Claude Helper.app`) from it; changing it is fatal at launch |
| `CFBundleExecutable` | `claude-instance-launcher` | Injects `--user-data-dir` for every kind of launch (Dock, Spotlight, Finder, login item, URL) |
| `CFBundleIconFile` / `CFBundleIconName` | new icns / removed | `CFBundleIconName` selects Claude's `Assets.car` icon and would win |
| `CFBundleURLTypes` | keep `claude`, drop `msauth.*` | Deep links and the browser fallback of sign-in can reach the copy; the Microsoft scheme is tied to Anthropic's bundle ID and would compete with the original |
| `CFBundleDocumentTypes` | `LSHandlerRank = Alternate` | The original stays the default for `.dxt`, `.mcpb`, `.skill`, etc.; the copy still accepts dropped files |
| `UTExportedTypeDeclarations` | moved to `UTImportedTypeDeclarations` | Only the original declares Anthropic's file types |
| `LSArchitecturePriority` | `arm64, x86_64` | The launcher is a script; this keeps Launch Services from choosing Rosetta |
| `ClaudeInstance*` | name, data folder, source, hue, signing identity, tool version | Read by the launcher and by `claude-instance` |

`embedded.provisionprofile` is removed (it belongs to Anthropic's bundle ID).

### Signing

Only `Contents/MacOS/Claude` and the outer bundle are re-signed; frameworks
and helpers keep Anthropic's signatures and stay APFS clones (the whole copy
costs about 2 MB of real disk space). Signing uses:

- the original entitlements **minus** `com.apple.application-identifier`,
  `keychain-access-groups` and every `com.apple.developer.*` entitlement
  (such as `team-identifier`, and since Claude 18.57950
  `associated-domains` = `webcredentials:claude.ai`). They require
  Anthropic's provisioning profile. If the copy keeps one, AMFI refuses the
  binary ("No matching profile found") and the kernel kills it at launch
  with SIGKILL, without a crash report. The tool removes the whole
  `com.apple.developer.*` family so that new entitlements of this kind in
  later Claude versions do not break the copy,
- **plus** `com.apple.security.cs.disable-library-validation`, because the
  re-signed main binary has a different (or no) team ID than the
  Anthropic-signed Electron Framework it loads,
- the hardened runtime, kept on so the other runtime protections still apply.

The virtualization entitlement (Cowork) is not restricted and is kept.

Signing identity: `auto` picks an *Apple Development* certificate if present.
Its designated requirement (identifier + certificate) stays the same across
rebuilds, so keychain "Always Allow" and privacy permissions (TCC) survive
Claude updates. Ad-hoc signatures are identified by their code hash, which
changes with every Claude update, so macOS asks again after each rebuild.

### The launcher

```sh
contents="${0%/MacOS/*}"
data_dir="$(PlistBuddy -c 'Print :ClaudeInstanceDataDir' "$contents/Info.plist")"
"$contents/Resources/claude-instance" sync --app "${contents%/Contents}" --quiet || true
exec "$contents/MacOS/Claude" --user-data-dir="$data_dir" "$@"
```

`exec` keeps the process ID Launch Services started, so the running app is
registered as the copy (verified with `lsappinfo`: own bundle ID, foreground
app, native arm64). Because `CFBundleExecutable` is the launcher, every way
of starting the app goes through it.

### Self-update (`sync`)

Squirrel will never install an Anthropic-signed update into the copy (the
signature does not satisfy the copy's designated requirement), which is the
desired safety property: an in-app update can never turn the copy back into a
stock Claude that would open the original's data folder. Instead, on every
start the launcher compares the copy's `CFBundleVersion` with the original's
(two plist reads, about 0.2 s). If they differ and the copy is not running,
it:

1. verifies the original's Anthropic signature (refuses a half-installed
   update),
2. builds a new copy in `~/Library/Caches/claude-mac-instances/build.*`,
   reusing the existing icon and settings,
3. swaps it in with two renames, removes the old copy, re-registers it with
   Launch Services,
4. continues the launch with the new binary.

A lock prevents concurrent builds. Any failure leaves the existing copy in
place and is written to `~/Library/Logs/claude-mac-instances.log`; the launch
continues with the existing copy.

## Interaction between the two apps

| Area | Behaviour |
|---|---|
| Processes | Independent process trees; quitting one does not affect the other |
| Single instance | Per data folder (Electron lock) and per bundle ID (Launch Services): opening a running app activates it |
| Dock / Cmd-Tab | Each is a separate foreground app with its own icon and name |
| Spotlight | Indexed by name and bundle ID (`~/Applications` is indexed) |
| Notifications | Separate bundle IDs: separate permission and grouping |
| Privacy permissions (TCC) | Requested separately by the copy |
| Keychain | Same item "Claude Safe Storage" (name follows the internal app name). The copy needs one "Always Allow"; the item itself is never modified |
| `claude://` | Claude calls `setAsDefaultProtocolClient("claude")` on every start. The most recently started app receives `claude://` links: "Open in Claude" links, Claude Code hand-offs, connector sign-ins that finish in the browser, and sign-in callbacks only when sign-in falls back to the browser. Regular sign-in through Apple's sign-in sheet is not affected |
| Device key | The original identifies this Mac to Anthropic with a Secure Enclave key, which needs the team-bound `keychain-access-groups` entitlement. The copy cannot read it (`SecItemCopyMatching` fails with -34018, `errSecMissingEntitlement`) and connects Claude's remote-tools bridge without a device ID (`device_id none` in the log; the original logs `device_id keyed`) |
| `msauth.*://` | Only the original |
| File types | Original remains the default handler |
| Claude in Chrome | Native-messaging manifest `com.anthropic.claude_browser_extension` points to the app that registered it last |
| Logs | Shared folder `~/Library/Logs/Claude` |
| Claude Code config | `~/.claude` shared unless `CLAUDE_CONFIG_DIR` is set in the copy's settings |
| MDM policies | Read from the fixed domain `com.anthropic.claudefordesktop`: apply to both |
| API identification | The copy still identifies itself as `com.anthropic.claudefordesktop` to Anthropic's API |

## Security

- The original bundle is only read. Its signature is verified before every
  build.
- No authentication data is read, copied or modified. Sign-in happens through
  Claude's own login page.
- The tool refuses to use the original's data folder or name, refuses to
  replace an app it did not create, and refuses to rebuild a running copy.
- No global security setting is changed and no administrator rights are used.
  A clone of a freshly downloaded Claude inherits its quarantine flag, which
  Gatekeeper accepts only with Anthropic's notarized signature. The tool
  removes that flag from the copy it builds, after verifying the original's
  signature; the copy is then treated like any app built locally with Xcode.
- The copy runs with library validation disabled (needed to load
  Anthropic-signed frameworks into a re-signed binary). The other hardened
  runtime protections stay on.
- Both apps run as the same macOS user and can read the same files. For a
  real security boundary between accounts, use separate macOS user accounts.

## Existing projects

Reviewed on 2026-11-28. All exist and are MIT licensed. No code was copied;
the key ideas confirmed by cgclark's project (keep `CFBundleName`, delete
`CFBundleIconName`, keep `claude://` in the copy, re-sign only the outer
layer) were re-verified independently.

| Project | Approach | Assessment |
|---|---|---|
| [cgclark/multi-claude-desktop](https://github.com/cgclark/multi-claude-desktop) (Shell) | APFS clone per instance, own bundle ID and coloured icon, shell launcher with `--user-data-dir`, ad-hoc re-sign without hardened runtime | Closest to this tool and the only one with real per-app Dock icons. Several scripts, a config file, a LaunchAgent watchdog; copies go stale until rebuilt manually; needs Xcode command line tools for icons |
| [buck-0x/claude-app-instances](https://github.com/buck-0x/claude-app-instances) (Shell/Python) | Launcher app that runs the untouched `Claude.app` with `--user-data-dir` | Keeps Anthropic's signature, but all instances share the original's Dock icon, name and bundle ID; its terminal UI also reads Claude's `sessionKey` cookies to show plan usage |
| [tschannik/claude-accounts](https://github.com/tschannik/claude-accounts) (Swift) | Manager app; unmodified clones sharing one bundle ID; LaunchAgent that reclaims `claude://` to route links | Solves link routing, but shared Dock icon and a background agent; more infrastructure than needed here |
| [swissgrammie/claude-many](https://github.com/swissgrammie/claude-many) (Swift) | Manager app starting Claude with `CLAUDE_USER_DATA_DIR` | No longer works: signed builds ignore that variable; also states that Claude has no single-instance lock, which is no longer true |
| [AI-Native-Lab/claude-multi-accounts](https://github.com/AI-Native-Lab/claude-multi-accounts) (Swift) | Menu-bar app that copies sign-in cookies and tokens between folders | Manipulates authentication data; ruled out |

## Verification

Done on the development machine (Claude 7.37095.0, macOS 27.3 beta):

- Copy builds in about 2 seconds and passes `codesign --verify --strict`; the
  original's signature stays valid before and after.
- Launch through Launch Services: `lsappinfo` reports the copy's own bundle
  ID, foreground type and native arm64; the process runs with the copy's
  `--user-data-dir`; the window server lists the window under "Claude 2".
- The copy reaches Claude's sign-in page while the original keeps running.
- Opening the running copy again (by name and by path) activates it without
  starting a second process.
- SIGTERM quits the copy cleanly within a second; the original is unaffected.
- Spotlight finds the copy by name and by bundle ID right after install.
- A simulated version change triggers a rebuild by the launcher, and the copy
  starts afterwards (about 5 seconds in total), both in a scratch folder and
  in `~/Applications`. Rebuilding over an installed copy needs no
  App Management permission.
- Uninstall moves the copy (and with `--purge` its data and preferences) to
  the Trash; the original is unaffected.
- After a launch, the copy owns `claude://`; the original reclaims it when it
  next starts.
- Signing in to a second account in the copy works through Apple's sign-in
  sheet. The two apps then report different account and organization IDs and
  keep separate Code-tab and Cowork session folders.
- After quitting and reopening, the copy is still signed in and macOS does
  not ask for keychain access again.
- In the copy, Cowork's virtualization check passes, and Claude Code (2.1.331)
  downloads and installs into the copy's own data folder.
- Guard rails refuse: the name "Claude", names with `/`, `:` or a leading
  dot, the original's data folder or anything inside or above it, `/` and the
  home folder, replacing or removing apps the tool did not create (with or
  without an `Info.plist`), non-Anthropic source apps, unknown signing
  identities, and invalid hues.

Not verified, because it needs a person using the copy: chats, projects,
artifacts, uploads, connectors, Cowork tasks, Claude Code sessions, MCP
servers and notifications.
