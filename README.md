# claude-mac-instances

Run a second, fully independent copy of the **official Claude Desktop app** on
macOS, signed in to a different Claude account, side by side with the first.

The result is two ordinary Mac apps:

| | Original | Second app |
|---|---|---|
| App | `/Applications/Claude.app` (untouched) | `~/Applications/Claude 2.app` |
| Data | `~/Library/Application Support/Claude` | `~/Library/Application Support/Claude 2` |
| Icon | orange | blue |
| Dock, Cmd-Tab, Spotlight | own entry | own entry |

Both are the real Claude Desktop app. This is not a wrapper, a web view, an
account switcher or an API client. The second app is a copy of the
installed `Claude.app` with its own name, bundle identifier, icon and data
folder. It keeps itself up to date with the original.

> Unofficial. Not affiliated with or endorsed by Anthropic. "Claude" is a
> trademark of Anthropic PBC. No Anthropic binaries are included here; the
> copy is built locally from the Claude app you already have.

## Requirements

- macOS 13 or later on Apple Silicon. Tested on macOS 27.3 beta with Claude
  Desktop 7.37095.0.
- The official Claude Desktop app in `/Applications/Claude.app`.
- An APFS disk (standard on every modern Mac), so the copy is an APFS clone
  that costs almost no disk space.
- Nothing else. The tool uses only programs that ship with macOS (`bash`,
  `codesign`, `PlistBuddy`, `iconutil`, `osascript`). No administrator
  rights, no Xcode, no Homebrew.

## Install

```bash
git clone https://github.com/johstn8/claude-mac-instances.git
cd claude-mac-instances
./claude-instance install
```

This creates `~/Applications/Claude 2.app` in a few seconds. Options:

```text
--name NAME      App name                (default: "Claude 2")
--dest DIR       Install folder          (default: ~/Applications)
--hue DEGREES    Icon hue shift, 0-359   (default: 210, blue)
--data-dir DIR   Data folder             (default: ~/Library/Application Support/NAME)
--sign IDENTITY  auto, - (ad-hoc) or a code signing identity name
--source APP     Official Claude app     (default: /Applications/Claude.app)
```

Example: `./claude-instance install --name "Claude Work" --hue 150` gives a
green "Claude Work" app.

### Signing

The copy must be re-signed because its `Info.plist` changes. With
`--sign auto` (the default) the tool uses your **Apple Development** identity
if you have one (any free Apple ID signed in to Xcode has one), otherwise an
ad-hoc signature.

- **Apple Development (recommended):** macOS asks once for keychain access
  and for privacy permissions, and remembers them across updates.
- **Ad-hoc:** works the same, but every rebuild after a Claude update produces
  a new code identity, so macOS asks again for keychain access, and privacy
  permissions such as Screen Recording or Accessibility must be granted again.

## First start and sign-in

1. Open **Claude 2** from Spotlight, Launchpad or Finder.
2. macOS asks: *"Claude 2 wants to use your confidential information stored in
   'Claude Safe Storage' in your keychain."* Enter your login password and
   choose **Always Allow**. (This is the key Claude uses to encrypt its local
   data. See [Limitations](#limitations).)
3. Sign in with your second account. Sign-in opens in Apple's sign-in window
   inside Claude 2, so it works whichever Claude app was opened last. Only if
   that window fails does Claude fall back to your browser. The browser then
   hands the sign-in back through a `claude://` link, which goes to the Claude
   app opened most recently, so in that case quit and reopen Claude 2 first.

Both apps stay signed in across restarts and reboots.

## Usage

Use the two apps like any other apps: keep both in the Dock, switch with
Cmd-Tab, quit either one without affecting the other. Opening an app that is
already running brings its window to the front.

```bash
./claude-instance status      # versions, signatures, running state
./claude-instance update      # rebuild the second app now (normally automatic)
```

### Updates

Update the original Claude as usual (it updates itself). The second app checks
the original's version every time it starts and, if it changed, rebuilds
itself from it before launching (about 3 seconds, once per update). Don't use
"Check for Updates" inside the second app. It cannot update itself directly
(see [Limitations](#limitations)).

If you update this repository, run `./claude-instance update` once so the
second app picks up the new version of the tool.

## Uninstall

Quit the second app, then:

```bash
./claude-instance uninstall           # app to the Trash, keeps its data
./claude-instance uninstall --purge   # also moves its data folder and caches to the Trash
```

The original Claude app, its data and its keychain item are never touched. To
remove the keychain permission granted to the second app, open Keychain Access,
select "Claude Safe Storage" > Access Control, and remove "Claude 2".

## What is separate and what is shared

Separate per app: account and sign-in, conversations, projects, settings,
local storage and cookies, MCP servers (`claude_desktop_config.json`),
desktop extensions, Cowork VM and files, Claude Code binaries and Code-tab
sessions, macOS permissions, notification settings, login item, preferences.

Shared:

- The Keychain item "Claude Safe Storage" (encryption key only, see below).
- Diagnostic logs in `~/Library/Logs/Claude`.
- Claude Code's own config folder `~/.claude` (hooks, CLI history). To
  separate it, set `CLAUDE_CONFIG_DIR` in the second app's Claude Code
  environment settings.
- Everything else of your macOS user account. Both apps run as the same
  user, so this is organisational separation, not a security boundary.

## Limitations

These were investigated on Claude 7.37095.0 (Electron 45). Details and
reasons are in [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

- **`claude://` links go to the most recently opened Claude.** Claude
  registers itself for the scheme at every start. This affects "Open in
  Claude" links from the web, hand-offs from the Claude Code CLI, connector
  sign-ins that finish in the browser, and sign-in when it falls back to the
  browser. Normal sign-in uses Apple's sign-in window and is not affected. To
  send links to a particular app, quit and reopen it.
- **No Secure Enclave device key.** The original identifies your Mac to
  Anthropic with a hardware key that only Anthropic's signature may use. The
  second app connects without a device ID, so features that reach this Mac
  from claude.ai or the mobile app may be limited in the second app.
- **Shared encryption key.** Electron names its keychain item after the app's
  internal name ("Claude"), which cannot be changed without patching
  integrity-protected Electron files. Both apps therefore use the same key to
  encrypt their *separate* data. Neither app can read the other's data folder
  through Claude.
- **Not available in the second app:** Microsoft Entra / MSAL single sign-on,
  Touch ID passkeys, and passkey or password AutoFill for claude.ai. They
  depend on entitlements tied to Anthropic's team and provisioning profile,
  which only Anthropic's signature can carry. Email, Google and other web
  sign-ins work.
- **Claude in Chrome** pairs with one desktop app at a time: the extension's
  native-messaging host is registered under a fixed name, so the app that
  registered last wins.
- **In-app updates are disabled in effect.** The second app's built-in updater
  checks the update's code signature against the copy's own signature, which
  never matches, so updates are rejected safely and the copy is never
  overwritten. The copy follows the original instead. While a Claude update is
  downloaded but not yet installed in the original, the second app may
  download and discard it in the background.
- **Same menu-bar name and tray icon.** The app menu title and the menu-bar
  icon say "Claude" in both apps, because Electron locates its helper apps by
  that name. The Dock, Cmd-Tab, window list and Spotlight show "Claude 2".
- **Global shortcuts** (such as Quick Entry) work in only one app at a time;
  change the shortcut in one of them.
- **Disk space:** each app downloads its own Claude Code binaries and, if
  Cowork is used, its own Cowork VM (about 10 GB).
- **Enterprise policies** set through MDM for Claude Desktop apply to both
  apps.
- Future Claude versions could change the behaviour this relies on (mainly
  Electron's `--user-data-dir` switch). The original app is unaffected either
  way.

## Troubleshooting

- **Signed in to the wrong account in one app:** sign out in that app, quit
  it, open it again (so it receives `claude://` links), and sign in.
- **The second app asks for keychain access after every Claude update:** it
  is signed ad-hoc. Install with an Apple Development identity
  (`--sign auto` once you have one) to make the permission stick.
- **The second app does not start or looks outdated:** run
  `./claude-instance status` and `./claude-instance update`. Problems of the
  automatic update are logged to `~/Library/Logs/claude-mac-instances.log`.

## How it works

`claude-instance install`:

1. Verifies `/Applications/Claude.app` carries Anthropic's valid signature.
2. Clones it with `cp -c` (APFS copy-on-write, close to 0 bytes on disk).
3. Gives the clone its own bundle identifier, display name and a hue-shifted
   copy of Claude's icon, lowers its claim on file types so the original stays
   the default, and drops the Microsoft SSO URL scheme.
4. Adds a small launcher as the bundle executable. It starts Claude's real
   binary with `--user-data-dir=<its own folder>`, after checking whether the
   copy needs a rebuild.
5. Removes the quarantine flag the clone inherits from a freshly downloaded
   Claude; Gatekeeper would otherwise refuse to open the re-signed copy.
6. Re-signs only the main binary and the outer bundle. Anthropic's frameworks
   and helpers keep their original signatures. Team-bound entitlements are
   removed; `disable-library-validation` is added so the re-signed binary can
   load Anthropic-signed frameworks.

Claude's JavaScript, `app.asar` and Electron framework are not modified.

## Related projects

Reviewed while designing this tool (all MIT licensed):
[cgclark/multi-claude-desktop](https://github.com/cgclark/multi-claude-desktop),
[buck-0x/claude-app-instances](https://github.com/buck-0x/claude-app-instances),
[tschannik/claude-accounts](https://github.com/tschannik/claude-accounts),
[swissgrammie/claude-many](https://github.com/swissgrammie/claude-many),
[AI-Native-Lab/claude-multi-accounts](https://github.com/AI-Native-Lab/claude-multi-accounts).
How they compare is described in [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md#existing-projects).
No code was copied from them.

## License

[MIT](LICENSE)
