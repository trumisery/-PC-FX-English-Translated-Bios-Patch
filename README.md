======================================================================
                    PC-FX BIOS English Translation
                              Version 0.3

                       Translated by TruMisery
======================================================================

Release prepared: November 28, 2026
Readme updated: November 28, 2026

ABOUT THIS TRANSLATION
----------------------
This patch translates the NEC PC-FX system BIOS interface into English.
The translation is contained in a standard 1 MiB BIOS ROM. The tested
stock Beetle PC-FX and Mednafen builds needed no emulation-core changes.
See the compatibility summary and test history below for exact versions,
frontend restrictions and the distinction between tested and expected
compatibility.

Version 0.3 is the translation patch version. The original BIOS being
translated is PC-FX BIOS v1.00, dated September 2, 1994.

WHAT WAS TRANSLATED
-------------------
- Main menu: menu descriptions, disc detection/loading messages,
  disc-change prompts and errors.
- Memory manager: device labels, folder/file management prompts,
  copy/move/delete/format messages, confirmations, errors and help text.
  The exit confirmation and its Yes/No help line are included in v0.2.
- CD/CD+G player: player title, button labels, playback options,
  control descriptions and disc-related messages.
- Photo CD player: player title, translated control labels, slideshow,
  photo navigation/editing help and disc-related messages.
- Text drawn as graphics, including Yes/No/Cancel/OK buttons and other
  interface labels.

Some labels are abbreviated to fit the original controls. This patch
does not translate games, game-created save names or Photo CD content.
The original shared Japanese fonts remain available to software.

REQUIRED ORIGINAL BIOS
-----------------------
System:       NEC PC-FX console
BIOS version: v1.00 - September 2, 1994
Usual name:   pcfx.rom
File size:    1,048,576 bytes (1 MiB)
MD5:          08e36edbea28a017f79f8d4f7ff9b6d7
SHA-256:      4b44ccf5d84cc83daa2e6a2bee00fdafa14eb58bdf5859e96d8861a891675417

The filename alone does not identify the correct BIOS. Match the size
and checksum above. PC-FX v1.01, PC-FXGA and FX-SCSI BIOS files are not
supported by this patch.

Always patch a clean, unmodified v1.00 BIOS. To upgrade from English
v0.1 or v0.2, apply the patch to your original Japanese BIOS again,
not to a previously translated English ROM. Keep your original BIOS as a backup.

On Windows, you can check the input MD5 in PowerShell:
Get-FileHash -LiteralPath "C:\path\pcfx.rom" -Algorithm MD5

HOW TO PATCH - DELTAPATCHER
----------------------------
Use the xdelta patch distributed with this readme and a clean original
PC-FX v1.00 BIOS matching the checksums above.

1. Make a working copy of your original BIOS and keep the original safe.
2. Open DeltaPatcher in patch-application mode.
3. For Original file, select the working copy of your clean Japanese BIOS.
4. For XDelta patch, select the supplied English translation patch.
5. Leave checksum verification enabled and choose Apply patch.
6. Verify the resulting ROM against the English output checksum below.
   You can then name it pcfx-english.rom, or pcfx.rom where your emulator
   requires that filename.

Do not apply the patch to a different BIOS revision or an older English
build. If patching fails, check the source file's size and checksum.

DeltaPatcher project and downloads:
https://github.com/marco-calautti/DeltaPatcher

EXPECTED ENGLISH OUTPUT
------------------------
Translation: v0.3
File size:   1,048,576 bytes (1 MiB)
SHA-256:     153e11cae71f405e7dc64761565605af0c5d5aa5488e01290bde0e0043f5d676

To check the output in PowerShell:
Get-FileHash -LiteralPath "C:\path\pcfx-english.rom" -Algorithm SHA256

USING THE PATCHED BIOS
-----------------------
RetroArch / Beetle PC-FX:
Back up your existing BIOS, then place the English ROM in RetroArch's
configured System/BIOS directory with the exact filename pcfx.rom.

Standalone Mednafen:
Set pcfx.bios to the English ROM's path. Alternatively, select it on the
command line using -pcfx.bios followed by the quoted full ROM path.

FX Player:
Use File > Choose BIOS and select pcfx-english.rom. The FX Player build
used for this release was updated to accept the English BIOS checksum.
Older copies that accept only the original checksum need that importer
update. This is a frontend check; the Beetle emulation core was unchanged.
FX Player is not included in this patch package.

Restart the emulator and boot fresh after changing the BIOS. Loading an
old save state can restore the previous Japanese menu code from memory.
Other frontends or BIOS scanners may flag the changed checksum even
though the tested stock Beetle PC-FX and Mednafen builds accept the ROM.

EMULATOR COMPATIBILITY
------------------------
Reviewed November 28, 2026. This BIOS is not tied to FX Player. It should
work in other accurate PC-FX emulators that load and execute a normal
v1.00 BIOS ROM and allow modified BIOS files. This is an expectation,
not a guarantee for every emulator, platform or future release.

Beetle PC-FX / RetroArch - compatible in the tested builds.
Version 0.3 was checked with stock Beetle PC-FX v0.9.36.5, revision
c1650ba, on Windows x64. Earlier English builds were also tested through
RetroArch 1.21.0. The Beetle BIOS loader checks for a 1 MiB file; it does
not require the original BIOS checksum. Use the filename pcfx.rom. [1]

Standalone Mednafen - earlier release tested; v0.3 expected to work.
Mednafen 1.32.1 was tested with the earlier v0.1/v0.2 English release.
Version 0.3 has not been separately verified in standalone Mednafen.
Its decoded BIOS modules match v0.2, so compatibility is expected.
Select the translated ROM using the pcfx.bios setting. [2]

FX Player - use a build that accepts the v0.3 checksum.
The updated frontend accepts this release. Older builds can reject it
if their BIOS allowlist lacks its checksum. This restriction is in the
frontend, not the Beetle core. The complete FX Player runtime tests
listed below used the earlier English builds.

Other Beetle/Mednafen frontends and platforms - expected, not tested.
Ports on Linux, macOS, Steam Deck and other devices should work if they
run the same compatible core and accept a custom BIOS. Batocera, for
example, documents a Beetle-based PC-FX setup using bios/pcfx.rom. [3]
These platforms were not tested for this release. A BIOS scanner may
report a checksum mismatch because the translated ROM differs from the
original; a warning alone does not establish whether the core can run it.

OpenEmu - expected rejection by the normal stock BIOS importer.
OpenEmu requires the original PC-FX BIOS MD5 for its BIOS import process.
The translated ROM has a different checksum, so normal import is
expected to reject it. Stock OpenEmu is therefore not a confirmed
compatible setup, despite using a Mednafen-based core. This conclusion
comes from its documentation, not a runtime test of this patch. [4]

MagicEngine-FX - not applicable to its standard BIOS implementation.
Its developer states that external BIOS images are not supported.
This translation changes an external ROM, so it cannot translate that
emulator's built-in interface. MagicEngine-FX was not runtime tested. [5]

MAME - unverified; not a reliable compatibility target at present.
The current PC-FX driver is marked MACHINE_NOT_WORKING, with imperfect
graphics and sound. Its ROM definition also expects the original BIOS
checksum, which this translation will not match in a ROM audit. That
does not by itself prove that loading is blocked or that the patch is
faulty; PC-FX emulation is unfinished. No MAME runtime test was made. [6]

Other emulators are unverified. An emulator that substitutes its own
BIOS interface or insists on an unmodified BIOS checksum may not support
this patch. PC Engine / TurboGrafx-16 cores are for a different system
and cannot use a PC-FX BIOS.

Compatibility references (official documentation, source and support):
[1] Beetle PC-FX setup and BIOS loader:
https://docs.libretro.com/library/beetle_pc_fx/
https://github.com/libretro/beetle-pcfx-libretro/blob/master/libretro.cpp
[2] Mednafen PC-FX documentation:
https://mednafen.github.io/documentation/pcfx.html
[3] Batocera PC-FX documentation:
https://wiki.batocera.org/systems:pcfx
[4] OpenEmu BIOS requirements:
https://github.com/OpenEmu/OpenEmu/wiki/User-guide%3A-BIOS-files
[5] MagicEngine-FX developer reply about BIOS images (January 26, 2008):
https://magicengine.com/forums/en/viewtopic.php?t=1942
[6] MAME PC-FX driver status and ROM definitions:
https://github.com/mamedev/mame/blob/master/src/mame/nec/pcfx.cpp

WHAT IT WAS TESTED ON
----------------------
Version 0.3 was checked on Windows x64 on November 28, 2026, using
Beetle PC-FX v0.9.36.5 (revision c1650ba). Main-menu, CD-player,
memory-manager exit-dialog and Farland Story FX boot captures matched
the preceding English build. The decoded BIOS modules also matched.

The earlier development tests below were performed on November 8, 2026,
with v0.1/v0.2. These are the versions actually tested; this list does
not claim coverage of every platform or later emulator release.

Beetle PC-FX v0.9.36.5, revision c1650ba:
- Unmodified official Windows x64 core downloaded from Libretro buildbot
  on November 8; the build was dated November 7, 2026, 06:32 UTC.
- Booted the English BIOS main menu and CD-player screen.
- Booted Farland Story FX (English v4.0).
- Displayed the corrected memory-manager exit dialog. Yes returned to
  the main menu; No returned to the memory manager.

FX Player, using Beetle PC-FX v0.9.36.5, revision dd04cef:
- Passed game-disc boot, video, audio output and controller input tests.
- Passed save-state restoration, backup RAM persistence across
  unload/reload, reset and clean-unload tests.
- Rejected damaged save states and preserved invalid backup RAM files.
- Only the frontend's BIOS checksum allowlist required updating.

RetroArch 1.21.0, using Beetle PC-FX revision dd04cef:
- Booted the translated CD-player screen with a test audio disc.
- Captured the framebuffer and saved backup RAM successfully.
- This headless run did not test audible output.

Standalone Mednafen 1.32.1, official unmodified Windows x64 build:
- Booted the translated CD-player screen with a test audio disc.
- Verified the displayed interface from an emulation recording.
- This headless run did not test audible output or shutdown persistence.

Additional checks:
- Visually inspected the main menu, CD-player controls/help, memory
  manager, format confirmation/completion and Photo CD wrong-disc error.
- Original and translated BIOS runs produced identical game-frame images
  in a scripted Farland Story FX (English v4.0) boot sequence.
- Verified the ROM size and decompression/recompression of modified
  modules. The earlier v0.1/v0.2 patches were also checked by rebuilding
  their English ROM outputs.
- Confirmed v0.2 changes only the missed exit-dialog text within the
  decoded BIOS data compared with v0.1.

KNOWN TESTING LIMITS
---------------------
This is a preview release. Real Photo CD playback, CD+G decoding, every
memory copy/move/error branch, physical memory cards, floppy hardware
and real PC-FX hardware have not been exhaustively tested. The tested
emulators belong to the Mednafen/Beetle family; compatibility with every
other emulator or frontend is not guaranteed. Keep backups of your saves.

VERSION HISTORY
-----------------
v0.3 - November 28, 2026
Current English release. Translated menus are unchanged from v0.2.

v0.2 - November 8, 2026
Translated the missed memory-manager exit confirmation and Yes/No help
line. Verified both choices and added checks for missed text boundaries.

v0.1 - November 8, 2026
Initial English interface translation for the PC-FX v1.00 BIOS.

November 19, 2026 - Documentation update only
Expanded the readme with credits, BIOS identification, patching steps
and the recorded compatibility tests. The v0.2 ROM and patches did not
change in this documentation update.

CREDITS AND SHARING
--------------------
Translated by TruMisery

Share the patch package with this readme and credit intact so others can
apply it to their own matching BIOS. The original BIOS is not included.
