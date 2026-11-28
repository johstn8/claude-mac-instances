# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses
[Semantic Versioning](https://semver.org/). Git commit messages contain only
the version number; this file holds the descriptions.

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

[0.1.0]: https://github.com/johstn8/claude-mac-instances/releases/tag/v0.1.0
