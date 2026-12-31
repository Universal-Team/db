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
  doom64-3ds-v1.1.0.zip:
    size: 1154560
    size_str: 1 MiB
    url: https://github.com/Computer-Freak-2004/doom64-3ds/releases/download/v1.1/doom64-3ds-v1.1.0.zip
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
update_notes: '<p dir="auto">Before playing: follow the <a href="https://github.com/Computer-Freak-2004/doom64-3ds#quick-start">Quick
  Start</a> in the README. You need to create <code class="notranslate">DOOM64.WAD</code>
  and <code class="notranslate">DOOMSND.SF2</code> with WadGen (included in the zip)
  from your own Doom 64 N64 ROM or the <code class="notranslate">DOOM64.WAD</code>
  of the 2020 Nightdive Remaster.</p>

  <p dir="auto">If you already have a WAD from version 1.0, it still works, but to
  play The Lost Levels you need to create it again with the new WadGen from the Remaster
  files.</p>

  <h2 dir="auto">Changes</h2>

  <ul dir="auto">

  <li>Episode select and support for The Lost Levels (with the WAD from the 2020 Nightdive
  Remaster)</li>

  <li>Much better performance: 35-80% more fps, see the table below</li>

  <li>Bottom screen map is drawn by the GPU: smoother and no more slowdown at far
  zoom</li>

  <li>Sprites are lit like on the N64 and light, sky and fog colors are smoother</li>

  <li>Many bugfixes: crashes in Panic (MAP40), floors and walls disappearing on real
  hardware, missing teleport sound</li>

  </ul>

  <h2 dir="auto">Performance (VSync off, no fps limit)</h2>

  <markdown-accessiblity-table><table role="table">

  <thead>

  <tr>

  <th></th>

  <th>Old 3DS 2D</th>

  <th>Old 3DS 3D</th>

  <th>New 3DS 2D</th>

  <th>New 3DS 3D</th>

  </tr>

  </thead>

  <tbody>

  <tr>

  <td>MAP16</td>

  <td>38 -&gt; 53 (+39%)</td>

  <td>23 -&gt; 41 (+78%)</td>

  <td>118 -&gt; 161 (+36%)</td>

  <td>75 -&gt; 122 (+63%)</td>

  </tr>

  <tr>

  <td>MAP36</td>

  <td>25 -&gt; 35 (+40%)</td>

  <td>15 -&gt; 27 (+80%)</td>

  <td>83 -&gt; 113 (+36%)</td>

  <td>52 -&gt; 86 (+65%)</td>

  </tr>

  <tr>

  <td>MAP37</td>

  <td>31 -&gt; 44 (+42%)</td>

  <td>19 -&gt; 34 (+79%)</td>

  <td>100 -&gt; 139 (+39%)</td>

  <td>65 -&gt; 110 (+69%)</td>

  </tr>

  </tbody>

  </table></markdown-accessiblity-table>

  <p dir="auto">Full changelog: <a href="https://github.com/Computer-Freak-2004/doom64-3ds/blob/main/CHANGELOG.md#v11---the-lost-levels-and-performance-improvements">CHANGELOG.md</a>,
  <a class="commit-link" href="https://github.com/Computer-Freak-2004/doom64-3ds/compare/v1.0.2...v1.1"><tt>v1.0.2...v1.1</tt></a></p>'
updated: '2026-12-30T21:52:09Z'
version: v1.1
version_title: v1.1 - The Lost Levels and performance improvements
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

