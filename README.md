# Chocolatey packages for Osprey

Osprey is the Ubiquiti PTZ controller for an existing Frigate installation.

This repository is not a NuGet/OData feed, so pointing `choco install --source`
at the GitHub URL does not work. Download the `.nupkg` file you want and
install from that local folder in an elevated PowerShell:

```powershell
New-Item -ItemType Directory -Force C:\osprey-pkg | Out-Null
Invoke-WebRequest https://github.com/grayslawson/chocolatey-packages/raw/main/osprey.0.9.0-beta3.nupkg -OutFile C:\osprey-pkg\osprey.0.9.0-beta3.nupkg
choco install osprey --source C:\osprey-pkg --pre
```

(Drop `--pre` for a final release.)

The package copies `compose.release.yaml` to `%ProgramData%\osprey`, adds an
`osprey` command that runs `docker compose` against that file, and starts
nothing. Create `%ProgramData%\osprey\.env` with `OSPREY_HOST` and
`OSPREY_IMAGE` (and `OSPREY_SETUP=1` for the setup wizard), then run
`osprey up -d`. Docker Desktop cannot serve a LAN camera in either networking
mode, so the engine has to run Linux containers with real host networking.

Packages are built from the latest published final Osprey release by a
scheduled workflow. The source of truth is the
[Osprey repository](https://github.com/grayslawson/osprey).
