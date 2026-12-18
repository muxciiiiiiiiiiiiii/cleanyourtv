# Mu TV — personal fork notes

This is Mu's personal fork of
[Gathin23/cleanyourtv](https://github.com/Gathin23/cleanyourtv)
(MIT License, Copyright (c) 2026 Gathin — see [LICENSE](LICENSE),
kept intact). Upstream does the hard, tested work: a tiny plain-Java
Apple TV-style launcher (`launcher/`, package `com.gathin.tvhome`,
minSdk 26, no INTERNET permission) plus reversible debloat tooling
(`tools/`, disable-never-uninstall, restore script). This fork only
personalises it for Mu's TV and adds an APK build workflow so Jarvis
(Muse) can code, build and deploy without Mu touching VS Code.

## What this fork changes (branch `mu-tv`)

1. **Launcher personalisation** in
   `launcher/app/src/main/res/values/config.xml`:
   greeting name "Mu", cinematic top shelf on, time-of-day sky at 60%,
   per-app focus glow, one grid row visible under the dock, 12-hour
   clock, system stats line under the clock, clock screensaver after
   10 idle minutes (Back on Home opens it too), and Spotify + Apple TV
   added to the dock (missing apps are skipped automatically).
   TV-model-specific keys (Live TV package, hidden apps, remote-button
   mappings, key services) are deliberately left at upstream defaults
   until Mu's exact TV model is known.
2. **GitHub Actions APK build**
   ([`.github/workflows/mu-tv-build.yml`](.github/workflows/mu-tv-build.yml)):
   builds `launcher/` on pushes to `mu-tv`, uploads the APK as an
   artifact, and attaches it to a Release on `mu-tv-v*` tags.
   Upstream does not publish prebuilt APKs; this is for Mu's own TV only.
3. **This file.** Nothing else. No upstream code, safety rules, tools,
   tests or docs are modified.

## Deploying to Mu's TV (reversible, approval-gated)

- Connect over ADB on the home network / Tailscale after enabling
  Network or Wireless debugging on the TV; accept the prompt with the
  real remote. Turn debugging **off** again afterwards (port 5555 is
  plaintext).
- Back up first (package list, disabled list, current Home app,
  `getprop`) into `backup/` — never committed.
- Install the launcher APK, set it as Home, confirm with the real
  remote's Home button and a screenshot before touching anything else.
- **Debloating is a separate step and needs Mu's explicit approval of
  the exact package list first.** Disable (`pm disable-user`) only,
  never uninstall, never core Android/Google TV packages, never the
  TV/input/Bluetooth/keyboard/Play services the set needs to work.
  The stock launcher is only disabled after the new Home is confirmed
  (and on Google TV, only after checking it does not own the saved
  Wi-Fi network). Every change must be undoable via `tools/restore.sh`.
- Mu's exact TV model/firmware decides which upstream `examples/`
  list (if any) applies. No list is applied blind.

## Licence

MIT, as upstream. See [LICENSE](LICENSE). The Outfit typeface and
Fluent Emoji icons keep their own licences in `launcher/`.
