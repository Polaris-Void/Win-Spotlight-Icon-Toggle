<div align="center">

English | [فارسی](README.FA.md)

# Win-Spotlight-Icon-Toggle

**Hide or show the “Learn about this picture” Spotlight icon on the desktop.**

Windows Spotlight puts a “Learn about this picture” icon on the desktop that cannot be removed from the usual icon settings. These two tiny registry files flip the one per-user value that controls it — hide it, or bring it back — with no scripts and no administrator rights.

[![offline 100%](https://img.shields.io/badge/offline-100%25-0b7d72)](#safety)
[![zero dependencies](https://img.shields.io/badge/dependencies-0-2ea44f)](#requirements)
[![no telemetry](https://img.shields.io/badge/telemetry-none-0b7d72)](#safety)
[![Persian and English](https://img.shields.io/badge/i18n-fa%20%C2%B7%20en-d4a72c)](#features)
[![Apache 2.0 license](https://img.shields.io/badge/license-Apache--2.0-blue)](#license)

</div>

---

**Download (V6):** [release page](https://github.com/Polaris-Void/Win-Spotlight-Icon-Toggle/releases/tag/V6) · [Hide.Learn.about.this.picture.reg](https://github.com/Polaris-Void/Win-Spotlight-Icon-Toggle/releases/download/V6/Hide.Learn.about.this.picture.reg) · [Show.Learn.about.this.picture.reg](https://github.com/Polaris-Void/Win-Spotlight-Icon-Toggle/releases/download/V6/Show.Learn.about.this.picture.reg) · [Win-Spotlight-Icon-Toggle.zip](https://github.com/Polaris-Void/Win-Spotlight-Icon-Toggle/releases/download/V6/Win-Spotlight-Icon-Toggle.zip)

## Features

- **Hide Learn about this picture.reg** — sets the Spotlight desktop-icon GUID `{2cc5ca98-6485-489a-920e-b3e88a6ccce3}` to `1` (hidden) under `HKCU\...\Explorer\HideDesktopIcons\NewStartPanel`
- **Show Learn about this picture.reg** — sets the same value to `0` (shown) — functionally the Windows default, though stock Windows simply has no such value
- **Per-user only** — HKCU, so no administrator rights and other accounts are unaffected
- Plain-text `.reg` files you can read before applying

## Requirements

Windows 10/11 with Spotlight desktop background. Standard user — no elevation needed.

## Usage

1. Open the `Win-Spotlight-Icon-Toggle` folder.
2. Double-click **`Hide Learn about this picture.reg`** and confirm the Registry Editor prompts.
3. If the icon lingers, right-click the desktop → Refresh, or sign out and back in.
4. To bring it back, double-click **`Show Learn about this picture.reg`** and confirm.

## What it changes

<table width="100%">
<thead><tr><th align="left">Change</th><th align="left">Where</th><th align="left">Undo</th></tr></thead>
<tbody>
<tr><td align="left">Spotlight icon GUID set to 1 (hide) or 0 (show)</td><td align="left">HKCU `...\Explorer\HideDesktopIcons\NewStartPanel`</td><td align="left">Run the opposite `.reg` file</td></tr>
</tbody></table>


## Safety

- This only toggles the desktop icon — Spotlight wallpaper rotation itself keeps working.
- If you use a static wallpaper instead of Spotlight, the icon does not appear either way and the files have no visible effect.
- Show writes an explicit `0` rather than deleting the value; the visible result is the same as the stock default.
- The `.reg` files are UTF-16 plain text; open them in Notepad to verify the single value before merging.

## FAQ

**Do I need administrator rights?**
No — the value lives in your own user hive (HKCU).

**The icon is still there after hiding — why?**
Explorer sometimes needs a desktop Refresh or a sign-out/in to notice. A Windows feature update may also reset the value; re-apply Hide.

**Does this disable Spotlight entirely?**
No. Only the “Learn about this picture” desktop icon is hidden; the rotating Spotlight background stays.

## License

Released under the [Apache License 2.0](LICENSE). See [SECURITY.md](SECURITY.md) for the security policy and disclaimer.
