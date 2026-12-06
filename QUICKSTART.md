# Heartrot Beta: Quick Start

*For testers. Updated for Heartrot 0.9.25 Beta, December 2026. By MXDVSA.*

Heartrot is a vocal plugin for FL Studio by **MXDVSA**. This guide gets you from install to a first result. It's a beta: if something sounds wrong, tell us (see [Feedback](#feedback) at the end).

## Install

**Windows.** Download `Heartrot-Setup-0.9.25.exe` from the [latest release](https://github.com/MXDVSA/heartrot-releases/releases/latest) and run it. Accept the licence terms on the installer's first page. The installer isn't signed yet, so Windows shows a blue **"Windows protected your PC"** box: click **More info**, then **Run anyway**. That's expected.

Close FL Studio first, or let the installer close it. Your presets and favourites are kept. After installing, in FL Studio open **Options > Manage plugins** and click **Find more plugins**.

**Mac.** There is a Mac test build for some versions (`Heartrot-x.y.z-mac.zip` on the release page, when present). Follow `INSTALL-MAC.txt` inside (Apple chip and Intel, macOS 10.13 or newer). It isn't signed by Apple yet, so it needs one Terminal command; the file explains it.

## Put it on a vocal track

Add Heartrot to the vocal's mixer track in FL. Heartrot has no pitch correction of its own, so if you use one (Auto-Tune, FL's Pitcher, MAutoPitch, Graillon…), put it **before** Heartrot.

## ANALYZE → APPLY

1. Play the vocal: the real take, not silence.
2. Press **ANALYZE**. It listens until it has heard about six seconds of voice (quiet takes with long pauses take longer). Pressing it again while it's listening starts a clean new analysis.
3. Press **WHY?** to see what it found and the measurement behind each suggestion. Some suggestions are deliberately skipped, for example no air boost on a vocal that is filtered on purpose (telephone or lo-fi effect), because that would only add hiss.
4. Press **APPLY**.

**INTENSITY** (the ring) sets how far APPLY moves your settings from where they are now towards its suggestions: low = small nudges, high = most of the way. If ANALYZE heard less than two seconds of voice, APPLY uses half the intensity.

APPLY never changes **HALO**: that card is yours or the preset's.

**REVERT** takes the last APPLY back, and removes APPLY's own notes from WHY?. APPLY and REVERT only touch knobs that actually change, so FL doesn't record automation or undo steps for knobs that stayed the same.

**UNDO / REDO** (top right) take back or bring back the last change: one knob move, a preset load or an APPLY. Shortcuts: Ctrl+Z, and Ctrl+Shift+Z or Ctrl+Y.

## Presets

Open **PRESETS** (top right). Factory presets are grouped into families.

- **Search** matches a preset's name, description and family. Try `scream`, `dark` or `phonk`. **Enter** loads the selected (first) match, **Esc** clears the search.
- **Quick filters:** ALL, NEW, HARD TUNE, LIGHT TUNE, FAVOURITES. Search works inside the active filter. NEW lists the presets added in the latest version (empty when a version adds none).
- **Family buttons** jump to a family.
- **The star** adds a preset to Favourites or removes it. Clicking the star doesn't select the preset.

Click a card to select it, **double-click** to load it. Below the list: **LOAD PRESET**, **LOAD + ANALYZE**, **SAVE MY PRESET** and **DELETE**.

**HARD TUNE** on a preset means its sound expects hard pitch correction before Heartrot (fastest retune). **LIGHT TUNE** means it suits a light, natural correction, but works without one too. These are hints about the sound, not settings.

**SAVE MY PRESET** saves everything you hear now (every knob, EQ band and card on / off) as your own preset. **DELETE** works on your own presets only; factory presets can't be deleted.

## KEEP PRESET

Whenever you load a preset, **KEEP PRESET** (next to the preset name) switches on by itself.

- **On:** APPLY keeps the preset's sound: Grit, reverb, 2ND, the compressor, the gate and Tone Match stay as they are. It only fixes the take: EQ, de-esser, level, TAME, DYN, INPUT and the low cut.
- **Off:** the full APPLY, which also changes those.

Leave it on when you picked the preset for its sound and just want the take fixed around it.

## AUTO LEVEL and Follow Beat

**AUTO LEVEL** is on the **LEVEL** card, the last card in the strip (off until you switch it on). It learns how loud the voice is and holds it there. The display says **SING TO LEARN** until it has heard enough voice. Click the display to **RELEARN** (for a new, louder or quieter take). It moves slowly, at most about 3 dB a second, so it doesn't chase single words.

**MODE: Follow Beat** aims the vocal at the beat's loudness plus **VS BEAT** (0 dB = as loud as the beat; -2 to -4 dB sits it a bit inside the beat). It needs the beat on Heartrot's sidechain input: in FL's mixer, select the beat's track, right-click the arrow at the bottom of the vocal's track and choose **Sidechain to this track**; then pick the sidechain input in Heartrot's plugin wrapper. Until it hears the beat, the display says so and AUTO LEVEL uses TARGET (**NO SIDECHAIN: USING TARGET** when nothing is connected).

## A/B

**A/B** (on = original) plays your original vocal at the same loudness as the processed one, so you judge the processing and not the volume. On heavily limited presets the original can still sound a little quieter: an uncompressed take can't reach that loudness cleanly.

## Window size

The **100%** button (top right) sets the window size (70 to 125 %) and the Graphics option. Drag the window's corner for any size from 60 to 150 %.

## Feedback

Open **HELP** (top left of the button row):

- **Send feedback** copies your Heartrot version and system to the clipboard and opens our feedback form. In 0.9.25 that form asks you to sign in to Claude; if it does, paste the copied text into an email to **heartrotplugin@gmail.com** instead.
- **Email support** opens an email to heartrotplugin@gmail.com and copies the address.

Tell us which preset, what kind of take (rap, sung, scream, whisper…) and what sounded wrong.

## What's new in 0.9.25

- **HELP button** (where FEEDBACK was): Quick Start guide, Send feedback, Email support, Check for updates and the version, all in one menu.
- **The 100% button** now has only the window size and graphics settings.
- **Licence terms** are shown in the installer. This beta stays free and keeps working after Heartrot 1.0 is released.
- **New HEARTROT logo** in the top left of the window.
- The sound hasn't changed: projects and presets from earlier versions load and sound as before.

**New to Heartrot?** Read the [Quick Start guide](https://github.com/MXDVSA/heartrot-releases/blob/main/QUICKSTART.md) (opens without signing in). If HELP > Send feedback asks you to sign in, email heartrotplugin@gmail.com instead.