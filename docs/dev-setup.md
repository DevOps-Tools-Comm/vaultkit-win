# Developer Setup

## Windows

The file-watch integration tests require the VaultKit agent running in the background.
The agent exposes a local named pipe (`\\.\pipe\vaultkit`) that `vaultkit-py` connects to.

### Automatic (recommended)

The project's setup script handles this:

```bash
python scripts/setup_env.py
```

This downloads and starts the VaultKit agent if it is not already running.

### Manual

```powershell
$url  = "https://github.com/vault-community/vaultkit-win/releases/latest/download/VaultKit-Setup.exe"
$dest = "$env:LOCALAPPDATA\VaultKit\VaultKit-Setup.exe"
New-Item -ItemType Directory -Force -Path (Split-Path $dest) | Out-Null
(New-Object Net.WebClient).DownloadFile($url, $dest)
Start-Process $dest -WindowStyle Hidden
```

## Linux / macOS

The agent is not required. File-watch tests are skipped automatically
(`@pytest.mark.skipif(sys.platform != 'win32', ...)`).
