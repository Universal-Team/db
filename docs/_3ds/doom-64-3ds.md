---
author: Computer-Freak-2004
avatar: https://avatars.githubusercontent.com/u/89689115?v=4
categories:
- game-port
color: '#501a00'
color_bg: '#501a00'
created: '2026-11-25T19:12:31Z'
description: Doom 64 port to the 3DS
download_page: https://github.com/Computer-Freak-2004/doom64-3ds/releases
downloads:
  doom64-3ds-v1.1.1.zip:
    size: 1157244
    size_str: 1 MiB
    url: https://github.com/Computer-Freak-2004/doom64-3ds/releases/download/v1.1.1/doom64-3ds-v1.1.1.zip
github: Computer-Freak-2004/doom64-3ds
icon: https://raw.githubusercontent.com/Computer-Freak-2004/doom64-3ds/refs/heads/main/assets/icon.png
image: https://raw.githubusercontent.com/Computer-Freak-2004/doom64-3ds/refs/heads/main/assets/banner.png
image_length: 55958
layout: app
license: gpl-2.0
license_name: GNU General Public License v2.0
llm_generation: 'yes'
preinstall_message: 'The Doom 64 game files need to be generated with the WadGen tool
  before playing. Refer to the Quick Start section in the README for details:

  github.com/Computer-Freak-2004/doom64-3ds'
recent_releases: 4
release_is_git: false
screenshots:
- description: 1_lvl1
  url: https://db.universal-team.net/assets/images/screenshots/doom-64-3ds/1_lvl1.png
- description: 2_lvl13
  url: https://db.universal-team.net/assets/images/screenshots/doom-64-3ds/2_lvl13.png
- description: 3_lvl4_menu
  url: https://db.universal-team.net/assets/images/screenshots/doom-64-3ds/3_lvl4_menu.png
- description: 4_lvl23_menu
  url: https://db.universal-team.net/assets/images/screenshots/doom-64-3ds/4_lvl23_menu.png
- description: 5_lvl34
  url: https://db.universal-team.net/assets/images/screenshots/doom-64-3ds/5_lvl34.png
- description: 6_lvl37
  url: https://db.universal-team.net/assets/images/screenshots/doom-64-3ds/6_lvl37.png
source: https://github.com/Computer-Freak-2004/doom64-3ds
stars: 4
systems:
- 3DS
title: Doom 64 3DS
unique_ids:
- '0xD643D'
update_notes: '<p dir="auto"><strong>Before playing:</strong> follow the <a href="https://github.com/Computer-Freak-2004/doom64-3ds#quick-start">Quick
  Start</a> in the README. You need to create <code class="notranslate">DOOM64.WAD</code>
  and <code class="notranslate">DOOMSND.SF2</code> with WadGen (included in the zip)
  from your own Doom 64 N64 ROM or the <code class="notranslate">DOOM64.WAD</code>
  of the 2020 Nightdive Remaster.</p>

  <p dir="auto">If you already have a WAD from version 1.0 or 1.1, it still works,
  you don''t need to create it again.</p>

  <h2 dir="auto">Changes</h2>

  <h3 dir="auto">Bugfixes</h3>

  <ul dir="auto">

  <li>The sky is drawn behind the walls in 3D (<a class="issue-link js-issue-link"
  data-error-text="Failed to load title" data-id="7393427427" data-permission-text="Title
  is private" data-url="https://github.com/Computer-Freak-2004/doom64-3ds/issues/3"
  data-hovercard-type="issue" data-hovercard-url="/Computer-Freak-2004/doom64-3ds/issues/3/hovercard"
  href="https://github.com/Computer-Freak-2004/doom64-3ds/issues/3">#3</a>)</li>

  <li>A new game no longer keeps the demon keys and the backpack of a loaded save</li>

  <li>The backpack works correctly after dying</li>

  <li>Fixed a crash when loading a save made while the Unmaker laser fades</li>

  </ul>

  <h3 dir="auto">Display</h3>

  <ul dir="auto">

  <li>The map shows everything that needs a key in the color of the key</li>

  <li>Secret messages are shown in yellow on their own line, with the new "You found
  a secret item!" (as in the Remaster)</li>

  <li>Stronger lightning</li>

  <li>The credits have a new page with the Doom64 EX fan credits and the 3DS port</li>

  </ul>

  <h3 dir="auto">Controls</h3>

  <ul dir="auto">

  <li>New C-Stick deadzone slider in the controls menu (<a class="issue-link js-issue-link"
  data-error-text="Failed to load title" data-id="7412294326" data-permission-text="Title
  is private" data-url="https://github.com/Computer-Freak-2004/doom64-3ds/issues/4"
  data-hovercard-type="issue" data-hovercard-url="/Computer-Freak-2004/doom64-3ds/issues/4/hovercard"
  href="https://github.com/Computer-Freak-2004/doom64-3ds/issues/4">#4</a>)</li>

  </ul>

  <p dir="auto">Full changelog: <a href="https://github.com/Computer-Freak-2004/doom64-3ds/blob/main/CHANGELOG.md#v111---hotfixes-and-display-improvements">CHANGELOG.md</a>,
  <a class="commit-link" href="https://github.com/Computer-Freak-2004/doom64-3ds/compare/v1.1...v1.1.1"><tt>v1.1...v1.1.1</tt></a></p>'
updated: '2026-12-31T15:44:41Z'
version: v1.1.1
version_title: v1.1.1 - Hotfixes and display improvements
---
### Installation instructions

<div class="alert alert-info">These installation instructions have been automatically generated based on Universal-Updater's installation scripts</div>
<details class="alert alert-secondary"><summary>doom64.3dsx</summary>
<ol>
<li>Download <code>doom64-3ds-v*.zip</code></li>
<li>Extract <code>/3ds/doom64/doom64.3dsx</code> from the zip to <code>/3ds/doom64.3dsx</code> on your SD card</li>
</ol>
</details>

<details class="alert alert-secondary"><summary>doom64.cia</summary>
<ol>
<li>Download <code>doom64-3ds-v*.zip</code></li>
<li>Extract <code>doom64.cia</code> from the zip to <code>/cias/doom64.cia</code> on your SD card</li>
<li>Insert your SD card back into your 3DS and turn it on</li>
<li>Install and delete <code>/cias/doom64.cia</code> using FBI or GodMode9</li>
</ol>
</details>

