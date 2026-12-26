# DIALMISS release notes

> Starfall Sentinel: a real-time ANSI missile-defense game for The Major BBS v10
>
> By Marc (Dialsoft) and Claude (Anthropic AI).

Newest first. Each `## vX.Y` section becomes a GitHub release (zip + Setup.exe)
and is shipped inside the package as DIALMISS\DIALMISS.RLN.

## v1.4.2 (2026-12-26) Settings screen opens

> The settings screen no longer locks up the sysop who opens it

Fixed
- **C** (settings) locked up the channel: the screen never came and no key
  was taken any more. The BBS locks the keyboard until such a screen has
  been sent, and DIALMISS forgot to send it. Every version up to 1.4.1
  has this fault.
- The ground line of the title screen was too wide for the BBS, which moved its
  end to the next line. It is two columns shorter now.

Nothing else has changed. Your settings and data stay as they are.

## v1.4.1 (2026-12-25) Music and sound

> Five original tunes and eight sound effects

New
- **Music** during the battle: a watchful tune for the first waves, a faster
  one from wave 5, a calm one while the domes are counted, and one each for
  winning and losing. A drum joins in when two domes or fewer still stand.
- **Sound effects** for interceptors, hits, chain reactions, lost domes and
  batteries, new waves and bonus domes. In stereo they come from where your
  crosshair is.
- DialComm and SyncTERM play everything; they are asked when a game starts.
  In other programs, N during a game turns on ANSI music.
- **N** during a game switches between music and effects, effects only, and
  off. Each caller's choice is kept for next time, in DIALMISS\DIALMISS.SND.
- New settings: Music and sound, New callers hear, Music volume, Effects
  volume.

Changed
- DIALMISS.MSG has a new layout. Setup merges your edits into it, as always.

## v1.3.1 (2026-12-24) New installer

> A new installer and uninstaller, with the Dialsoft logo animation

- Every build now has a revision number of its own, such as 1.3.1. The last
  number goes up with each build, and the file name, the setup and uninstall
  windows, Windows Settings, the program and these notes all show it.
- **New installer.** It checks your folder as you type, finds the version you have, and says what to do next when it is done. Your settings and data are kept, as before.
- **It notices a running BBS**, waits until you have shut it down, and never replaces files under it. That also holds for a silent installation (`/S`).
- **New uninstaller.** It lists what goes and what stays. Your data is only deleted when you tick the box and confirm it.
- **Listed in Windows Settings > Apps**, so you can remove it there too. For this, Setup now writes one registry entry.
- `DIALINST.LOG` in the DIALMISS folder records what Setup did.
- The module itself has not changed.

## v1.2 (2026-12-22) Settings screen fixes

> Fixes the settings screen, which could show values in the wrong boxes

Fixed
- The settings screen: four one-digit boxes (Domes, Batteries, Burst radius
  rows, Crosshair step) were too narrow for the BBS to accept as boxes, so
  every value after them landed in the wrong place and Exit could be out of
  reach. They are two wide now.
- The after-action report could arrive while the last game frame was still
  being sent, and then its lines could print over each other. It now waits for
  the frame to finish (at most 5 seconds).
- A key pressed at the very moment a caller hung up could reach memory that had
  just been released. Each channel now keeps its memory.

New
- If the settings screen and the game's list of settings ever disagree, the
  screen stays closed, says so, and writes DIALMISS FSD SCREEN OFF to the audit
  trail. Nothing is changed.

Changed
- Settings-screen templates are now marked as such in DIALMISS.MSG (LEVEL99, as
  the v10 Developer's Guide asks), so the CNF text editor can't damage them.
  This changes the option numbering (MSG layout 2): install the MSG that comes
  with this release. Setup.exe does that for you and keeps your own settings.
- Every build now checks the source against the rules of the v10 Server
  Developer's Guide and the GSBL Programmer's Guide that led to these fixes,
  and the stand-in BBS used for testing enforces them too.

## v1.1 (2026-12-21) North American English

> All game text, the sysop settings screen, help, install guide and release notes now use North American English spelling.

Changed
- Spelling switched to North American English everywhere callers and
  sysops read it: "Color theme" on the settings screen, "center" battery
  in the help, "canceled" for a canceled Hall of Fame reset, and the
  same in the install guide and notes.
- No gameplay or option changes. Upgrading keeps your settings: the
  installer merges DIALMISS.MSG as before (MSGVER is still 1).

## v1.0 (2026-12-21) First release

New
- Starfall Sentinel, an original real-time missile-defense game. Warheads
  rain down on the domed cities of the moon Halcyon; callers steer a
  crosshair and fire interceptors from up to three batteries. Each
  interceptor bursts where it was aimed, and anything that flies into
  the burst is destroyed.
- Waves get faster and bring splitting warheads (wave 2), raider ships
  that drop bombs (wave 3) and seekers that dodge bursts (wave 4). Chain
  reactions, score multipliers up to x6, a bonus at the end of each wave
  and bonus domes.
- Smooth play over telnet and modem: only the parts of the screen that
  change are sent, each frame stays within a byte budget, and a slow or
  busy line gets fewer frames instead of falling behind.
- No BBS "More?" prompts in the game, and pages from other users are
  held off while playing (option).
- Hall of Fame with the top 5 to 15 defenders, one entry per player or
  every game, and an audit trail entry for each new top score.
- Title screen, how-to-play screen, after-action report.
- More than 30 sysop options: difficulty, speeds, domes, batteries,
  interceptors, burst size and time, enemy types, chain reactions, bonus
  domes, last wave, frame rate, bytes per frame, color themes (COLOR,
  AMBER, GREEN, MONO), starfield, beeps, idle pause, game time limit,
  play key, game name. All on a sysop settings screen (key C on the game
  menu) that applies to the next game, no restart needed.
- Fail-safe: the module checks its DIALMISS.MSG version before reading
  any option and switches itself off with an audit trail note on a
  mismatch; every setting and the Hall of Fame file are range-checked,
  so damaged files can't take the BBS down.
- Game log in DIALMISS\DIALMISS.LOG (rolls over at 1 MB).
- Installer (Setup.exe) with uninstaller, plus a plain zip.

Testing
- Every build runs the test suite first: thousands of simulated games
  checked against a strict terminal model, byte budgets, keyboard
  decoding, Hall of Fame files (including damaged ones), and the real
  module code driven through a stand-in BBS with eight players at once.
