# Hermes LCARS Dashboard — Multi-Theme Skin

[![Licence: MIT](https://img.shields.io/badge/licence-MIT-0E8C7C?style=flat-square)](LICENSE)
![Platform: web](https://img.shields.io/badge/platform-web-0A7A6C?style=flat-square)
[![Latest release](https://img.shields.io/github/v/release/ModdySwag/Hermes-Dashboard-Multi-Themes-Edition?color=FFB86B&label=release&style=flat-square)](https://github.com/ModdySwag/Hermes-Dashboard-Multi-Themes-Edition/releases)

> **Prerequisite:** This is a skin for the **Hermes Agent web UI** — the classic web dashboard
> and, since v2.0.0, the gateway Webapp renderer. You must have Hermes Agent installed
> *before* using this mod.
>
> Install/setup info: https://hermes-agent.nousresearch.com/docs/user-guide/features/web-dashboard

An LCARS themed, multi-theme reskin for the **Hermes Agent** web dashboard and Webapp.
Visual-only, safe to apply, and it never touches your Hermes config, sessions, or keys.

Built by Moddy — http://www.moddys.net · Licensed MIT.

## What it does
- Several LCARS themes (an embedded "Enterprise Bridge" photo + wallpaper themes).
- **Classic dashboard + Hermes Webapp (new in v2.0.0):** the installer finds both renderers and skins them with the same 13 themes, Theme Options panel, opacity slider and wallpaper. The new gateway Webapp (`hermes webapp`, served from `apps/desktop/dist-webapp`) is skinned automatically when its bundle has been built.
- One-command install: `run.bat` (Windows) or `run.sh` (macOS / Linux).
- Auto-detects your Hermes dashboard, backs it up, and applies the skin.
- **Checks everything first:** before touching anything it verifies every file
  it needs is present (skin engine, bridge photo, theme wallpapers) and that the
  dashboard it found really is Hermes'. If your dashboard lives somewhere
  unusual, it **searches this PC** and uses it automatically. Only if Hermes
  truly isn't installed does it stop - and a **pop-up** tells you exactly what's
  missing and where to get it (and opens the right page for you).
- **Survives Hermes updates:** a bundled auto-heal watchdog (`lcars_autoheal.py`) re-skins the dashboard after any `hermes update`. The installer registers an OS-level check that runs every minute *outside* Hermes — a Scheduled Task on Windows, a LaunchAgent on macOS, a systemd user timer on Linux — on a normal Python install (never the venv an update replaces), so the theme comes back within about a minute even if you had to stop every Hermes process to update. It syncs itself into every Hermes profile's scripts folder and remembers where the bundle lives, so it works no matter where you extracted the zip. `python3 apply.py --check` prints the current status; `--remove`/`--restore` pause it. See `read me.txt` for details.
- Revert any time: `python3 apply.py --restore` · Remove: `python3 apply.py --remove`.
- **Stable chat view.** The `/chat` tab used to jump when you alt-tabbed away and
  back. Now leaving the window records what the chat looked like, and returning puts
  it back: the latest message still in view, and if you had scrolled up to read back,
  you stay there. If nothing moved, nothing is touched. It lets go as soon as you
  scroll, click or type, and stays out of the way while new output arrives. It ships
  with the skin; `--no-chat-stability` turns it off and remembers that,
  `--chat-stability` turns it back on.

## Quick start
1. Download `lcars-installer.zip` from the [Releases](../../releases) page and extract it.
2. Double-click `run.bat` (Windows) or `run.sh` (macOS / Linux).
3. Refresh your dashboard at `http://127.0.0.1:9119/sessions` — or, if you use the new Webapp, run `hermes webapp` once to build it; the installer skins it too.

Something not working? Run `python3 apply.py --check` for a plain-English
readiness report (it changes nothing).

Full step-by-step (including a Linux-noob walkthrough) is in **`read me.txt`** shipped in the zip.

## System & browser compatibility

**Operating systems** (where Hermes Agent runs):
- Windows 10 / 11 — `run.bat`
- macOS 12 Monterey and newer — `run.sh`
- Linux — any modern distro (Debian/Ubuntu, Fedora, Mint, Arch, …) — `bash run.sh`
- Requires **Python 3.8+**. If missing, the launcher installs it from the bundled
  `python/` installers — no internet needed.

**Browsers** (the dashboard is viewed in your browser):
- Google Chrome — fully supported
- Microsoft Edge — fully supported
- Mozilla Firefox — fully supported
- Safari / WebKit — fully supported

Tested headless in Chromium, Firefox, and WebKit with **zero script errors**.

**Dashboard requirements:**
- Hermes Agent with the web dashboard feature enabled.
- The skin injects a scoped `html.lcars-skin` layer and never modifies Hermes' own
  logic, config, sessions, API keys, or data.
- Your original dashboard is auto-backed-up on first apply; `--restore` returns it exactly.
  Backups are mirrored into Hermes' data folder (`lcars-backups/`) so they survive you
  moving or deleting the installer bundle.

**Compatibility check — 2026-12-25 (v2.0.0):**
- Verified against **Hermes Agent v1.0.8** (installed build, live browser audit)
  and **v1.1.1** (latest stable; its source diff leaves the theme provider, app shell,
  stylesheet entry, sidebar and `/chat` page unchanged).
- **Classic dashboard** (`hermes_cli/web_dist`): 17 built-in pages plus 2 plugin tabs
  render with the skin; 13 themes cycle and persist; 12 wallpapers serve; 72
  chat view-stability scenarios pass over Chromium, Firefox and WebKit.
- **Hermes Webapp** (`apps/desktop/dist-webapp`): the live renderer loads with the
  LCARS header, wallpaper, LCARS palette, Theme Options panel and opacity slider.
  13 themes cycle with distinct wallpapers and foregrounds; all 12 wallpaper URLs
  return 200; reload keeps the theme; zero console/page errors.
- Small screens: Theme Options stays on-screen and opens at 390 px on the dashboard
  and the Webapp (verified down to 320 px on the dashboard).
- **Auto-heal** covers both renderers: with the Webapp index restored to stock and
  its `lcars-bg` removed, the watchdog re-skinned both targets and logged it.
  It has re-skinned the dashboard after every Hermes update so far, including
  v1.0.8 on 2026-12-23.
- Sandbox suite: **54 checks**, covering the dashboard, the chat add-on and the
  Webapp token adapter.

**Webapp note:** Hermes v1.0.8 marks `hermes dashboard` as deprecated in favour of its
gateway Webapp and Hermes Desktop app. LCARS v2 now follows the **gateway Webapp**
(`hermes webapp`, default `http://127.0.0.1:9120`); the Electron Desktop app's own
`apps/desktop/dist` bundle is not modified by this release. If the Webapp is built
after LCARS is installed, the one-minute watchdog picks it up on its next pass.

See [CHANGELOG.md](CHANGELOG.md) for what changed in each release.

**Privacy & safety:**
- No network calls from the skin. No telemetry. No external fonts.
- Wallpapers are original works by Moddy (MIT licensed) — see `assets/ATTRIBUTION.md`.
- Security notes: `SECURITY.md`.

## Thanks & credits

  Thanks for checking out this release
  Enjoy the LCARS theme on your Hermes dashboard :) Cheers Moddy !

---

**More from Moddy:** [the whole portfolio — every project and page in one place →](https://moddys.net/portfolio/)
