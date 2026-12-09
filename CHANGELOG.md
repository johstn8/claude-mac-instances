# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses
[Semantic Versioning](https://semver.org/). Git commit messages contain only
the version number; this file holds the descriptions.

## [1.0.3] - 2026-12-09

### Fixed

- After the Claude update to 18.57950.1, the second app no longer started:
  it quit silently right after a click. That Claude version added the
  entitlement `com.apple.developer.associated-domains`, which requires
  Anthropic's provisioning profile. macOS refused the re-signed binary ("No
  matching profile found") and killed it at launch. The tool now removes
  every `com.apple.developer.*` entitlement, so new ones in later Claude
  versions cannot cause this again, and stops the build if a profile-bound
  entitlement is left.

### Changed

- Limitations: passkey and password AutoFill for claude.ai are not available
  in the second app.

## [1.0.2] - 2026-11-28

### Fixed

- A copy built from a freshly downloaded Claude, which still carries macOS's
  quarantine flag, inherited that flag, and Gatekeeper refused to open the
  re-signed copy. The tool now removes the flag from the copy it builds.
- `install` now refuses a name whose bundle identifier is already used by
  another installed app. For example, "Claude 2" and "Claude-2" both give
  `local.claude-mac-instances.claude-2`, so the two apps would share
  preferences and permissions.
- LICENSE contains only the MIT licence text, so GitHub recognises it. The
  trademark notice stays in the README.

### Changed

- When the original Claude has been moved, the update error says to
  reinstall the copy with `--source`.

## [1.0.1] - 2026-11-28

Checked with a second account signed in.

### Changed

- The README and docs/ARCHITECTURE.md explain that sign-in uses Apple's
  sign-in window inside the app, so it works whichever Claude app was opened
  last; `claude://` links only matter for deep links and the browser
  fallback.

### Added

- Limitation: the second app cannot use the Mac's Secure Enclave device key
  and connects Claude's remote-tools bridge without a device ID.
- Verification notes: sign-in, staying signed in after a restart without a
  new keychain prompt, Cowork's virtualization check and the Claude Code
  download in the second app.

## [1.0.0] - 2026-11-28

First stable release. Verified with Claude Desktop 7.37095.0 on macOS 27.3
beta (Apple Silicon).

### Added

- Troubleshooting section in the README.
- Extended verification notes in docs/ARCHITECTURE.md.

## [0.2.0] - 2026-11-28

### Added

- Strict checks of the data folder (never the original's folder, inside it,
  one of its parents, `/`, the home folder or other top-level folders) at
  install, rebuild and `uninstall --purge`.
- App names containing `/`, `:` or a leading dot are refused.
- The original is also found in `~/Applications/Claude.app`.
- `install` explains the one-time keychain prompt and the sign-in step.

### Changed

- Launch-time sync reads only the two version numbers when nothing changed
  (about 0.2 s per launch).
- Code signing errors are shown; errors during launch-time sync are written
  to `~/Library/Logs/claude-mac-instances.log`.
- A failed icon generation no longer stops a build; the copy keeps Claude's
  icon.
- A rebuild re-checks the version after waiting for another build.

### Fixed

- `--app PATH` now refers to exactly that app. Before, a path that was not a
  copy fell back to the default copy, so `uninstall --app` or `update --app`
  with a wrong path acted on "Claude 2".
- Plist reads of a missing `Info.plist` returned PlistBuddy's message as a
  value, which let the "not created by this tool" check pass for bundles
  without an `Info.plist`.
- `--data-dir /` was silently replaced by the default folder instead of
  being refused.

## [0.1.0] - 2026-11-28

### Added

- `claude-instance install`: builds a second Claude Desktop app from the
  installed `/Applications/Claude.app` as an APFS clone with its own bundle
  identifier, display name, data folder and hue-shifted icon, and installs it
  to `~/Applications`.
- Launcher that starts Claude's own binary with `--user-data-dir`, so every
  kind of launch (Dock, Spotlight, Finder, login item, links) uses the
  second app's data folder.
- Automatic sync: at each start the second app rebuilds itself from the
  original when the original's version has changed.
- Re-signing of only the main binary and the outer bundle, with team-bound
  entitlements removed and library validation relaxed; Apple Development
  identity used automatically when available, ad-hoc otherwise.
- The second app keeps the `claude://` scheme for its own sign-in, drops the
  Microsoft SSO scheme, and never becomes the default handler for Claude's
  file types.
- `claude-instance update`, `status` and `uninstall` (`--purge` moves the
  data to the Trash).
- Documentation: README and docs/ARCHITECTURE.md with the investigation of
  Claude Desktop's internals, alternatives and existing projects.

[1.0.3]: https://github.com/johstn8/claude-mac-instances/compare/v1.0.2...v1.0.3
[1.0.2]: https://github.com/johstn8/claude-mac-instances/compare/v1.0.1...v1.0.2
[1.0.1]: https://github.com/johstn8/claude-mac-instances/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/johstn8/claude-mac-instances/compare/v0.2.0...v1.0.0
[0.2.0]: https://github.com/johstn8/claude-mac-instances/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/johstn8/claude-mac-instances/releases/tag/v0.1.0
