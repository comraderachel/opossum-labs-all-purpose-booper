# Opossum Labs All Purpose Booper

An open source head interaction script for Second Life furry avatars, licensed
under MPL-2.0. Wear it on your head, and anyone who clicks gets a menu
full of boops, pets, smooches, and more.

This repo has everything you need to drop the script into your own object and
make your own booper. No assets or notecards required, just the script.

## What it does

- 40 actions across seven target areas: Forehead, Nose, Ears, Cheeks,
  Muzzle, Lips, and Neck
- Pronoun support for the wearer (He/Him, She/Her, They/Them); toucher text
  stays gender-neutral
- Custom nickname via Settings, used in the chat lines, consent dialogs, and
  the counter (blank falls back to your display name)
- Text tags you can build phrases from: [toucher], [owner], [sub], [obj],
  [pos], [s]. The built-in texts store [toucher] and [owner] as @ and ~
  shorthand; both forms work
- Consent system: the owner approves each visitor action, with a 30 second
  timeout, one request at a time, a trusted list that skips the check, and
  an instant reply when the owner is not in the region
- Anti-spoof: menu replies are only honored from the owner or someone who
  touched recently, so scripted listeners cannot fake button presses
- Boop counter with hover text ("<name> has been booped N times!"), saved
  across re-rezzes
- A short cooldown so one visitor cannot spam actions, and denied requests
  take the same cooldown
- Optional sounds: put a sound in the object's contents named the same as a
  button (capitalization does not matter) and it plays with that action
- Optional particles: the first texture in the contents shapes the heart burst
- Blush relay on channel 88 (it says `blush|1.0` / `blush|0.0`) for mesh heads
  that can react
- All settings persist in linkset data, so re-rezzing keeps them

## Make your own booper

1. Pick a home for the script: drop it into an existing object such as your
   head or nose attachment, or make a small transparent sphere and position
   it in the nose area.
2. Open the object's contents and make a New Script.
3. Delete the default text, paste in `all-purpose-booper.lsl`, and Save.
   Ensure that the Mono checkbox is checked.
4. Wear the object as an attachment at the nose or wherever you want it,
   and move it into place with the edit menu.
5. First run walks the owner through pronouns and whether to approve each
   interaction before it happens.
6. Touch the booper. Visitors pick a target area, then an action. Owners get
   a SETTINGS button on the same menu.

The owner settings menu: Lock, Pronouns, Name, Consent, Sounds, Particles,
Manual Blush, Help, Reset, and Trusted (shown while consent checks are on).
The Help button hands over the first notecard it finds in the contents, so any
notecard name works.

## Limits worth knowing

- One Mono script, 64 KB budget. The current feature set fits with a couple
  of KB of headroom, so test in-world before piling on new features.
- One action category is open at a time, shared between visitors. Two people
  clicking at the same moment can end up in the same category menu; a
  replaced menu answers with a "menu closed" note instead of silence
- The script ships with no sounds or textures. Bring your own.

## License

MPL-2.0. This Source Code Form is subject to the terms of the Mozilla Public
License, v. 2.0. If a copy of the MPL was not distributed with this file, You
can obtain one at https://mozilla.org/MPL/2.0/. See the LICENSE file for the
full text. The script is MPL-2.0 and must remain full permission and
source-visible if you redistribute it.

A pre-assembled booper, with a full help notecard, is sold at the Opossum Labs
store in Second Life.

## Credits

Most of this code was written by an AI coding assistant (Vibe, built by Mistral AI) using Mistral Large and GLM models; comraderachel directed the design, review, and field testing.
