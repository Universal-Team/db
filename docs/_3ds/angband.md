---
author: The Angband team
avatar: https://avatars.githubusercontent.com/u/458884?v=4
categories:
- game
color: '#858585'
color_bg: '#808080'
created: '2010-10-29T01:17:48Z'
description: A free, single-player roguelike dungeon exploration game
download_filter: -(3ds|nds)\.zip
download_page: https://github.com/angband/angband/releases
downloads: {}
github: angband/angband
icon: https://github.com/angband.png?size=48
image: https://github.com/angband.png
image_length: 3824
layout: app
license: gpl-2.0
license_name: GNU General Public License v2.0
llm_generation: unknown
prerelease:
  download_page: https://github.com/angband/angband/releases/tag/4.2.6-317-g57ec343de
  downloads:
    Angband-4.2.6-317-g57ec343de-3ds.zip:
      size: 24697508
      size_str: 23 MiB
      url: https://github.com/angband/angband/releases/download/4.2.6-317-g57ec343de/Angband-4.2.6-317-g57ec343de-3ds.zip
    Angband-4.2.6-317-g57ec343de-nds.zip:
      size: 23332884
      size_str: 22 MiB
      url: https://github.com/angband/angband/releases/download/4.2.6-317-g57ec343de/Angband-4.2.6-317-g57ec343de-nds.zip
  update_notes: '<h2 dir="auto">What''s Changed</h2>

    <ul dir="auto">

    <li>Borg: judge each monster on its own in borg_flow_kill() by <a class="user-mention
    notranslate" data-hovercard-type="user" data-hovercard-url="/users/diegoami/hovercard"
    data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/diegoami">@diegoami</a>
    in <a class="commit-link" data-hovercard-type="commit" data-hovercard-url="https://github.com/angband/angband/commit/380ab30383abd8e8d184882c96d689d83f6fec86/hovercard"
    href="https://github.com/angband/angband/commit/380ab30383abd8e8d184882c96d689d83f6fec86"><tt>380ab30</tt></a></li>

    <li>win: Fix crash in Windows WM_PAINT handler caused by unsigned arithmetic by
    <a class="user-mention notranslate" data-hovercard-type="user" data-hovercard-url="/users/klaasvanaarsen/hovercard"
    data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/klaasvanaarsen">@klaasvanaarsen</a>
    in <a class="issue-link js-issue-link" data-error-text="Failed to load title"
    data-id="6584327860" data-permission-text="Title is private" data-url="https://github.com/angband/angband/issues/6853"
    data-hovercard-type="pull_request" data-hovercard-url="/angband/angband/pull/6853/hovercard"
    href="https://github.com/angband/angband/pull/6853">#6853</a></li>

    <li>borg: handle repeated commands by <a class="user-mention notranslate" data-hovercard-type="user"
    data-hovercard-url="/users/agoodman00/hovercard" data-octo-click="hovercard-link-click"
    data-octo-dimensions="link_type:self" href="https://github.com/agoodman00">@agoodman00</a>
    in <a class="commit-link" data-hovercard-type="commit" data-hovercard-url="https://github.com/angband/angband/commit/9e4fdff22be2e803850bccc43e28460b743ff080/hovercard"
    href="https://github.com/angband/angband/commit/9e4fdff22be2e803850bccc43e28460b743ff080"><tt>9e4fdff</tt></a></li>

    <li>borg: estimate monster health from the health bar by <a class="user-mention
    notranslate" data-hovercard-type="user" data-hovercard-url="/users/diegoami/hovercard"
    data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/diegoami">@diegoami</a>
    in <a class="commit-link" data-hovercard-type="commit" data-hovercard-url="https://github.com/angband/angband/commit/53a2faa393850935de35be94076f63741494f55c/hovercard"
    href="https://github.com/angband/angband/commit/53a2faa393850935de35be94076f63741494f55c"><tt>53a2faa</tt></a></li>

    <li>Borg: don''t rest for Recall into poison that kills first by <a class="user-mention
    notranslate" data-hovercard-type="user" data-hovercard-url="/users/diegoami/hovercard"
    data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/diegoami">@diegoami</a>
    in <a class="issue-link js-issue-link" data-error-text="Failed to load title"
    data-id="6654782661" data-permission-text="Title is private" data-url="https://github.com/angband/angband/issues/6864"
    data-hovercard-type="pull_request" data-hovercard-url="/angband/angband/pull/6864/hovercard"
    href="https://github.com/angband/angband/pull/6864">#6864</a></li>

    <li>Borg brand by <a class="user-mention notranslate" data-hovercard-type="user"
    data-hovercard-url="/users/agoodman00/hovercard" data-octo-click="hovercard-link-click"
    data-octo-dimensions="link_type:self" href="https://github.com/agoodman00">@agoodman00</a>
    in <a class="commit-link" data-hovercard-type="commit" data-hovercard-url="https://github.com/angband/angband/commit/d6649b9fcce5963d326c4383d57e783dcb32a604/hovercard"
    href="https://github.com/angband/angband/commit/d6649b9fcce5963d326c4383d57e783dcb32a604"><tt>d6649b9</tt></a></li>

    <li>Borg: light one grid less than the light''s strength in the light map by <a
    class="user-mention notranslate" data-hovercard-type="user" data-hovercard-url="/users/diegoami/hovercard"
    data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/diegoami">@diegoami</a>
    in <a class="commit-link" data-hovercard-type="commit" data-hovercard-url="https://github.com/angband/angband/commit/559d1c5d16c4a69addeeb70890cbfdccf6b651c4/hovercard"
    href="https://github.com/angband/angband/commit/559d1c5d16c4a69addeeb70890cbfdccf6b651c4"><tt>559d1c5</tt></a></li>

    <li>borg: better handling of haste by <a class="user-mention notranslate" data-hovercard-type="user"
    data-hovercard-url="/users/agoodman00/hovercard" data-octo-click="hovercard-link-click"
    data-octo-dimensions="link_type:self" href="https://github.com/agoodman00">@agoodman00</a>
    in <a class="commit-link" data-hovercard-type="commit" data-hovercard-url="https://github.com/angband/angband/commit/25122558fc599061ec23787cfa28802039896b08/hovercard"
    href="https://github.com/angband/angband/commit/25122558fc599061ec23787cfa28802039896b08"><tt>2512255</tt></a></li>

    <li>doxygen: restructure comments in p*.h and r*.h to be more useful by <a class="user-mention
    notranslate" data-hovercard-type="user" data-hovercard-url="/users/backwardsEric/hovercard"
    data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/backwardsEric">@backwardsEric</a>
    in <a class="issue-link js-issue-link" data-error-text="Failed to load title"
    data-id="6504885457" data-permission-text="Title is private" data-url="https://github.com/angband/angband/issues/6840"
    data-hovercard-type="pull_request" data-hovercard-url="/angband/angband/pull/6840/hovercard"
    href="https://github.com/angband/angband/pull/6840">#6840</a></li>

    <li>doxygen:  fix .c files missing brief descriptions in the file list by <a class="user-mention
    notranslate" data-hovercard-type="user" data-hovercard-url="/users/backwardsEric/hovercard"
    data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/backwardsEric">@backwardsEric</a>
    in <a class="issue-link js-issue-link" data-error-text="Failed to load title"
    data-id="6505202254" data-permission-text="Title is private" data-url="https://github.com/angband/angband/issues/6841"
    data-hovercard-type="pull_request" data-hovercard-url="/angband/angband/pull/6841/hovercard"
    href="https://github.com/angband/angband/pull/6841">#6841</a></li>

    <li>Refactor option page indexing slightly by <a class="user-mention notranslate"
    data-hovercard-type="user" data-hovercard-url="/users/backwardsEric/hovercard"
    data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/backwardsEric">@backwardsEric</a>
    in <a class="issue-link js-issue-link" data-error-text="Failed to load title"
    data-id="6513733898" data-permission-text="Title is private" data-url="https://github.com/angband/angband/issues/6843"
    data-hovercard-type="pull_request" data-hovercard-url="/angband/angband/pull/6843/hovercard"
    href="https://github.com/angband/angband/pull/6843">#6843</a></li>

    <li>randarts: compute tv_freq''s elements more efficiently by <a class="user-mention
    notranslate" data-hovercard-type="user" data-hovercard-url="/users/backwardsEric/hovercard"
    data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/backwardsEric">@backwardsEric</a>
    in <a class="issue-link js-issue-link" data-error-text="Failed to load title"
    data-id="6563053267" data-permission-text="Title is private" data-url="https://github.com/angband/angband/issues/6847"
    data-hovercard-type="pull_request" data-hovercard-url="/angband/angband/pull/6847/hovercard"
    href="https://github.com/angband/angband/pull/6847">#6847</a></li>

    <li>Remove "code:" lines from chest-trap.txt and the related parsing code by <a
    class="user-mention notranslate" data-hovercard-type="user" data-hovercard-url="/users/backwardsEric/hovercard"
    data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/backwardsEric">@backwardsEric</a>
    in <a class="issue-link js-issue-link" data-error-text="Failed to load title"
    data-id="6574687007" data-permission-text="Title is private" data-url="https://github.com/angband/angband/issues/6850"
    data-hovercard-type="pull_request" data-hovercard-url="/angband/angband/pull/6850/hovercard"
    href="https://github.com/angband/angband/pull/6850">#6850</a></li>

    <li>tests: correct unused macro warning by <a class="user-mention notranslate"
    data-hovercard-type="user" data-hovercard-url="/users/backwardsEric/hovercard"
    data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/backwardsEric">@backwardsEric</a>
    in <a class="issue-link js-issue-link" data-error-text="Failed to load title"
    data-id="6583771750" data-permission-text="Title is private" data-url="https://github.com/angband/angband/issues/6851"
    data-hovercard-type="pull_request" data-hovercard-url="/angband/angband/pull/6851/hovercard"
    href="https://github.com/angband/angband/pull/6851">#6851</a></li>

    <li>doxygen: use more markup in UI headers by <a class="user-mention notranslate"
    data-hovercard-type="user" data-hovercard-url="/users/backwardsEric/hovercard"
    data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/backwardsEric">@backwardsEric</a>
    in <a class="issue-link js-issue-link" data-error-text="Failed to load title"
    data-id="6584011419" data-permission-text="Title is private" data-url="https://github.com/angband/angband/issues/6852"
    data-hovercard-type="pull_request" data-hovercard-url="/angband/angband/pull/6852/hovercard"
    href="https://github.com/angband/angband/pull/6852">#6852</a></li>

    <li>Allow learning RF_REGENERATE by observation by <a class="user-mention notranslate"
    data-hovercard-type="user" data-hovercard-url="/users/backwardsEric/hovercard"
    data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/backwardsEric">@backwardsEric</a>
    in <a class="issue-link js-issue-link" data-error-text="Failed to load title"
    data-id="6586113847" data-permission-text="Title is private" data-url="https://github.com/angband/angband/issues/6855"
    data-hovercard-type="pull_request" data-hovercard-url="/angband/angband/pull/6855/hovercard"
    href="https://github.com/angband/angband/pull/6855">#6855</a></li>

    <li>Add text for frightened flag to monster recall by <a class="user-mention notranslate"
    data-hovercard-type="user" data-hovercard-url="/users/backwardsEric/hovercard"
    data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/backwardsEric">@backwardsEric</a>
    in <a class="issue-link js-issue-link" data-error-text="Failed to load title"
    data-id="6586222552" data-permission-text="Title is private" data-url="https://github.com/angband/angband/issues/6856"
    data-hovercard-type="pull_request" data-hovercard-url="/angband/angband/pull/6856/hovercard"
    href="https://github.com/angband/angband/pull/6856">#6856</a></li>

    <li>SDL2: for dialogs and their controls, set position before calling resize by
    <a class="user-mention notranslate" data-hovercard-type="user" data-hovercard-url="/users/backwardsEric/hovercard"
    data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/backwardsEric">@backwardsEric</a>
    in <a class="issue-link js-issue-link" data-error-text="Failed to load title"
    data-id="6606113677" data-permission-text="Title is private" data-url="https://github.com/angband/angband/issues/6857"
    data-hovercard-type="pull_request" data-hovercard-url="/angband/angband/pull/6857/hovercard"
    href="https://github.com/angband/angband/pull/6857">#6857</a></li>

    <li>SDL2: correct some comments by <a class="user-mention notranslate" data-hovercard-type="user"
    data-hovercard-url="/users/backwardsEric/hovercard" data-octo-click="hovercard-link-click"
    data-octo-dimensions="link_type:self" href="https://github.com/backwardsEric">@backwardsEric</a>
    in <a class="issue-link js-issue-link" data-error-text="Failed to load title"
    data-id="6606447914" data-permission-text="Title is private" data-url="https://github.com/angband/angband/issues/6858"
    data-hovercard-type="pull_request" data-hovercard-url="/angband/angband/pull/6858/hovercard"
    href="https://github.com/angband/angband/pull/6858">#6858</a></li>

    <li>Use artifact''s activation message when the activation itself has no message
    by <a class="user-mention notranslate" data-hovercard-type="user" data-hovercard-url="/users/backwardsEric/hovercard"
    data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/backwardsEric">@backwardsEric</a>
    in <a class="issue-link js-issue-link" data-error-text="Failed to load title"
    data-id="6610926815" data-permission-text="Title is private" data-url="https://github.com/angband/angband/issues/6860"
    data-hovercard-type="pull_request" data-hovercard-url="/angband/angband/pull/6860/hovercard"
    href="https://github.com/angband/angband/pull/6860">#6860</a></li>

    </ul>

    <p dir="auto"><strong>Full Changelog</strong>: <a class="commit-link" href="https://github.com/angband/angband/compare/4.2.6-297-gc14fa18b0...4.2.6-317-g57ec343de"><tt>4.2.6-297-gc14fa18b0...4.2.6-317-g57ec343de</tt></a></p>'
  update_notes_md: '## What''s Changed

    * Borg: judge each monster on its own in borg_flow_kill() by @diegoami in https://github.com/angband/angband/commit/380ab30383abd8e8d184882c96d689d83f6fec86

    * win: Fix crash in Windows WM_PAINT handler caused by unsigned arithmetic by
    @klaasvanaarsen in https://github.com/angband/angband/pull/6853

    * borg: handle repeated commands by @agoodman00 in https://github.com/angband/angband/commit/9e4fdff22be2e803850bccc43e28460b743ff080

    * borg: estimate monster health from the health bar by @diegoami in https://github.com/angband/angband/commit/53a2faa393850935de35be94076f63741494f55c

    * Borg: don''t rest for Recall into poison that kills first by @diegoami in https://github.com/angband/angband/pull/6864

    * Borg brand by @agoodman00 in https://github.com/angband/angband/commit/d6649b9fcce5963d326c4383d57e783dcb32a604

    * Borg: light one grid less than the light''s strength in the light map by @diegoami
    in https://github.com/angband/angband/commit/559d1c5d16c4a69addeeb70890cbfdccf6b651c4

    * borg: better handling of haste by @agoodman00 in https://github.com/angband/angband/commit/25122558fc599061ec23787cfa28802039896b08

    * doxygen: restructure comments in p*.h and r*.h to be more useful by @backwardsEric
    in https://github.com/angband/angband/pull/6840

    * doxygen:  fix .c files missing brief descriptions in the file list by @backwardsEric
    in https://github.com/angband/angband/pull/6841

    * Refactor option page indexing slightly by @backwardsEric in https://github.com/angband/angband/pull/6843

    * randarts: compute tv_freq''s elements more efficiently by @backwardsEric in
    https://github.com/angband/angband/pull/6847

    * Remove "code:" lines from chest-trap.txt and the related parsing code by @backwardsEric
    in https://github.com/angband/angband/pull/6850

    * tests: correct unused macro warning by @backwardsEric in https://github.com/angband/angband/pull/6851

    * doxygen: use more markup in UI headers by @backwardsEric in https://github.com/angband/angband/pull/6852

    * Allow learning RF_REGENERATE by observation by @backwardsEric in https://github.com/angband/angband/pull/6855

    * Add text for frightened flag to monster recall by @backwardsEric in https://github.com/angband/angband/pull/6856

    * SDL2: for dialogs and their controls, set position before calling resize by
    @backwardsEric in https://github.com/angband/angband/pull/6857

    * SDL2: correct some comments by @backwardsEric in https://github.com/angband/angband/pull/6858

    * Use artifact''s activation message when the activation itself has no message
    by @backwardsEric in https://github.com/angband/angband/pull/6860



    **Full Changelog**: https://github.com/angband/angband/compare/4.2.6-297-gc14fa18b0...4.2.6-317-g57ec343de'
  updated: '2026-12-01T12:21:21Z'
  version: 4.2.6-317-g57ec343de
  version_title: 4.2.6-317-g57ec343de
source: https://github.com/angband/angband
stars: 1596
systems:
- 3DS
- DS
title: Angband
unique_ids:
- '0x616E6'
update_notes: '<p dir="auto">This version includes changes to device activation, many
  corrections and improvements to the borg automatic player, and several bug fixes.  Changes
  affecting gameplay are:</p>

  <ul dir="auto">

  <li>Like digging, failure to activate a magical device automatically retries the
  activation until successful or disturbed.  Make utility devices, elemental rings,
  and dragon armor easier to activate.  Devices to slow monsters, wands of fire balls
  and dragon''s flame, rods of fire bolts, and rods of treasure location are now more
  difficult to activate.  Change the activation difficulties for artifacts so they
  are better aligned with the nature of the activation.  Change a constant in the
  failure rate calculation to tighten the transition from high to low failure rates:  effects
  that change a player''s device skill will have more of an impact if the skill is
  close to the activation difficulty for the device.</li>

  <li>When following a precomputed path (moving to a grid designated by the mouse,
  targeting interface, or autoexplore commands) automatically open doors or clear
  impassable rubble and continue moving when the neighbors of the door or rubble are
  known.</li>

  <li>Object descriptions now include the effect of curses in the displayed hit, damage,
  and armor class values.</li>

  <li>Messages for detection now distinguish between gold on the floor and other objects
  (thanks to PowerDiver).</li>

  <li>Objects and spells that used SPOT effects with LIGHT_WEAK or DARK_WEAK now use
  SPHERE instead so they can not damage the player.</li>

  <li>Change the target handling for a druid''s Lightning Strike:  do not require
  a known grid and target the player if the target is given as a direction or is not
  a passable grid in the line of sight.</li>

  <li>If a necromancer''s Command spell is resisted, deduct mana and take a turn (thanks
  to RegalStar).</li>

  <li>Mithril arrows and shots weigh 50% less; mithril shots ignore acid and fire
  (thanks to edz314).</li>

  <li>Increase the curse removal power of staves of remove curse to distinguish them
  from scrolls of remove curse (thanks to Mitze).</li>

  <li>Increase the escorts for Grishnákh and Golfimbul:  both can also have cave orcs
  as escorts.</li>

  <li>Change the edges of the Cracks of Doom vault so magic mapping clearly identifies
  the entrances (thanks to Mikolaj).</li>

  <li>Change handling of keymaps so the keymap aborts when the next key does not correspond
  to a command, a command fails due to a missing prerequisite or to a player confirmation
  from an inscription check.  Rework how directions are extracted from a keymap.  Allow
  for a keymap trigger whose action starts with ESCAPE to break out of many prompts
  (thanks to PowerWyrm).</li>

  <li>Add an option, autoexplore_commands, to have ''p'' move to the player to the
  nearest unexplored location and modify the existing ''&gt;'' and ''&lt;'' commands
  to move the player to the nearest staircase of the appropriate type when not on
  a staircase (thanks to memmaker).  Whether or not that option is set, add to the
  looking or targeting interface so ''&gt;'' or ''&lt;'' move the cursor to the nearest
  appropriate staircase from where the cursor was and ''x'' moves the cursor to the
  nearest unexplored location to where the cursor was (thanks to Gwarl).</li>

  <li>The notifications shown when the show_damage option is on now include information
  about damage due to effects from spells or magic devices.  Notifications about damage
  to the player now take into account damage reduction and invulnerability.</li>

  </ul>

  <p dir="auto">There are a handful of notable changes to the Windows front end (thanks
  to Klaas van Aarsen):</p>

  <ul dir="auto">

  <li>With tiles, the map displayed by ''M'' now uses the algorithm that Options-&gt;Map
  used.  Options-&gt;Map has been removed.</li>

  <li>Subwindows can have more than 256 rows or columns without drawing artifacts.</li>

  </ul>

  <p dir="auto">The handling of the SDL2 frontend''s menus has been rewritten.  Game
  controller events are now mapped to keystrokes to invoke commands in the game (thanks
  to Alberto Mardegan).</p>

  <p dir="auto">The changes for the borg automatic player are too numerous to list
  individually.  They correct many crashes, instances where manual intervention was
  needed to allow the borg to make progress, jumping into lava, or cases where the
  borg misused a spell (thanks to Adam Goodman, Aodhlin, Jordan Philyaw, and NetBrian).</p>

  <p dir="auto">There is one change that can break compatibility with a game in progress
  or prevent reuse of a randart file from earlier versions of 4.2:  the misnamed FIRE_BOLT72
  activation is now FIRE_BALL72.  If a game in progress uses randarts and an artifact
  has that activation, the randart file will fail to load.  A workaround is to edit
  the randart file and replace FIRE_BOLT72 with FIRE_BALL72.</p>

  <p dir="auto">Prebuilt binaries for NDS and 3ds are no longer available.  Patches
  to restore building Angband for those systems are welcome.</p>'
updated: '2025-12-16T06:19:40Z'
version: 4.2.6
version_title: Release 4.2.6
---
Angband is a graphical dungeon adventure game that uses textual characters to represent the walls and floors of a dungeon and the inhabitants therein, in the vein of games like NetHack and Rogue. If you need help in-game, press ?.

### Installation instructions

<div class="alert alert-info">These installation instructions have been automatically generated based on Universal-Updater's installation scripts</div>
<details class="alert alert-secondary"><summary>[prerelease] Angband-4.2.6-317-g57ec343de.3dsx</summary>
<ol>
<li>Download <code>Angband-4.2.6-317-g57ec343de-3ds.zip</code></li>
<li>Extract <code>/Angband-4.2.6-317-g57ec343de.3dsx</code> from the zip to <code>/3ds/Angband-4.2.6-317-g57ec343de.3dsx</code> on your SD card</li>
<li>Extract the contents of <code>/angband/</code> from the zip to <code>/angband/</code> on your SD card</li>
</ol>
</details>

<details class="alert alert-secondary"><summary>[prerelease] Angband-4.2.6-317-g57ec343de.cia</summary>
<ol>
<li>Download <code>Angband-4.2.6-317-g57ec343de-3ds.zip</code></li>
<li>Extract <code>/Angband-4.2.6-317-g57ec343de.cia</code> from the zip to <code>/cias/Angband-4.2.6-317-g57ec343de.cia</code> on your SD card</li>
<li>Extract the contents of <code>/angband/</code> from the zip to <code>/angband/</code> on your SD card</li>
<li>Insert your SD card back into your 3DS and turn it on</li>
<li>Install and delete <code>/cias/Angband-4.2.6-317-g57ec343de.cia</code> using FBI or GodMode9</li>
</ol>
</details>

<details class="alert alert-secondary"><summary>[prerelease] Angband-4.2.6-317-g57ec343de.nds</summary>
<ol>
<li>Download <code>Angband-4.2.6-317-g57ec343de-nds.zip</code></li>
<li>Extract <code>/Angband-4.2.6-317-g57ec343de.nds</code> from the zip to where you keep NDS files on your SD card</li>
<li>Extract the contents of <code>/angband/</code> from the zip to <code>/angband/</code> on your SD card</li>
</ol>
</details>

