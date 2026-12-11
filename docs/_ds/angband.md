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
  download_page: https://github.com/angband/angband/releases/tag/4.2.6-333-g87994255b
  downloads:
    Angband-4.2.6-333-g87994255b-3ds.zip:
      size: 24697720
      size_str: 23 MiB
      url: https://github.com/angband/angband/releases/download/4.2.6-333-g87994255b/Angband-4.2.6-333-g87994255b-3ds.zip
    Angband-4.2.6-333-g87994255b-nds.zip:
      size: 23333812
      size_str: 22 MiB
      url: https://github.com/angband/angband/releases/download/4.2.6-333-g87994255b/Angband-4.2.6-333-g87994255b-nds.zip
  update_notes: '<h2 dir="auto">What''s Changed</h2>

    <ul dir="auto">

    <li>borg: handle zero hp kills by <a class="user-mention notranslate" data-hovercard-type="user"
    data-hovercard-url="/users/agoodman00/hovercard" data-octo-click="hovercard-link-click"
    data-octo-dimensions="link_type:self" href="https://github.com/agoodman00">@agoodman00</a>
    in <a class="issue-link js-issue-link" data-error-text="Failed to load title"
    data-id="6730745104" data-permission-text="Title is private" data-url="https://github.com/angband/angband/issues/6886"
    data-hovercard-type="pull_request" data-hovercard-url="/angband/angband/pull/6886/hovercard"
    href="https://github.com/angband/angband/pull/6886">#6886</a></li>

    <li>Only decrement curse timeout if positive by <a class="user-mention notranslate"
    data-hovercard-type="user" data-hovercard-url="/users/backwardsEric/hovercard"
    data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/backwardsEric">@backwardsEric</a>
    in <a class="issue-link js-issue-link" data-error-text="Failed to load title"
    data-id="6660526206" data-permission-text="Title is private" data-url="https://github.com/angband/angband/issues/6866"
    data-hovercard-type="pull_request" data-hovercard-url="/angband/angband/pull/6866/hovercard"
    href="https://github.com/angband/angband/pull/6866">#6866</a></li>

    <li>Only perform idle updates when waiting for a command by <a class="user-mention
    notranslate" data-hovercard-type="user" data-hovercard-url="/users/backwardsEric/hovercard"
    data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/backwardsEric">@backwardsEric</a>
    in <a class="issue-link js-issue-link" data-error-text="Failed to load title"
    data-id="6666106747" data-permission-text="Title is private" data-url="https://github.com/angband/angband/issues/6867"
    data-hovercard-type="pull_request" data-hovercard-url="/angband/angband/pull/6867/hovercard"
    href="https://github.com/angband/angband/pull/6867">#6867</a></li>

    <li>In process_player(), drop redraw requests for the monster recall subwindow
    by <a class="user-mention notranslate" data-hovercard-type="user" data-hovercard-url="/users/backwardsEric/hovercard"
    data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/backwardsEric">@backwardsEric</a>
    in <a class="issue-link js-issue-link" data-error-text="Failed to load title"
    data-id="6672510055" data-permission-text="Title is private" data-url="https://github.com/angband/angband/issues/6871"
    data-hovercard-type="pull_request" data-hovercard-url="/angband/angband/pull/6871/hovercard"
    href="https://github.com/angband/angband/pull/6871">#6871</a></li>

    <li>Clear character_dungeon just before the current cave is cleaned up by <a class="user-mention
    notranslate" data-hovercard-type="user" data-hovercard-url="/users/backwardsEric/hovercard"
    data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/backwardsEric">@backwardsEric</a>
    in <a class="issue-link js-issue-link" data-error-text="Failed to load title"
    data-id="6679178010" data-permission-text="Title is private" data-url="https://github.com/angband/angband/issues/6874"
    data-hovercard-type="pull_request" data-hovercard-url="/angband/angband/pull/6874/hovercard"
    href="https://github.com/angband/angband/pull/6874">#6874</a></li>

    <li>lore: move more count increments to mon-lore.c by <a class="user-mention notranslate"
    data-hovercard-type="user" data-hovercard-url="/users/backwardsEric/hovercard"
    data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/backwardsEric">@backwardsEric</a>
    in <a class="issue-link js-issue-link" data-error-text="Failed to load title"
    data-id="6683270250" data-permission-text="Title is private" data-url="https://github.com/angband/angband/issues/6875"
    data-hovercard-type="pull_request" data-hovercard-url="/angband/angband/pull/6875/hovercard"
    href="https://github.com/angband/angband/pull/6875">#6875</a></li>

    <li>Use lore_learn_flags() rather than flags_set() when learning mind flags by
    <a class="user-mention notranslate" data-hovercard-type="user" data-hovercard-url="/users/backwardsEric/hovercard"
    data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/backwardsEric">@backwardsEric</a>
    in <a class="issue-link js-issue-link" data-error-text="Failed to load title"
    data-id="6683605279" data-permission-text="Title is private" data-url="https://github.com/angband/angband/issues/6877"
    data-hovercard-type="pull_request" data-hovercard-url="/angband/angband/pull/6877/hovercard"
    href="https://github.com/angband/angband/pull/6877">#6877</a></li>

    <li>lore: include RF_STUPID in the recall of a monster''s spell casting by <a
    class="user-mention notranslate" data-hovercard-type="user" data-hovercard-url="/users/backwardsEric/hovercard"
    data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/backwardsEric">@backwardsEric</a>
    in <a class="issue-link js-issue-link" data-error-text="Failed to load title"
    data-id="6687760414" data-permission-text="Title is private" data-url="https://github.com/angband/angband/issues/6879"
    data-hovercard-type="pull_request" data-hovercard-url="/angband/angband/pull/6879/hovercard"
    href="https://github.com/angband/angband/pull/6879">#6879</a></li>

    <li>lore: fix regression incrementing spell cast counts by <a class="user-mention
    notranslate" data-hovercard-type="user" data-hovercard-url="/users/backwardsEric/hovercard"
    data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/backwardsEric">@backwardsEric</a>
    in <a class="issue-link js-issue-link" data-error-text="Failed to load title"
    data-id="6687976926" data-permission-text="Title is private" data-url="https://github.com/angband/angband/issues/6880"
    data-hovercard-type="pull_request" data-hovercard-url="/angband/angband/pull/6880/hovercard"
    href="https://github.com/angband/angband/pull/6880">#6880</a></li>

    <li>unit tests: tweak the testing of trap parsing by <a class="user-mention notranslate"
    data-hovercard-type="user" data-hovercard-url="/users/backwardsEric/hovercard"
    data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/backwardsEric">@backwardsEric</a>
    in <a class="issue-link js-issue-link" data-error-text="Failed to load title"
    data-id="6706095511" data-permission-text="Title is private" data-url="https://github.com/angband/angband/issues/6881"
    data-hovercard-type="pull_request" data-hovercard-url="/angband/angband/pull/6881/hovercard"
    href="https://github.com/angband/angband/pull/6881">#6881</a></li>

    <li>chest traps: reorder initializations to better handle out-of-order lines by
    <a class="user-mention notranslate" data-hovercard-type="user" data-hovercard-url="/users/backwardsEric/hovercard"
    data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/backwardsEric">@backwardsEric</a>
    in <a class="issue-link js-issue-link" data-error-text="Failed to load title"
    data-id="6721814232" data-permission-text="Title is private" data-url="https://github.com/angband/angband/issues/6883"
    data-hovercard-type="pull_request" data-hovercard-url="/angband/angband/pull/6883/hovercard"
    href="https://github.com/angband/angband/pull/6883">#6883</a></li>

    <li>chest traps: plug memory leaks if parsing an "expr:" line returns early by
    <a class="user-mention notranslate" data-hovercard-type="user" data-hovercard-url="/users/backwardsEric/hovercard"
    data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/backwardsEric">@backwardsEric</a>
    in <a class="issue-link js-issue-link" data-error-text="Failed to load title"
    data-id="6721855951" data-permission-text="Title is private" data-url="https://github.com/angband/angband/issues/6884"
    data-hovercard-type="pull_request" data-hovercard-url="/angband/angband/pull/6884/hovercard"
    href="https://github.com/angband/angband/pull/6884">#6884</a></li>

    <li>SDL2: be more consistent about handling disabled menu/dialog controls by <a
    class="user-mention notranslate" data-hovercard-type="user" data-hovercard-url="/users/backwardsEric/hovercard"
    data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/backwardsEric">@backwardsEric</a>
    in <a class="issue-link js-issue-link" data-error-text="Failed to load title"
    data-id="6721959891" data-permission-text="Title is private" data-url="https://github.com/angband/angband/issues/6885"
    data-hovercard-type="pull_request" data-hovercard-url="/angband/angband/pull/6885/hovercard"
    href="https://github.com/angband/angband/pull/6885">#6885</a></li>

    <li>doxygen: use more markup in the o*.h headers by <a class="user-mention notranslate"
    data-hovercard-type="user" data-hovercard-url="/users/backwardsEric/hovercard"
    data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/backwardsEric">@backwardsEric</a>
    in <a class="issue-link js-issue-link" data-error-text="Failed to load title"
    data-id="6755732931" data-permission-text="Title is private" data-url="https://github.com/angband/angband/issues/6891"
    data-hovercard-type="pull_request" data-hovercard-url="/angband/angband/pull/6891/hovercard"
    href="https://github.com/angband/angband/pull/6891">#6891</a></li>

    <li>Remove ui_player_module and ui_equip_cmp_module by <a class="user-mention
    notranslate" data-hovercard-type="user" data-hovercard-url="/users/backwardsEric/hovercard"
    data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/backwardsEric">@backwardsEric</a>
    in <a class="issue-link js-issue-link" data-error-text="Failed to load title"
    data-id="6756777890" data-permission-text="Title is private" data-url="https://github.com/angband/angband/issues/6892"
    data-hovercard-type="pull_request" data-hovercard-url="/angband/angband/pull/6892/hovercard"
    href="https://github.com/angband/angband/pull/6892">#6892</a></li>

    </ul>

    <p dir="auto"><strong>Full Changelog</strong>: <a class="commit-link" href="https://github.com/angband/angband/compare/4.2.6-317-g57ec343de...4.2.6-333-g87994255b"><tt>4.2.6-317-g57ec343de...4.2.6-333-g87994255b</tt></a></p>'
  update_notes_md: '## What''s Changed

    * borg: handle zero hp kills by @agoodman00 in https://github.com/angband/angband/pull/6886

    * Only decrement curse timeout if positive by @backwardsEric in https://github.com/angband/angband/pull/6866

    * Only perform idle updates when waiting for a command by @backwardsEric in https://github.com/angband/angband/pull/6867

    * In process_player(), drop redraw requests for the monster recall subwindow by
    @backwardsEric in https://github.com/angband/angband/pull/6871

    * Clear character_dungeon just before the current cave is cleaned up by @backwardsEric
    in https://github.com/angband/angband/pull/6874

    * lore: move more count increments to mon-lore.c by @backwardsEric in https://github.com/angband/angband/pull/6875

    * Use lore_learn_flags() rather than flags_set() when learning mind flags by @backwardsEric
    in https://github.com/angband/angband/pull/6877

    * lore: include RF_STUPID in the recall of a monster''s spell casting by @backwardsEric
    in https://github.com/angband/angband/pull/6879

    * lore: fix regression incrementing spell cast counts by @backwardsEric in https://github.com/angband/angband/pull/6880

    * unit tests: tweak the testing of trap parsing by @backwardsEric in https://github.com/angband/angband/pull/6881

    * chest traps: reorder initializations to better handle out-of-order lines by
    @backwardsEric in https://github.com/angband/angband/pull/6883

    * chest traps: plug memory leaks if parsing an "expr:" line returns early by @backwardsEric
    in https://github.com/angband/angband/pull/6884

    * SDL2: be more consistent about handling disabled menu/dialog controls by @backwardsEric
    in https://github.com/angband/angband/pull/6885

    * doxygen: use more markup in the o*.h headers by @backwardsEric in https://github.com/angband/angband/pull/6891

    * Remove ui_player_module and ui_equip_cmp_module by @backwardsEric in https://github.com/angband/angband/pull/6892



    **Full Changelog**: https://github.com/angband/angband/compare/4.2.6-317-g57ec343de...4.2.6-333-g87994255b'
  updated: '2026-12-08T12:20:28Z'
  version: 4.2.6-333-g87994255b
  version_title: 4.2.6-333-g87994255b
source: https://github.com/angband/angband
stars: 1597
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
<details class="alert alert-secondary"><summary>[prerelease] Angband-4.2.6-333-g87994255b.3dsx</summary>
<ol>
<li>Download <code>Angband-4.2.6-333-g87994255b-3ds.zip</code></li>
<li>Extract <code>/Angband-4.2.6-333-g87994255b.3dsx</code> from the zip to <code>/3ds/Angband-4.2.6-333-g87994255b.3dsx</code> on your SD card</li>
<li>Extract the contents of <code>/angband/</code> from the zip to <code>/angband/</code> on your SD card</li>
</ol>
</details>

<details class="alert alert-secondary"><summary>[prerelease] Angband-4.2.6-333-g87994255b.cia</summary>
<ol>
<li>Download <code>Angband-4.2.6-333-g87994255b-3ds.zip</code></li>
<li>Extract <code>/Angband-4.2.6-333-g87994255b.cia</code> from the zip to <code>/cias/Angband-4.2.6-333-g87994255b.cia</code> on your SD card</li>
<li>Extract the contents of <code>/angband/</code> from the zip to <code>/angband/</code> on your SD card</li>
<li>Insert your SD card back into your 3DS and turn it on</li>
<li>Install and delete <code>/cias/Angband-4.2.6-333-g87994255b.cia</code> using FBI or GodMode9</li>
</ol>
</details>

<details class="alert alert-secondary"><summary>[prerelease] Angband-4.2.6-333-g87994255b.nds</summary>
<ol>
<li>Download <code>Angband-4.2.6-333-g87994255b-nds.zip</code></li>
<li>Extract <code>/Angband-4.2.6-333-g87994255b.nds</code> from the zip to where you keep NDS files on your SD card</li>
<li>Extract the contents of <code>/angband/</code> from the zip to <code>/angband/</code> on your SD card</li>
</ol>
</details>

