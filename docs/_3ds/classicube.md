---
author: UnknownShadow200
avatar: https://avatars.githubusercontent.com/u/51250960?v=4
categories:
- game
color: '#c5c5c5'
color_bg: '#808080'
created: '2014-12-17T03:42:16Z'
description: Custom Minecraft Classic / ClassiCube client written in C  from scratch
  (formerly ClassicalSharp in C#)
download_page: https://www.classicube.net/download/3ds
downloads:
  ClassiCube-3ds.3dsx:
    size: 784560
    size_str: 766 KiB
    url: https://cdn.classicube.net/client/latest/ClassiCube-3ds.3dsx
  ClassiCube-3ds.cia:
    size: 633280
    size_str: 618 KiB
    url: https://cdn.classicube.net/client/latest/ClassiCube-3ds.cia
github: ClassiCube/ClassiCube
icon: https://raw.githubusercontent.com/ClassiCube/ClassiCube/master/misc/3ds/icon.png
image: https://raw.githubusercontent.com/ClassiCube/ClassiCube/master/misc/3ds/banner.png
image_length: 10600
layout: app
license: other
license_name: Other
llm_generation: unknown
qr:
  ClassiCube-3ds.cia: https://db.universal-team.net/assets/images/qr/classicube-3ds-cia.png
recent_releases: 0
release_is_git: false
source: https://github.com/ClassiCube/ClassiCube
stars: 2129
systems:
- 3DS
title: ClassiCube
unique_ids:
- '0x5115D'
update_notes: '<p dir="auto">There is a vulnerability in earlier versions of ClassiCube.
  Please update to 1.4.0.</p>

  <p dir="auto">All:</p>

  <ul dir="auto">

  <li>Fixed: Vulnerabilities in PNG decoding (thanks deusrex.ai / Deus Rex research
  team from Cyrex for responsibly disclosing)</li>

  <li>Fixed: Long server addresses being truncated to 64 characters</li>

  <li>Improved: Slightly optimised rendering</li>

  </ul>

  <p dir="auto">macOS:</p>

  <ul dir="auto">

  <li>Fixed: Release .tar.gz not a universal build</li>

  <li>Improved: More work on unfinished Metal renderer</li>

  </ul>

  <p dir="auto">Consoles:</p>

  <ul dir="auto">

  <li>Improved: Virtual keyboard selected key more clearly highlighted, and starts
  with top left key selected</li>

  <li>Improved: In splitscreen mode, players are now spawned offset from each other</li>

  <li>Fixed: Block step sounds tracked better in splitscreen mode</li>

  </ul>

  <p dir="auto">PS2:</p>

  <ul dir="auto">

  <li>Fixed: right stick pressed state mistakenly coming from left stick rather than
  right stick</li>

  </ul>

  <p dir="auto">Dreamcast:</p>

  <ul dir="auto">

  <li>Fixed: Splitscreen region/rectangle boundaries being slightly incorrect</li>

  </ul>'
updated: '2026-11-18T20:52:20Z'
version: 1.4.0
version_title: Release 1.4.0
website: https://classicube.net
wiki: https://github.com/ClassiCube/ClassiCube/wiki
---
**ClassiCube** is a custom Minecraft Classic compatible client written in C from scratch.
**It is not affiliated with (or supported by) Mojang AB, Minecraft, or Microsoft in any way.**
Known issues:
- Switching to another app and back may freeze the game
- Stereoscopic 3D may not work correctly