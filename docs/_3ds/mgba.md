---
author: mGBA
avatar: https://avatars.githubusercontent.com/u/10085927?v=4
categories:
- emulator
color: '#503a7e'
color_bg: '#503a7e'
created: '2014-12-09T21:37:23Z'
description: mGBA Game Boy Advance Emulator
download_page: https://github.com/mgba-emu/mgba/releases
downloads:
  mGBA-0.11.0-3ds.7z:
    size: 1350466
    size_str: 1 MiB
    url: https://github.com/mgba-emu/mgba/releases/download/0.11.0/mGBA-0.11.0-3ds.7z
eval_notes_md: true
github: mgba-emu/mgba
icon: https://raw.githubusercontent.com/mgba-emu/mgba/master/res/mgba-48.png
image: https://raw.githubusercontent.com/mgba-emu/mgba/master/res/mgba-256.png
image_length: 43839
layout: app
license: mpl-2.0
license_name: Mozilla Public License 2.0
llm_generation: unknown
nightly:
  download_page: https://mgba.io/downloads.html#development-downloads
  downloads:
    mGBA-build-latest-3ds.7z:
      url: https://s3.amazonaws.com/mgba/mGBA-build-latest-3ds.7z
recent_releases: 0
release_is_git: false
screenshots:
- description: File list
  url: https://db.universal-team.net/assets/images/screenshots/mgba/file-list.png
- description: In game menu
  url: https://db.universal-team.net/assets/images/screenshots/mgba/in-game-menu.png
- description: Scale 1x
  url: https://db.universal-team.net/assets/images/screenshots/mgba/scale-1x.png
- description: Scale aspect ratio
  url: https://db.universal-team.net/assets/images/screenshots/mgba/scale-aspect-ratio.png
- description: Scale stretch
  url: https://db.universal-team.net/assets/images/screenshots/mgba/scale-stretch.png
source: https://github.com/mgba-emu/mgba
stars: 7770
systems:
- 3DS
title: mGBA
unique_ids:
- '0x1A1E'
update_notes: '<h3 dir="auto">Features:</h3>

  <ul dir="auto">

  <li>Forwarder support for 3DS and Vita</li>

  <li>Custom border support</li>

  <li>New option to lock the maximum frame size</li>

  <li>Memory access and information logging</li>

  <li>Cheats: Add support for CodeBreaker 5XXXXXXX "Super" codes</li>

  <li>Cheats: Add support for additional, undocumented GameShark IF code types</li>

  <li>3DS: Add faster "loose" sync mode, default enabled</li>

  <li>Vita: Allow using rear touch pads as L2/L3/R2/R3</li>

  <li>Wii: Add screen modes optimizing for a 4:3 or 16:9 display</li>

  <li>Scripting: New <code class="notranslate">input</code> API for getting raw keyboard/mouse/controller
  state</li>

  <li>Scripting: New <code class="notranslate">storage</code> API for saving data
  for a script, e.g. settings</li>

  <li>Scripting: New <code class="notranslate">image</code> and <code class="notranslate">canvas</code>
  APIs for drawing images and displaying on-screen</li>

  <li>Scripting: Debugger integration to allow for breakpoints and watchpoints</li>

  <li>Scripting: Add support for running scripts at startup</li>

  <li>Qt: Scripting REPL now has history</li>

  <li>New unlicensed GB mappers: NT (older types 1 and 2), Li Cheng, GGB-81, Sintax</li>

  <li>Initial support for bootleg GBA multicarts</li>

  <li>Debugger: Add range watchpoints</li>

  <li>Debugger: Add enabling/disabling for breakpoints and watchpoints</li>

  <li>Debugger: Show SPSR register and PSR mode fields</li>

  <li>"Headless" frontend for running tests, automation, etc.</li>

  </ul>

  <h3 dir="auto">Emulation fixes:</h3>

  <ul dir="auto">

  <li>ARM: Add framework for coprocessor support</li>

  <li>ARM: cmn/cmp/teq/tst pc shouldn''t flush the pipeline</li>

  <li>ARM: Remove erroneous SMLAL(S) decodings (fixes mgba.io/i/3544)</li>

  <li>ARM: Fix LDRT/STRT register-index addressing (fixes mgba.io/i/3586)</li>

  <li>ARM: Fix CMN/CMP/TEQ/TST operation on PC in modes with SPSR</li>

  <li>GB MBC: Fix MBC3 SRAM enable writes other than 0 and A</li>

  <li>GB Memory: Initialize HRAM when skipping BIOS in GBC mode (fixes mgba.io/i/3420)</li>

  <li>GB Memory: Fix initial WRAM pattern when skipping BIOS in GBC mode (fixes mgba.io/i/2704)</li>

  <li>GB Serialize: Add missing Pocket Cam state to savestates</li>

  <li>GB Timer: Fix loading TIMA period from savestates</li>

  <li>GB Video: Implement DMG-style sprite ordering</li>

  <li>GB Video: Fix window enable edge case (fixes mgba.io/i/2640)</li>

  <li>GBA: Unhandled bkpt should be treated as an undefined exception</li>

  <li>GBA: Add baseline CP0 (Wii U VC) and CP1 (DCC) implementations</li>

  <li>GBA DMA: DMA addresses should be masked to "wrap" around the address space</li>

  <li>GBA DMA: Fix invalid DMA latching behavior (fixes mgba.io/i/2105)</li>

  <li>GBA DMA: Fix DMA count latching behavior (fixes mgba.io/i/3619)</li>

  <li>GBA DMA: Fix loading audio DMA mid-execution (fixes mgba.io/i/3934)</li>

  <li>GBA Serialize: Fix some minor save state edge cases</li>

  <li>GBA Video: Disable BG target 1 blending when OBJ blending (fixes mgba.io/i/2722)</li>

  <li>GBA Video: Improve emulation of window start/end conditions (fixes mgba.io/i/1945)</li>

  <li>GBA Video: Fix transparent OBJWIN pixel/sprite priority interaction (fixes mgba.io/i/2809)</li>

  <li>GBA Video: Improve sprite drawing cycle counting (fixes mgba.io/i/3081)</li>

  <li>GBA Video: Fix edge case with double-height sprites wrapping (fixes mgba.io/i/2824)</li>

  <li>GBA Video: VCOUNTER flag should be updated on DISPSTAT write (fixes mgba.io/i/1873)</li>

  <li>GBA Video: Fix background toggling in OpenGL renderer (fixes mgba.io/i/2475)</li>

  <li>GBA Video: Properly clear VRAM on reset (fixes mgba.io/i/3690)</li>

  </ul>

  <h3 dir="auto">Other fixes:</h3>

  <ul dir="auto">

  <li>3DS: Don''t detach autosave thread (fixes mgba.io/i/3561)</li>

  <li>CMake: Fix minizip unztell64 detection outside default library paths</li>

  <li>Core: Fix inconsistencies with setting game-specific overrides (fixes mgba.io/i/2963)</li>

  <li>Core: Don''t leave initial empty state in rewind queue</li>

  <li>Debugger: Fix writing to specific segment in command-line debugger</li>

  <li>GB Overrides: Fix SGB color overrides bounds check</li>

  <li>GB Video: Fix video log replaying freezing when video is disabled</li>

  <li>GBA: Fix getting game info for multiboot ROMs</li>

  <li>GBA Core: Flush pipeline if CPSR is directly written</li>

  <li>GBA e-Reader: Early-exit when processing 0-sized lists</li>

  <li>mGUI: Load parent directory if last used directory is missing (fixes mgba.io/i/3379)</li>

  <li>Qt: Fix savestate preview sizes with different scales (fixes mgba.io/i/2560)</li>

  <li>Qt: Fix potential crash when configuring shortcuts</li>

  <li>Qt: Fix regression where loading BIOS creates a save file (fixes mgba.io/i/3359)</li>

  <li>Qt: Fix selecting high tiles in tile and map views (fixes mgba.io/i/3461)</li>

  <li>Qt: Fix some actions disabled in multiplayer staying disabled after closing
  game</li>

  <li>Qt: Fix unexpected mute when window becomes focused while fast-forwarding</li>

  <li>Qt: Fix crashes when exiting with OpenGL renderer</li>

  <li>Qt: Fix hiding menu if fullscreen is entered by WM itself (fixes mgba.io/i/3713)</li>

  <li>Qt: Fix updating AppImage on Linux (fixes mgba.io/i/3742)</li>

  <li>Qt: Fix fast forward toggling showing as still on after loading new game</li>

  <li>Qt: Fix audio channel/video layer menus not being cleared on unload</li>

  <li>Qt: Add fallback audio processor if init fails (fixes mgba.io/i/280)</li>

  <li>Qt: Ensure SDL event queue doesn''t fill up (fixes mgba.io/i/3945)</li>

  <li>Scripting: Unset old callbacks when detaching emulator core</li>

  <li>SDL: Use SDL_PumpEvents to ensure hotplug events are caught (fixes mgba.io/i/3406)</li>

  <li>SDL: Fix controllers getting duplicated</li>

  <li>SM83: Decode I/O-relative loads as ldh instead of ld (fixes mgba.io/i/3744)</li>

  <li>Windows: Bundle scripts with installer version</li>

  </ul>

  <h3 dir="auto">Misc:</h3>

  <ul dir="auto">

  <li>3DS: Change title ID to avoid conflict with commercial title (fixes mgba.io/i/3023)</li>

  <li>Core: Handle relative paths for saves, screenshots, etc consistently (fixes
  mgba.io/i/2826)</li>

  <li>Core: Improve rumble emulation by averaging state over entire frame (fixes mgba.io/i/3232)</li>

  <li>Core: Add MD5 hashing for ROMs</li>

  <li>Core: Add support for specifying an arbitrary portable directory</li>

  <li>Core: Add SHA1 hashing for ROMs</li>

  <li>Core: Add callback for memoryBlocksChanged (fixes mgba.io/i/3640)</li>

  <li>Core: Pause a rewinding thread when empty instead of running one frame repeatedly</li>

  <li>FFmpeg: Add Ut Video option</li>

  <li>GB: Prevent incompatible BIOSes from being used on differing models</li>

  <li>GB: Allow use of some bootleg BIOSes</li>

  <li>GB MBC: Add M161 support for one Mani 4-in-1 multicart</li>

  <li>GB Memory: Decay cart bus eagerly when executing from RAM</li>

  <li>GB Serialize: Add missing savestate support for MBC6 and NT (newer)</li>

  <li>GBA: Improve detection of valid ELF ROMs</li>

  <li>GBA Audio: Remove broken XQ audio pending rewrite</li>

  <li>GBA BIOS: Move SoftReset implementation to assembly</li>

  <li>GBA BIOS: Prevent using known-broken "debug" BIOS</li>

  <li>GBA e-Reader: Use geometric mean instead of arithmetic mean when detecting parameters</li>

  <li>GBA e-Reader: Disable strict mode when scanning cards</li>

  <li>GBA Memory: Improve VRAM access stall cycle estimation</li>

  <li>GBA SIO: Rewrite lockstep driver for improved stability</li>

  <li>GBA Video: Add special circlular window handling in OpenGL renderer</li>

  <li>GBA Video: Disable window interpolation at 1× scale (fixes mgba.io/i/1810)</li>

  <li>Libretro: Add Super Game Boy Color support (closes mgba.io/i/3188)</li>

  <li>Libretro: Retry illuminance sensor initialization if it fails (fixes mgba.io/i/3786)</li>

  <li>mGUI: Enable auto-softpatching (closes mgba.io/i/2899)</li>

  <li>mGUI: Persist fast forwarding after closing menu (fixes mgba.io/i/2414)</li>

  <li>mGUI: Wrap around menu cursor when navigating past end (closes mgba.io/i/3356)</li>

  <li>Qt: Handle multiple save game files for disparate games separately (fixes mgba.io/i/2887)</li>

  <li>Qt: Remove maligned double-click-to-fullscreen shortcut (closes mgba.io/i/2632)</li>

  <li>Qt: Pass logging context through to video proxy thread (fixes mgba.io/i/3095)</li>

  <li>Qt: Show maker code and game version in ROM info</li>

  <li>Qt: Show a dummy shader settings tab if shaders aren''t supported</li>

  <li>Qt: Allow passing multiple games on command line for multiplayer (closes mgba.io/i/3061)</li>

  <li>Qt: Support building against Qt 6</li>

  <li>Qt: Add shortcuts to increment fast forward speed (mgba.io/i/2903)</li>

  <li>Qt: Enable ROM preloading by default</li>

  <li>Qt: Throttle fatal error dialogs</li>

  <li>Qt: Add save info to bug report logs</li>

  <li>Qt: Show filename of loaded TBL in memory view (closes mgba.io/i/2815)</li>

  <li>Qt: Increase gamepad polling frequency</li>

  <li>Qt: Show menu when right clicking too</li>

  <li>Qt: Allow menu bar to be temporarily hidden (closes mgba.io/i/1448)</li>

  <li>Qt: Add warning when a ROM is loaded from a temporary directory</li>

  <li>Qt: Sort shader uniforms based on order in file</li>

  <li>Qt: Allow downgrading across update channels</li>

  <li>Qt: Prevent both gyro and RTC sensors from being enabled at the same time</li>

  <li>Qt: Put fullscreen information in report view</li>

  <li>Qt: Add "clear console" menu item for the scripting view</li>

  <li>Qt: Replace save warning with a copy dialog (closes mgba.io/i/3637)</li>

  <li>Qt: Add "continue" button to debugger console</li>

  <li>Res: Port hq2x and OmniScale shaders from SameBoy</li>

  <li>Res: Port NSO-gba-colors shader (closes mgba.io/i/2834)</li>

  <li>Res: Update gba-colors shader (closes mgba.io/i/2976)</li>

  <li>Res: Port more Pokefan531 color shaders (closes mgba.io/i/3437)</li>

  <li>Res: Port MMPX shader</li>

  <li>Scripting: Add <code class="notranslate">callbacks:oneshot</code> for single-call
  callbacks</li>

  <li>SDL: Differentiate controllers based on serial number (fixes mgba.io/i/880)</li>

  <li>VFS: Fix loading 7-Zip files with Unicode filenames on Windows (fixes mbga.io/i/3823)</li>

  </ul>'
updated: '2026-12-24T04:30:25Z'
version: 0.11.0
wiki: https://github.com/mgba-emu/mgba/wiki
---
### Installation instructions

<div class="alert alert-info">These installation instructions have been automatically generated based on Universal-Updater's installation scripts</div>
<details class="alert alert-secondary"><summary>mgba.cia</summary>
<ol>
<li>Download <code>mGBA-0.11.0-3ds.7z</code></li>
<li>Extract <code>/mGBA-*-3ds*/cia/mgba.cia</code> from the 7z to <code>/cias/mgba.cia</code> on your SD card</li>
<li>Insert your SD card back into your 3DS and turn it on</li>
<li>Install and delete <code>/cias/mgba.cia</code> using FBI or GodMode9</li>
</ol>
</details>

<details class="alert alert-secondary"><summary>mgba.3dsx</summary>
<ol>
<li>Download <code>mGBA-0.11.0-3ds.7z</code></li>
<li>Extract <code>/mGBA-*-3ds*/3dsx/mgba.3dsx</code> from the 7z to <code>/3ds/mgba.3dsx</code> on your SD card</li>
</ol>
</details>

<details class="alert alert-secondary"><summary>[git] mgba.cia</summary>
<ol>
<li>Download <code>mGBA-build-latest-3ds.7z</code></li>
<li>Extract <code>/mGBA-*-3ds*/cia/mgba.cia</code> from the 7z to <code>/cias/mgba.cia</code> on your SD card</li>
<li>Insert your SD card back into your 3DS and turn it on</li>
<li>Install and delete <code>/cias/mgba.cia</code> using FBI or GodMode9</li>
</ol>
</details>

<details class="alert alert-secondary"><summary>[git] mgba.3dsx</summary>
<ol>
<li>Download <code>mGBA-build-latest-3ds.7z</code></li>
<li>Extract <code>/mGBA-*-3ds*/3dsx/mgba.3dsx</code> from the 7z to <code>/3ds/mgba.3dsx</code> on your SD card</li>
</ol>
</details>

