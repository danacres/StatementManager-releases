# Statement Manager — release feed

Installers and auto-update metadata for **Statement Manager**, the FNB bank statement
downloader. Published automatically by the `Release` workflow in the private source repo
(`danacres/FnbStatementsApp`) when a version tag is pushed.

| Platform | Installer |
|---|---|
| Windows | `StatementManager-win-Setup.exe` |
| macOS (Apple Silicon) | `StatementManager-osx-Setup.pkg` |

Installed apps check this feed on launch and update themselves, downloading only the delta
where one is available.

## Notes

- **This repository holds no secrets and no statement data.** It is public only because the
  auto-updater has to reach it without credentials. Everything sensitive — FNB credentials,
  the Finworks login, statements themselves — lives in Key Vault, the OS keychain, or
  SharePoint, and never here.
- **The installers are unsigned.** Windows SmartScreen and macOS Gatekeeper will each ask for
  a confirmation on first launch. That matches the other LifeCycle apps.
- Releases are cut by tag from the source repo. Nothing is committed here by hand.
