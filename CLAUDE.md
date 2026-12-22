# ChargeGuard: project brief for Claude Code

What the app is, how it is built and updated, and the rules the owner has agreed.

## The owner and how to work with him

- Not a programmer, but technically and strategically expert. Explain code and tool terms; do not simplify the reasoning.
- British English. Be terse. When something is finished, say so in a line. Beyond that, say only what he needs to know, decide or do, including anything that failed, was not checked or carries a risk.
- Do the work yourself wherever your tools allow, including in the browser. Hand him only what you cannot or must not do.
- When he must act, give one simple step, then stop. He usually replies with a screenshot; check it, then give the next. Put anything to copy in its own block, and give web addresses as clickable links.
- Major work, or anything hard to undo: agree the goals, structure, pitfalls and plan with him first. Quick jobs: state the approach and main pitfall in a line or two, then get on with it.
- If an attempt fails, find out why before trying again.
- Use a tested script, not a model, for anything that must be repeatable.
- He dictates, so messages can be garbled. If a request is ambiguous, say what you understand and wait for a yes.
- Never remove or rename something he has not clearly asked you to.
- Never ask him to paste secrets into chat.
- He has a Google Pixel Watch 3 (45mm), an Android phone and a Windows PC.
- He wants fast updates with as little install ceremony as possible.

## What the app is

A standalone Wear OS app. The watch needs charging daily, and if it dies overnight the sleep tracking fails. Every evening (default 19:00) the watch checks its own battery. If it is at or below the threshold (50%, set in the settings file and also the built-in fallback) and not on a charger, the screen is taken over: full brightness, flashing red and white, with a long repeating vibration. It stops when the watch is put on the charger. It alerts once only. An optional re-check after a tap-dismiss exists (`recheckEnabled` in the settings file, OFF by default; if on, every `recheckMinutes` but never at or after `lastRecheckHour`), because the owner does not want repeat alerts at a concert or in bed.

The app lives on the watch because a watch can read its own battery reliably and the owner nearly always wears it. The phone cannot make the watch flash and may be in another room.

- Repository: `DMHMca/chargeguard` (public by choice, so the watch can fetch its settings file; never commit secrets).
- Package: `uk.mcaughtry.chargeguard`. The name ChargeGuard is shared by an unrelated hardware product; fine for private use, reconsider before any public listing.

## How updates work (two speeds)

**Fast: no install.** `config/settings.json` is the single source of truth for threshold, check hour, on/off, re-check delay, last re-check hour, flash speed, alert wording and vibration pattern. The watch fetches it from `Config.SETTINGS_URL` every time the app opens and just before each evening check, and keeps the last good copy. To change behaviour, edit that file, bump its `version` number, and push to `main`. GitHub's file cache can take a few minutes. The watch's status screen shows "Settings vN" and when it last fetched, so the owner can see it arrived. Exception: the alert level can also be set on the watch with the wheel; if so, that value beats `threshold` in the file until "Use file" is chosen, and the status screen says "(set on watch)". The file only works while the repository is public, so keep it public (or move the file somewhere public and change `Config.SETTINGS_URL`).

**Slower: new build.** Any change to Kotlin code needs a new APK on the watch. A GitHub Actions job (`.github/workflows/build.yml`) builds a debug APK on every push that changes the app, and publishes it as a downloadable artifact. Until the Google Play route is set up, install it with `adb` (see `scripts/deploy.sh`). The planned end state is the Google Play internal testing track, where the watch updates itself from the Play Store.

**Signing.** Debug builds are signed with the fixed throwaway key in `keystore/debug.keystore` (committed on purpose, password `android`, so every build installs over the last). Do not delete or regenerate it, or the watch will refuse updates and need an uninstall. This is separate from the Google Play signing key, which will never be in the repo.

## Rules for every release

1. Bump BOTH `versionCode` and `versionName` in `app/build.gradle.kts`. They are shown on the watch's status screen as "App vN (code)", so the owner can tell which build is running.
2. Bump `version` in `config/settings.json` whenever settings change.
3. Add an entry to `docs/CHANGELOG.md`: what changed, why, and what was observed on the real watch. Do not mark anything as working until it has been seen working.
4. Update `OVERVIEW.md` whenever behaviour changes.
5. Make small commits with plain-English messages and push to `main`. Start the commit title with the app version (for example "v1.9: ..."), because GitHub names each build run after its commit title and the owner picks builds from that list. Each run's summary page and its artifact name also show the version. Tell the owner how to see the update.

## Files

- `config/settings.json`: live settings, fetched by the watch.
- `app/src/main/java/uk/mcaughtry/chargeguard/Config.kt`: built-in fallbacks and the settings URL.
- `Prefs.kt`: reads the cached settings and fetches new ones.
- `Scheduler.kt`: the daily alarm (uses `setAlarmClock`, which needs the `USE_EXACT_ALARM` permission, with an inexact fallback) and the re-check.
- `AlarmReceiver.kt`: fetches settings, re-arms tomorrow's alarm, then checks the battery.
- `Alert.kt`: battery reading, the full-screen notification, and a direct launch of the flashing screen (needs "display over other apps").
- `AlertActivity.kt`: the flashing screen and vibration. Stops on tap, on the charger being connected, after 5 minutes, or when the owner presses the crown or side button (the system sends the watch to the watch face; `onStop` with the display still on counts as dismiss).
- `MainActivity.kt`: main screen (battery and status line at the top, then buttons in this order: alert level, refresh settings, the two test buttons, Info), "Refresh settings", "Test in 1 minute" (always fires, whatever the battery, for tests and demos) and "Test alert". The alert level wheel (steps of 5) sets the level on the watch; "Use file" returns control to the settings file. The button and status line say which is in force.
- `InfoActivity.kt` and `Status.kt`: the Info screen with the technical details (permissions, timings, versions), kept off the main screen.
- `docs/CHANGELOG.md`: change and test log.
- `OVERVIEW.md`: plain-English overview.

## Status

Current status, Google Play progress and open decisions are in `docs/STATUS.md`. Read it before any work on releases, permissions or Google Play, and update it there, not here.

Two things to know first: Play builds and sideloaded debug builds are signed differently, so switching between them means uninstalling. Keep the package ID and repository name as they are, or updates and the settings file will stop working.
