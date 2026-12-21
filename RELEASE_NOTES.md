# DIALMISS release notes

> Starfall Sentinel: a real-time ANSI missile-defense game for The Major BBS v10
>
> By Marc (Dialsoft) and Claude (Anthropic AI).

Newest first. Each `## vX.Y` section becomes a GitHub release (zip + Setup.exe)
and is shipped inside the package as DIALMISS\DIALMISS.RLN.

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
