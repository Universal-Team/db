---
author: AlekMaul / wavemotion-dave
avatar: https://avatars.githubusercontent.com/u/75039837?v=4
categories:
- emulator
color: '#4e4f47'
color_bg: '#4e4f47'
created: '2021-11-09T21:09:48Z'
description: An Emulator for the DS/DSi with support for Colecovision, ADAM, MSX1,
  Sord-M5, Memotech MTX, Spectravision SVI, Hanimex Pencil II, Tatung Einstein, SG-1000/SC-3000,
  PV-1000, PV-2000 and the Creativision.
download_page: https://github.com/wavemotion-dave/ColecoDS/releases
downloads:
  ColecoDS.nds:
    size: 1480704
    size_str: 1 MiB
    url: https://github.com/wavemotion-dave/ColecoDS/releases/download/11.2/ColecoDS.nds
  README.md:
    size: 60046
    size_str: 58 KiB
    url: https://github.com/wavemotion-dave/ColecoDS/releases/download/11.2/README.md
  cbios.txt:
    size: 2265
    size_str: 2 KiB
    url: https://github.com/wavemotion-dave/ColecoDS/releases/download/11.2/cbios.txt
github: wavemotion-dave/ColecoDS
icon: https://db.universal-team.net/assets/images/icons/colecods.png
image: https://raw.githubusercontent.com/wavemotion-dave/ColecoDS/main/arm9/gfx_data/pdev_tbg0.png
image_length: 15870
layout: app
license: Custom noncommercial
llm_generation: unknown
qr:
  ColecoDS.nds: https://db.universal-team.net/assets/images/qr/colecods-nds.png
recent_releases: 0
release_is_git: false
source: https://github.com/wavemotion-dave/ColecoDS
stars: 62
systems:
- DS
title: ColecoDS
update_notes: '<p dir="auto">V11.2: 11-Dec-2026 by wavemotion-dave</p>

  <ul dir="auto">

  <li>Rewrite of Screen 1 and Screen 2 drawing in ARM9 assembly to improve speed by
  almost 7%.</li>

  <li>Megacart banking is now faster with new optimized routines especially helpful
  on the DS-Lite/Phat.</li>

  <li>Aggressive frameskip removed. No longer needed. Lite frameskip is now only employed
  on the most complex games and only for the DS-Lite/Phat.</li>

  <li>Fix for AY save/restore state so rare crash is avoided. I had to change the
  savestate format - so older save states won''t load.</li>

  <li>Fix for AY and SN so it now has silence at 0 and avoids any pops/clicks when
  sound starts for each game.</li>

  <li>Slight AY pitch correction.</li>

  <li>Volume boosted by 25% across the board.</li>

  <li>Other minor improvements and updates as time permitted.</li>

  </ul>'
updated: '2026-12-11T19:32:32Z'
version: '11.2'
version_title: Version 11.2
---
