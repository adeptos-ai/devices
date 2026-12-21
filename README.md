# devices

Public releases of the `adeptos-device` agent: a small program you run on your own
computer so Adeptos can send it work. Pair it once with a code from the dashboard
(**Devices > Add device**), then keep it running.

Latest binaries: https://github.com/adeptos-ai/devices/releases/latest

## Download and verify

Download the binary for your platform from the latest release, then verify it
against `SHA256SUMS.txt` in the same release:

```sh
shasum -a 256 -c SHA256SUMS.txt            # macOS and Linux
```

```powershell
Get-FileHash <file> -Algorithm SHA256      # Windows (compare with SHA256SUMS.txt)
```

## Install per platform

### macOS

```sh
# Apple Silicon (M1/M2/M3)
curl -fLO https://github.com/adeptos-ai/devices/releases/latest/download/adeptos-device-darwin-arm64
chmod +x adeptos-device-darwin-arm64
sudo mkdir -p /usr/local/bin && sudo mv adeptos-device-darwin-arm64 /usr/local/bin/adeptos-device

# Intel Macs: download adeptos-device-darwin-amd64 instead
```

If macOS blocks the first run ("cannot be opened because the developer cannot be
verified"), clear the quarantine flag:

```sh
xattr -d com.apple.quarantine /usr/local/bin/adeptos-device
```

### Linux

```sh
curl -fLO https://github.com/adeptos-ai/devices/releases/latest/download/adeptos-device-linux-amd64
chmod +x adeptos-device-linux-amd64
sudo mv adeptos-device-linux-amd64 /usr/local/bin/adeptos-device

# ARM64 machines (Raspberry Pi, ARM servers): download adeptos-device-linux-arm64 instead
```

### Windows

Download `adeptos-device-windows-amd64.exe` from the latest release and put it on
your PATH, for example:

```powershell
Invoke-WebRequest -Uri https://github.com/adeptos-ai/devices/releases/latest/download/adeptos-device-windows-amd64.exe -OutFile adeptos-device.exe
New-Item -ItemType Directory -Force "$env:LOCALAPPDATA\Programs\adeptos" | Out-Null
Move-Item adeptos-device.exe "$env:LOCALAPPDATA\Programs\adeptos\adeptos-device.exe"
# Add %LOCALAPPDATA%\Programs\adeptos to your PATH (Environment Variables), or run the
# program from that folder.
```

## Pair and run

With the program installed, use the exact command shown in the **Add device**
dialog in Adeptos:

```sh
adeptos-device pair <CODE> --name "Studio"
adeptos-device install        # starts at every login (recommended)
```

`install` sets up start-at-login: LaunchAgent on macOS, a systemd user service on
Linux, and a Task Scheduler job on Windows. Without it, start the agent with
`adeptos-device run`.

Other commands: `adeptos-device status`, `adeptos-device pause` /
`adeptos-device resume` (stop or allow jobs on this computer) and
`adeptos-device uninstall` (stop starting at login).

## Platform support

- **macOS / Linux / Windows**: supported agent platforms.
- **android-arm64**: experimental raw ELF; it runs on an Android device but there
  is no install-at-login support for it yet.
- **ios-arm64**: built automatically by the `release-ios-device` workflow in
  adeptos-ai/api; unsigned and experimental.
