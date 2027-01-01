---
author: Felipe Izzo
autogen_scripts: true
avatar: https://avatars.githubusercontent.com/u/15205297?v=4
categories:
- game-port
color: '#b46800'
color_bg: '#804a00'
created: '2019-02-25T00:42:43Z'
description: A port of Xash3D-FWGS for the Nintendo 3DS
download_page: https://github.com/masterfeizz/Xash3DS/releases
downloads:
  Xash3DS.3dsx:
    size: 2967756
    size_str: 2 MiB
    url: https://github.com/masterfeizz/Xash3DS/releases/download/v0.2/Xash3DS.3dsx
  Xash3DS.cia:
    size: 1756608
    size_str: 1 MiB
    url: https://github.com/masterfeizz/Xash3DS/releases/download/v0.2/Xash3DS.cia
  extras.pak:
    size: 3947633
    size_str: 3 MiB
    url: https://github.com/masterfeizz/Xash3DS/releases/download/v0.2/extras.pak
  uplink_data.zip:
    size: 45736164
    size_str: 43 MiB
    url: https://github.com/masterfeizz/Xash3DS/releases/download/v0.2/uplink_data.zip
github: masterfeizz/Xash3DS
icon: https://raw.githubusercontent.com/masterfeizz/Xash3DS/master/icon.png
image: https://raw.githubusercontent.com/masterfeizz/Xash3DS/master/banner.png
image_length: 11586
layout: app
license: gpl-3.0
license_name: GNU General Public License v3.0
llm_generation: 'no'
preinstall_message: 'You will need to copy the "valve" directory from

  your Half-Life installation to "sdmc:/xash3d/".


  If present, delete "config.cfg", "video.cfg",

  and "opengl.cfg" from the value directory.'
qr:
  Xash3DS.cia: https://db.universal-team.net/assets/images/qr/xash3ds-cia.png
recent_releases: 0
release_is_git: false
source: https://github.com/masterfeizz/Xash3DS
stars: 185
systems:
- 3DS
title: Xash3DS
unique_ids:
- '0xFF128'
update_notes: '<h1 dir="auto">Installation (Full Game):</h1>

  <ol dir="auto">

  <li>Copy the "valve" directory from your Half-Life installation to "sdmc:/xash3d/"
  on your 3DS.</li>

  <li>Download the extras.pak file and place it inside "sdmc:/xash3d/valve".</li>

  <li>Delete the [ config.cfg, video.cfg, opengl.cfg ] files if present inside the
  valve folder</li>

  </ol>

  <h1 dir="auto">Installation (Demo):</h1>

  <ol dir="auto">

  <li>Extract uplink_data.zip to the root of your SD card.</li>

  </ol>

  <h3 dir="auto">Changelog:</h3>

  <ul dir="auto">

  <li>Fixed dynamic lights (flashlight works now)</li>

  <li>Enabled support for higher resolution textures for the O3DS (image is now less
  blurry)</li>

  </ul>'
updated: '2019-09-14T21:28:17Z'
version: v0.2
version_title: Version 0.2
---
Xash3D Engine is a custom Gold Source engine rewritten from scratch. Xash3D is compatible with many of the Gold Source games and mods and should be able to run almost any existing singleplayer Half-Life mod without a hitch. The multiplayer part is not yet completed, multiplayer mods should work just fine, but bear in mind that some features may not work at all or work not exactly the way they do in Gold Source Engine.

### Installation instructions

<div class="alert alert-info">These installation instructions have been automatically generated based on Universal-Updater's installation scripts</div>
<details class="alert alert-secondary"><summary>[full game] extras.pak</summary>
<ol>
<li>Download <code>extras.pak</code> to <code>/xash3d/extras.pak</code> on your SD card</li>
</ol>
</details>

<details class="alert alert-secondary"><summary>[demo] uplink_data.zip</summary>
<ol>
<li>Download <code>uplink_data.zip</code></li>
<li>Extract everything from the zip to the root of your SD card</li>
</ol>
</details>

