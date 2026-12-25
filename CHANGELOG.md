# Changelog

The LCARS multi-theme skin for the Hermes Agent web dashboard.

## v1.5.0 — 2026-12-25 — Hermes 1.x check + small-screen fix

### Fixed
- **Theme Options is reachable on a phone-width dashboard again.** At 390 px the fixed
  LCARS header kept its desktop widths and pushed the button off-screen (its left edge
  sat at x=399, clipped by the page). The header now compacts below 760 px, and below
  480 px the button keeps its gear and chevron with an `aria-label`, so it stays on-screen
  and opens the panel on a 390 px viewport.
- The interactive Theme Options button was inside an `aria-hidden="true"` wrapper. The
  decorative frame pieces are now hidden individually and the button is announced.
- Hermes v1.x data-series colours (`--series-input-token` / `--series-output-token`, used
  by the Models and Analytics token visuals) stayed on the stock palette. They now follow
  the active LCARS theme.

### Verified
- Installed **Hermes Agent v1.0.8** (commit a6a7059, built 2026-12-23): live browser audit
  of 17 built-in dashboard pages plus 2 plugin tabs all rendered with the skin; 13 themes
  cycled, persisted and labelled correctly; all 12 wallpaper files served HTTP 200; the
  bridge photo is embedded; the opacity slider and Escape-to-close worked.
- **Hermes Agent v1.1.1** (latest stable tag, 4f19896848cf): source diff against v1.0.8
  changes no theme provider, app shell, stylesheet entry, sidebar or `/chat` page code, so
  the v1.0.8 rendering carries over. Not installed or rendered live.
- Local suites: sandbox round-trip ALL PASS; chat view-stability harness 72/72 scenarios
  across Chromium, Firefox and WebKit at device pixel ratios 1 and 4, 0 failures.
- Auto-heal: the installed Windows task has re-skinned the dashboard after every Hermes
  update since v1.3.0's watchdog, most recently v1.0.8 on 2026-12-23 (log line 19:23:02).

### Changed
- `python apply.py --check` now prints the installer version (`v1.5.0`).
- README and `read me.txt` record the compatibility check and the Hermes surface caveat.

### Heads-up
Hermes v1.0.8 labels `hermes dashboard` as deprecated in favour of its gateway Webapp and
Hermes Desktop app. Those are separate renderer bundles and are not skinned by this
release; the installer targets `hermes_cli/web_dist/index.html`.

## v1.4.4 — 2026-09-22 — Windows installer crash fix

### What it fixes
The installer crashed with a `UnicodeDecodeError` on Windows when the console was running
with the default codepage (cp1252). It happened while the installer checked Hermes cron jobs
for the auto-heal watchdog, whenever that output contained a character outside cp1252.
Every text-mode subprocess call now reads output as UTF-8 with loss-tolerant replacement
(`encoding="utf-8", errors="replace"`, 10 call sites in `apply.py`, `lcars_autoheal.py`,
`verify_chat_stable.py` and `tests/run_chat_stable_harness.py`).

Nothing else changed: same skin, same 13 themes, same watchdog, same install route.

## Earlier releases
- **v1.4.3** — 2026-09-13 — stable chat view: the `/chat` tab no longer jumps on alt-tab; chat input line back above the fold.
- **v1.4.2** — 2026-09-12 — auto-heal registered on macOS and Linux too (LaunchAgent / systemd user timer).
- **v1.4.1** — 2026-09-11 — auto-heal watchdog shipped as Python, so it runs without WSL.
- **v1.4.0** — 2026-09-08 — installer hardened: preflight checks, PC search, help pop-ups.
- **v1.3.0** — 2026-09-02 — Hermes v0.21 theme coverage, robust asset repair, watchdog bundle discovery.
- **v1.2.0** — 2026-09-01 — full auto-heal system.
- **v1.1.0** — 2026-08-31 — auto-heal watchdog to survive Hermes updates.
- **v1.0.0** — 2026-08-31 — initial public release.
