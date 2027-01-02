---
author: tinaut1986
avatar: https://avatars.githubusercontent.com/u/2151921?v=4
categories:
- game-port
color: '#989e7f'
color_bg: '#7b8066'
created: '2026-10-22T08:52:15Z'
description: Sonic Mania port drawn by the 3DS GPU, aimed at running well on Old 3DS
  and 2DS as well as New 3DS
download_filter: ^sonic-mania-3ds-v[0-9.]+\.cia$
download_page: https://github.com/tinaut1986/RSDKv5-Decompilation/releases
downloads:
  sonic-mania-3ds-v0.5.21.cia:
    size: 3446720
    size_str: 3 MiB
    url: https://github.com/tinaut1986/RSDKv5-Decompilation/releases/download/v0.5.21/sonic-mania-3ds-v0.5.21.cia
github: tinaut1986/RSDKv5-Decompilation
icon: https://raw.githubusercontent.com/tinaut1986/RSDKv5-Decompilation/main/3ds/48x48.png
image: https://raw.githubusercontent.com/tinaut1986/RSDKv5-Decompilation/main/3ds/banner.png
image_length: 61351
layout: app
license: RSDKv5 decompilation v2.1, noncommercial
llm_generation: 'yes'
preinstall_message: Requires Data.rsdk from your own copy of Sonic Mania in sdmc:/3ds/Sonic
  Mania 3DS/.
prerelease:
  download_page: https://github.com/tinaut1986/RSDKv5-Decompilation/releases/tag/v0.5.22
  downloads:
    sonic-mania-3ds-v0.5.22.cia:
      size: 3497408
      size_str: 3 MiB
      url: https://github.com/tinaut1986/RSDKv5-Decompilation/releases/download/v0.5.22/sonic-mania-3ds-v0.5.22.cia
  qr:
    sonic-mania-3ds-v0.5.22.cia: https://db.universal-team.net/assets/images/qr/prerelease/sonic-mania-3ds-v0-5-22-cia.png
  update_notes: '<blockquote>

    <p dir="auto"><strong>Beta build.</strong> This comes off a <code class="notranslate">release/*</code>
    branch that has not<br>

    been merged into <code class="notranslate">main</code> yet, so it is not a stable
    version.</p>

    </blockquote>

    <p dir="auto"><strong>Platforms:</strong> 3DS + PS Vita</p>

    <p dir="auto"><a target="_blank" rel="noopener noreferrer" href="https://github.com/tinaut1986/RSDKv5-Decompilation/releases/download/v0.5.22/QR-v0.5.22.png"><img
    src="https://github.com/tinaut1986/RSDKv5-Decompilation/releases/download/v0.5.22/QR-v0.5.22.png"
    alt="QR code for the v0.5.22 CIA" style="max-width: 100%;"></a></p>


    <h2 dir="auto">What''s new</h2>

    <ul dir="auto">

    <li>Both: online VERSUS can now be finished in every act it offers, including
    the 12 the original game leaves out. Lava Reef 2, Metallic Madness 1 and the others
    have a goal for two players.</li>

    <li>Both: fixed things that only worked for player 1 in those acts: objects that
    did not load, the camera''s limits in Press Garden 1 and the background in Lava
    Reef 1.</li>

    <li>Both: new LIVES option for versus in the ONLINE lobby: 1, 3 or endless.</li>

    <li>Mirage Saloon 1 uses Knuckles'' route for everybody, with an earlier goal.</li>

    <li>Both consoles need this same version to play together.</li>

    <li>These 12 acts have only had short test matches: if something goes wrong, tell
    us the act and who created the match.</li>

    </ul>


    <h2 dir="auto">Downloads</h2>

    <ul dir="auto">

    <li><a href="https://github.com/tinaut1986/RSDKv5-Decompilation/releases/download/v0.5.22/sonic-mania-3ds-v0.5.22.cia">sonic-mania-3ds-v0.5.22.cia</a>:
    Nintendo 3DS, install with FBI</li>

    <li><a href="https://github.com/tinaut1986/RSDKv5-Decompilation/releases/download/v0.5.22/sonic-mania-3ds-video-converter-v0.5.22.zip">sonic-mania-3ds-video-converter-v0.5.22.zip</a>:<br>

    the PC tool that converts the game''s videos so they play smoothly on an Old 3DS.
    Unzip it and<br>

    double-click <code class="notranslate">convert-videos.bat</code> (Windows) or
    run <code class="notranslate">convert-videos.sh</code> (Linux, macOS); see the
    README.</li>

    <li><a href="https://github.com/tinaut1986/RSDKv5-Decompilation/releases/download/v0.5.22/sonic-mania-vita-v0.5.22.vpk">sonic-mania-vita-v0.5.22.vpk</a>:
    PS Vita, install with VitaShell</li>

    </ul>

    <p dir="auto">Based on <a href="https://github.com/SaturnSH2x2/RSDKv5-Decompilation">SaturnSH2x2''s
    3DS port</a> of the<br>

    <a href="https://github.com/RSDKModding/RSDKv5-Decompilation">RSDKv5 decompilation</a>.<br>

    The game data is not included: put <code class="notranslate">Data.rsdk</code>
    from your own copy of Sonic Mania in<br>

    <code class="notranslate">sdmc:/3ds/Sonic Mania 3DS/</code> (3DS) or <code class="notranslate">ux0:data/SonicMania/</code>
    (Vita), see the README.</p>

    <h2 dir="auto">Changelog</h2>

    <ul dir="auto">

    <li>docs: release notes for v0.5.22 (<a class="commit-link" data-hovercard-type="commit"
    data-hovercard-url="https://github.com/tinaut1986/RSDKv5-Decompilation/commit/089909256c7ea43840d16d3389ef8071d6ffc653/hovercard"
    href="https://github.com/tinaut1986/RSDKv5-Decompilation/commit/089909256c7ea43840d16d3389ef8071d6ffc653"><tt>0899092</tt></a>)</li>

    <li>VERSUS: Mirage Saloon 1 (<a class="commit-link" data-hovercard-type="commit"
    data-hovercard-url="https://github.com/tinaut1986/RSDKv5-Decompilation/commit/6fd4e252130abbf89ed804af6a4834150317e8fe/hovercard"
    href="https://github.com/tinaut1986/RSDKv5-Decompilation/commit/6fd4e252130abbf89ed804af6a4834150317e8fe"><tt>6fd4e25</tt></a>)</li>

    <li>VERSUS: Metallic Madness 1 (<a class="commit-link" data-hovercard-type="commit"
    data-hovercard-url="https://github.com/tinaut1986/RSDKv5-Decompilation/commit/f42afeff98ea63f4bf28a6edce12c7cb9ac1d8d0/hovercard"
    href="https://github.com/tinaut1986/RSDKv5-Decompilation/commit/f42afeff98ea63f4bf28a6edce12c7cb9ac1d8d0"><tt>f42afef</tt></a>)</li>

    <li>VERSUS: Flying Battery 2, Press Garden 1, Oil Ocean 2 and Titanic Monarch
    (<a class="commit-link" data-hovercard-type="commit" data-hovercard-url="https://github.com/tinaut1986/RSDKv5-Decompilation/commit/d2b89a293028d0926b763b481d3e5cfd645146a3/hovercard"
    href="https://github.com/tinaut1986/RSDKv5-Decompilation/commit/d2b89a293028d0926b763b481d3e5cfd645146a3"><tt>d2b89a2</tt></a>)</li>

    <li>Vita: debug/net.txt takes the number of lives (<a class="commit-link" data-hovercard-type="commit"
    data-hovercard-url="https://github.com/tinaut1986/RSDKv5-Decompilation/commit/13a5381b23f75f1b32e6591776aefd64da35430a/hovercard"
    href="https://github.com/tinaut1986/RSDKv5-Decompilation/commit/13a5381b23f75f1b32e6591776aefd64da35430a"><tt>13a5381</tt></a>)</li>

    <li>VERSUS: five more acts, a choice of lives and only acts that can be played
    (<a class="commit-link" data-hovercard-type="commit" data-hovercard-url="https://github.com/tinaut1986/RSDKv5-Decompilation/commit/394ffc7c8c067fdb1191062297b7d97f0e77b551/hovercard"
    href="https://github.com/tinaut1986/RSDKv5-Decompilation/commit/394ffc7c8c067fdb1191062297b7d97f0e77b551"><tt>394ffc7</tt></a>)</li>

    </ul>'
  update_notes_md: "> **Beta build.** This comes off a `release/*` branch that has\
    \ not\n> been merged into `main` yet, so it is not a stable version.\n\n**Platforms:**\
    \ 3DS + PS Vita\n\n![QR code for the v0.5.22 CIA](https://github.com/tinaut1986/RSDKv5-Decompilation/releases/download/v0.5.22/QR-v0.5.22.png)\n\
    \n<!-- mania-notes -->\n## What's new\n\n- Both: online VERSUS can now be finished\
    \ in every act it offers, including the 12 the original game leaves out. Lava\
    \ Reef 2, Metallic Madness 1 and the others have a goal for two players.\n- Both:\
    \ fixed things that only worked for player 1 in those acts: objects that did not\
    \ load, the camera's limits in Press Garden 1 and the background in Lava Reef\
    \ 1.\n- Both: new LIVES option for versus in the ONLINE lobby: 1, 3 or endless.\n\
    - Mirage Saloon 1 uses Knuckles' route for everybody, with an earlier goal.\n\
    - Both consoles need this same version to play together.\n- These 12 acts have\
    \ only had short test matches: if something goes wrong, tell us the act and who\
    \ created the match.\n\n<!-- /mania-notes -->\n\n## Downloads\n\n- [sonic-mania-3ds-v0.5.22.cia](https://github.com/tinaut1986/RSDKv5-Decompilation/releases/download/v0.5.22/sonic-mania-3ds-v0.5.22.cia):\
    \ Nintendo 3DS, install with FBI\n- [sonic-mania-3ds-video-converter-v0.5.22.zip](https://github.com/tinaut1986/RSDKv5-Decompilation/releases/download/v0.5.22/sonic-mania-3ds-video-converter-v0.5.22.zip):\n\
    \  the PC tool that converts the game's videos so they play smoothly on an Old\
    \ 3DS. Unzip it and\n  double-click `convert-videos.bat` (Windows) or run `convert-videos.sh`\
    \ (Linux, macOS); see the README.\n- [sonic-mania-vita-v0.5.22.vpk](https://github.com/tinaut1986/RSDKv5-Decompilation/releases/download/v0.5.22/sonic-mania-vita-v0.5.22.vpk):\
    \ PS Vita, install with VitaShell\n\nBased on [SaturnSH2x2's 3DS port](https://github.com/SaturnSH2x2/RSDKv5-Decompilation)\
    \ of the\n[RSDKv5 decompilation](https://github.com/RSDKModding/RSDKv5-Decompilation).\n\
    The game data is not included: put `Data.rsdk` from your own copy of Sonic Mania\
    \ in\n`sdmc:/3ds/Sonic Mania 3DS/` (3DS) or `ux0:data/SonicMania/` (Vita), see\
    \ the README.\n\n## Changelog\n\n- docs: release notes for v0.5.22 (0899092)\n\
    - VERSUS: Mirage Saloon 1 (6fd4e25)\n- VERSUS: Metallic Madness 1 (f42afef)\n\
    - VERSUS: Flying Battery 2, Press Garden 1, Oil Ocean 2 and Titanic Monarch (d2b89a2)\n\
    - Vita: debug/net.txt takes the number of lives (13a5381)\n- VERSUS: five more\
    \ acts, a choice of lives and only acts that can be played (394ffc7)\n"
  updated: '2027-01-01T21:23:45Z'
  version: v0.5.22
  version_title: Sonic Mania 3DS + PS Vita v0.5.22 (beta)
qr:
  sonic-mania-3ds-v0.5.21.cia: https://db.universal-team.net/assets/images/qr/sonic-mania-3ds-v0-5-21-cia.png
recent_releases: 5
release_is_git: false
source: https://github.com/tinaut1986/RSDKv5-Decompilation
stars: 61
systems:
- 3DS
title: Sonic Mania 3DS
unique_ids:
- '0x5A230'
update_notes: '<p dir="auto"><strong>Platforms:</strong> 3DS + PS Vita</p>

  <p dir="auto"><a target="_blank" rel="noopener noreferrer" href="https://github.com/tinaut1986/RSDKv5-Decompilation/releases/download/v0.5.21/QR-v0.5.21.png"><img
  src="https://github.com/tinaut1986/RSDKv5-Decompilation/releases/download/v0.5.21/QR-v0.5.21.png"
  alt="QR code for the v0.5.21 CIA" style="max-width: 100%;"></a></p>


  <h2 dir="auto">What''s new</h2>

  <ul dir="auto">

  <li>Both: EXTRAS &gt; HIDDEN MONITORS now works in every zone that has hidden monitors.
  In most of them the floor was drawn over the monitors, so they could not be seen.</li>

  </ul>


  <h2 dir="auto">Downloads</h2>

  <ul dir="auto">

  <li><a href="https://github.com/tinaut1986/RSDKv5-Decompilation/releases/download/v0.5.21/sonic-mania-3ds-v0.5.21.cia">sonic-mania-3ds-v0.5.21.cia</a>:
  Nintendo 3DS, install with FBI</li>

  <li><a href="https://github.com/tinaut1986/RSDKv5-Decompilation/releases/download/v0.5.21/sonic-mania-3ds-video-converter-v0.5.21.zip">sonic-mania-3ds-video-converter-v0.5.21.zip</a>:<br>

  the PC tool that converts the game''s videos so they play smoothly on an Old 3DS.
  Unzip it and<br>

  double-click <code class="notranslate">convert-videos.bat</code> (Windows) or run
  <code class="notranslate">convert-videos.sh</code> (Linux, macOS); see the README.</li>

  <li><a href="https://github.com/tinaut1986/RSDKv5-Decompilation/releases/download/v0.5.21/sonic-mania-vita-v0.5.21.vpk">sonic-mania-vita-v0.5.21.vpk</a>:
  PS Vita, install with VitaShell</li>

  </ul>

  <p dir="auto">Based on <a href="https://github.com/SaturnSH2x2/RSDKv5-Decompilation">SaturnSH2x2''s
  3DS port</a> of the<br>

  <a href="https://github.com/RSDKModding/RSDKv5-Decompilation">RSDKv5 decompilation</a>.<br>

  The game data is not included: put <code class="notranslate">Data.rsdk</code> from
  your own copy of Sonic Mania in<br>

  <code class="notranslate">sdmc:/3ds/Sonic Mania 3DS/</code> (3DS) or <code class="notranslate">ux0:data/SonicMania/</code>
  (Vita), see the README.</p>

  <h2 dir="auto">Changelog</h2>

  <ul dir="auto">

  <li>docs: release notes for v0.5.21 (<a class="commit-link" data-hovercard-type="commit"
  data-hovercard-url="https://github.com/tinaut1986/RSDKv5-Decompilation/commit/9808ec0dfa2c64830a2cea35eb99015b709cd763/hovercard"
  href="https://github.com/tinaut1986/RSDKv5-Decompilation/commit/9808ec0dfa2c64830a2cea35eb99015b709cd763"><tt>9808ec0</tt></a>)</li>

  <li>Dev tools: SITE LOOK and debug/look.txt move the camera alone (<a class="commit-link"
  data-hovercard-type="commit" data-hovercard-url="https://github.com/tinaut1986/RSDKv5-Decompilation/commit/b637ac91d82043b8e8bd6103d8ce2abca70eef84/hovercard"
  href="https://github.com/tinaut1986/RSDKv5-Decompilation/commit/b637ac91d82043b8e8bd6103d8ce2abca70eef84"><tt>b637ac9</tt></a>)</li>

  <li>HIDDEN MONITORS: the monitors show in every zone, not only where the floor is
  behind them (<a class="commit-link" data-hovercard-type="commit" data-hovercard-url="https://github.com/tinaut1986/RSDKv5-Decompilation/commit/440295f55e58bdb00a71ce4ab20c37fc541db55e/hovercard"
  href="https://github.com/tinaut1986/RSDKv5-Decompilation/commit/440295f55e58bdb00a71ce4ab20c37fc541db55e"><tt>440295f</tt></a>)</li>

  </ul>'
updated: '2026-12-31T14:13:20Z'
version: v0.5.21
version_title: Sonic Mania 3DS + PS Vita v0.5.21
---
