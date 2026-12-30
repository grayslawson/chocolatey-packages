<h1 align="center">chocolatey-packages</h1>

<p align="center">
  Chocolatey packages for the Osprey Compose and diagnostics launcher on Windows.
</p>

<p align="center">
  <img alt="Platform: Windows" src="https://img.shields.io/badge/platform-Windows-0078d4?style=flat-square">
  <a href="https://github.com/grayslawson/osprey/releases"><img alt="Osprey release" src="https://img.shields.io/github/v/release/grayslawson/osprey?include_prereleases&style=flat-square"></a>
  <img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-2f6f54?style=flat-square">
</p>

---

> [!WARNING]
> This repository is **not** a NuGet/OData feed, so `choco install --source <github-url>` will not work. Download the `.nupkg` file to a local folder first.
>
> In addition, **Docker Desktop cannot serve a LAN camera** in either networking mode. The container engine must run Linux containers with real host networking (for example a Linux host or VM with direct LAN routing).

## Install

Run in an elevated PowerShell:

```powershell
New-Item -ItemType Directory -Force C:\osprey-pkg | Out-Null
Invoke-WebRequest `
  https://github.com/grayslawson/chocolatey-packages/raw/main/osprey.0.9.0-beta3.nupkg `
  -OutFile C:\osprey-pkg\osprey.0.9.0-beta3.nupkg
choco install osprey --source C:\osprey-pkg --pre
```

Drop `--pre` for a final release package.

## Configure and verify

The package copies `compose.release.yaml` to `%ProgramData%\osprey`, adds an `osprey` wrapper command that runs `docker compose` against that file, and starts nothing automatically.

1. Create `%ProgramData%\osprey\.env` with:

   ```ini
   OSPREY_HOST=192.0.2.10
   OSPREY_IMAGE=ghcr.io/grayslawson/osprey:v0.9.0b3
   OSPREY_SETUP=1
   ```

2. Verify the command and start the stack:

   ```powershell
   osprey --help
   osprey up -d
   osprey logs
   ```

## Update and uninstall

```powershell
# Update: download the newer .nupkg into C:\osprey-pkg, then:
choco upgrade osprey --source C:\osprey-pkg --pre

# Uninstall
choco uninstall osprey
```

## Troubleshooting

- **Install fails with feed errors:** verify `--source` points to your local folder (`C:\osprey-pkg`), not the GitHub URL.
- **Camera cannot reach Osprey:** confirm your Docker engine provides Linux host networking directly on the camera's LAN/VLAN. For full deployment options, see the [Osprey installation guide](https://github.com/grayslawson/osprey/blob/main/docs/installation.md).
- **Package lags a prerelease:** the scheduled workflow builds packages from the latest published final release of [grayslawson/osprey](https://github.com/grayslawson/osprey).

## Osprey ecosystem

| Repository | Role |
| --- | --- |
| [`osprey`](https://github.com/grayslawson/osprey) | PTZ controller, RTSP/ONVIF server, browser console, and optional Assist/Survey process |
| [`pyunifiwire`](https://github.com/grayslawson/osprey/tree/main/pyunifiwire) | Zero-dependency UniFi camera wire-protocol library |
| [`raptor-vision`](https://github.com/grayslawson/raptor-vision) | Scene-understanding library and guarded Frigate config writer |
| [`kestrel`](https://github.com/grayslawson/kestrel) | AI auto-configuration sidecar for Frigate zones, masks, profiles, and event analysis |
| [`osprey-ha-apps`](https://github.com/grayslawson/osprey-ha-apps) | Home Assistant app repository for Osprey |
| [`homebrew-osprey`](https://github.com/grayslawson/homebrew-osprey) | Homebrew tap for the `osprey` diagnostics CLI |
| [`chocolatey-packages`](https://github.com/grayslawson/chocolatey-packages) | Chocolatey packages for the Windows Compose/diagnostics launcher |

The source of truth is [grayslawson/osprey](https://github.com/grayslawson/osprey).
