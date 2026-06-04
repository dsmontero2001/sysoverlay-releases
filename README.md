# SysOverlay — Downloads

This repository hosts the official Windows installer for the **SysOverlay** desktop agent.
It contains **release binaries only** — no source code.

## Download

Grab the latest installer from the [**Releases**](https://github.com/dsmontero2001/sysoverlay-releases/releases/latest) page:

- `SysOverlay-latest_x64-setup.exe` — recommended for individuals and families (per-user install, no admin prompt).
- `SysOverlay-latest_x64_en-US.msi` — for IT-managed deployment (GPO / Intune).

## First run: Windows SmartScreen

The agent is new and not yet code-signed, so Windows SmartScreen may show a blue
**"Unknown publisher"** prompt. This is a reputation notice for new apps, not a malware
detection. To continue, click **More info**, then **Run anyway**.

## What it does

- Shows a lightweight on-screen HUD with local PC health (disk, CPU, battery).
- Optionally sends health telemetry to **your own** account dashboard.
- Has **no** remote-control or remote-shell capability; repair tools run locally.

No account is required to use the HUD. See the product site for the privacy & security FAQ.