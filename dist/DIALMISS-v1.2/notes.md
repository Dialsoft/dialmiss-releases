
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

