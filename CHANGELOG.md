# Changelog

Major changes to the All Purpose Booper script, newest first. Versions
track script behavior; documentation updates fold into the version they
shipped with.

## 3.6 - 2026-12-14

- When someone opens a different target area while your menu is still
  up, your old buttons now tell you the menu closed instead of doing
  nothing.
- A consent request now replies instantly when the owner is not in the
  region, instead of leaving the visitor waiting out the 30 second
  timeout.
- The help notecard now lives in this repository (help-notecard.txt) and
  both it and the README were updated to match.

## 3.5 - 2026-12-14

- Memory optimization: the built-in action texts store [toucher] and
  [owner] as @ and ~ shorthand, reclaiming about a kilobyte of script
  memory. Both tag forms still work, including in hand-edited texts.

## 3.4 - 2026-12-14

- Anti-spoof protection: menu replies are only honored from the owner or
  someone who touched the booper within the last minute, so scripted
  listeners cannot fake button presses even if they discover the menu
  channel.

## 3.3 - 2026-12-14

- A denied consent request now applies the same short cooldown as a
  completed action, so a turned-down visitor cannot chain fresh approval
  dialogs at deny-click speed.

## License change - 2026-12-13

- The script was relicensed from GPL-3.0 to MPL-2.0. Copies distributed
  before this change remain under GPL-3.0.

## 3.2 - 2026-11-03

- Touch range extended to 15 meters, and out-of-range visitors now get a
  "Too far away" notice instead of silence.

## 3.1 - 2026-11-03

- Custom nickname: Settings > Name opens a text box, and the nickname is
  used in the action lines, the consent dialogs, and the boop counter.
  Leave it blank to fall back to your display name.

## 3.0 - 2026-11-03

- First open source release; earlier versions were closed source.
- 40 actions across seven target areas: forehead, nose, ears, cheeks,
  muzzle, lips, and neck.
- Pronoun support for the wearer (He/Him, She/Her, They/Them); toucher
  text stays gender-neutral. Text tags available for custom phrases:
  [toucher], [owner], [sub], [obj], [pos], [s].
- Consent system: the owner approves each visitor action, with a 30
  second timeout, one request at a time, and a trusted list that skips
  the check (YES_ALLOW / TRUST_ALLOW / NO_DENY).
- Boop counter with hover text, saved on the object.
- Short per-visitor cooldown to prevent spamming.
- Bring your own assets: a sound in the contents named like a button
  plays with that action, and the first texture in the contents shapes
  the heart burst. Missing assets are skipped silently.
- Settings menu: Lock, Pronouns, Consent, Sounds, Particles, Manual
  Blush, Help, Reset.
- All settings persist in linkset data, surviving re-rezzes and script
  resets.
- Lock mode, help notecard delivery, a wear-me ground-rez notice, and a
  clean reset when the object changes owners.
