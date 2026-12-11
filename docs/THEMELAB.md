# ThemeLab (ColorBlendr fork)

Goal: a theme that changes the phone itself (system colors, wallpaper, widgets, island, gestures) and stays applied after the app is closed.

## Get a build

- Releases -> `latest` -> `ThemeLab-debug.apk` (last green build).
- Releases -> `ci-status`: result of the newest build, with compile errors if it failed.
- Needs Android 12+ and root, Shizuku or wireless ADB (same as ColorBlendr).

## ADR-0002: base = ColorBlendr (replaces the Lawnchair plan)

Status: Accepted, pending a device test. Date: 2026-12-11. Decider: Arav.

Context: the from-scratch launcher (v1) and Lawnchair only changed things inside the launcher; nothing changed system-wide. A launcher cannot touch the system UI. Overlays applied through root, Shizuku or wireless ADB can.

| Option | License | Fit | Verdict |
|---|---|---|---|
| ColorBlendr | GPL-3.0 | Changes system Material You colors with FabricatedOverlay via root, Shizuku or wireless ADB; Compose Material 3; small codebase | Chosen |
| Lawnchair 16-dev | Apache-2.0 | Launcher only; heavy build; same problem on the target phone | Parked (fork 10010011011/lawnchair) |
| Nothing Launcher | Proprietary | Cannot fork; did not work properly on the target phone | Rejected |
| Renoir | Proprietary | Shizuku theme designer; cannot fork | Rejected |

Expected limit, to verify on device: system colors yes; fonts, icon shapes, lock-screen layout and status-bar structure need root or OEM support.

Consequences: the palette is system-wide and persists. Risks: it needs Shizuku or ADB active after a reboot; OEM skins can ignore Monet colors (ColorBlendr's own FAQ mentions OneUI); the whole app is GPL-3.0.

## References (license as listed by awesome-shizuku; re-check before copying code)

- Droidbubble (MIT): Dynamic Island around the camera cutout
- expressive-cutout (GPL-3.0), HyperBridge (Apache-2.0): island ideas
- Smartspacer (GPL-3.0): at-a-glance widget
- Lockscreen Widgets (MIT source): widgets on the lock screen
- CleanBar (MIT), SetEditPlus (MIT): status-bar icons, settings editing
- Jarvis-Air (own project): air gestures

## Stages

| # | Stage | Notes |
|---|---|---|
| 0 | CI, stable key, docs | baseline = upstream ColorBlendr |
| 1 | Identity | app id suffix `.themelab`, name ThemeLab, permission name via `${applicationId}` |
| 2 | Theme packs | JSON pack = palette + wallpaper (home/lock) + widget list; one tap applies all; first pack Mono |
| 3 | Widgets | big clock, two-tab tasks widget, timed-task core (05:00 day boundary) with JVM tests |
| 4 | Dynamic Island | accessibility overlay centered on the camera cutout |
| 5 | Air gestures | Jarvis-Air classifier + double volume-press trigger + 5 s camera window |
| 6 | Web space | zero-permission sandboxed WebView |
| 7 | Shizuku extras | status-bar icon hiding, scheduled dark mode, lock-screen widgets |

No launcher is shipped. Own launcher later is an open question.

## Rules (humans and AI agents)

1. Work on `master`; every push builds. `latest` always holds the last green APK; `ci-status` shows the newest result.
2. New code goes in `app/src/main/java/com/drdisagree/colorblendr/themelab/`. Edit upstream files only for small hooks and list each hook below.
3. Pure logic (time boundaries, gesture classifier) gets JVM unit tests.
4. Sync upstream with GitHub "Sync fork"; resolve conflicts in hook files only.
5. `ci/themelab.p12.b64` is a public debug key, not a secret. Use a private key for any store release.

## Upstream hooks

(none yet)
