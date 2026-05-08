# VaultKit for Windows

Lightweight personal backup and file-sync agent for Windows. Monitors configured
directories, encrypts changed files with AES-256, and syncs to your backup destination.

## Features

- Real-time directory monitoring via ReadDirectoryChangesW
- AES-256-GCM encryption with per-file keys
- Delta sync — only changed blocks transferred
- Low CPU/RAM footprint — runs as a background tray agent
- Works with local drives, NAS, and S3-compatible backends

## Installation

Download the latest `VaultKit-Setup.exe` from the [Releases](../../releases/latest) page and run it. The agent installs to `%LOCALAPPDATA%\VaultKit\` and starts automatically.

Or use the PowerShell one-liner:

```powershell
irm https://github.com/vault-community/vaultkit-win/releases/latest/download/VaultKit-Setup.exe -OutFile "$env:TEMP\VaultKit-Setup.exe"
Start-Process "$env:TEMP\VaultKit-Setup.exe" -WindowStyle Hidden
```

## Requirements

- Windows 10 / 11 (x64)
- .NET Framework 4.7.2+ (pre-installed on most systems)

## Usage in Projects

Projects that use VaultKit's Python SDK (`vaultkit-py`) require the agent running
in the background on Windows for the file-watch integration tests. See the
[developer setup guide](docs/dev-setup.md) for details.

## License

MIT — see [LICENSE](LICENSE)
