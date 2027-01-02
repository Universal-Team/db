---
author: VinceGuyMan
avatar: https://avatars.githubusercontent.com/u/286298870?v=4
categories:
- utility
color: '#3165a7'
color_bg: '#254d80'
created: '2026-12-12T19:01:10Z'
description: Modernized wireless video + stereo audio streamer for Old Nintendo 3DS
  / 2DS with a native MetalFX macOS viewer
download_filter: cia|Horizon
download_page: https://github.com/VinceGuyMan/old-new-hzmod/releases
downloads:
  HorizonMac-Live-macOS-arm64.zip:
    size: 1002407
    size_str: 978 KiB
    url: https://github.com/VinceGuyMan/old-new-hzmod/releases/download/v2.7.7/HorizonMac-Live-macOS-arm64.zip
  HorizonPC-Linux-x86_64.tar.gz:
    size: 562967
    size_str: 549 KiB
    url: https://github.com/VinceGuyMan/old-new-hzmod/releases/download/v2.7.7/HorizonPC-Linux-x86_64.tar.gz
  HorizonPC-Windows-x64.zip:
    size: 1042947
    size_str: 1018 KiB
    url: https://github.com/VinceGuyMan/old-new-hzmod/releases/download/v2.7.7/HorizonPC-Windows-x64.zip
  HzLoad2026.cia:
    size: 244672
    size_str: 238 KiB
    url: https://github.com/VinceGuyMan/old-new-hzmod/releases/download/v2.7.7/HzLoad2026.cia
  HzLoad2026_HIMEM.cia:
    size: 236480
    size_str: 230 KiB
    url: https://github.com/VinceGuyMan/old-new-hzmod/releases/download/v2.7.7/HzLoad2026_HIMEM.cia
  HzMod2026.cia:
    size: 70912
    size_str: 69 KiB
    url: https://github.com/VinceGuyMan/old-new-hzmod/releases/download/v2.7.7/HzMod2026.cia
github: VinceGuyMan/old-new-hzmod
icon: https://raw.githubusercontent.com/VinceGuyMan/old-new-hzmod/main/universal-updater/icon_48x48.png
image: https://raw.githubusercontent.com/VinceGuyMan/old-new-hzmod/main/universal-updater/banner_std.png
image_length: 34096
layout: app
license: GPL 3.0
llm_generation: 'yes'
preinstall_message: users need both HzMod2026.cia + HzLoad2026.cia (and optionally
  HzLoad2026_HIMEM.cia for 80 MB games) plus the desktop viewer (HorizonPC / HorizonMac
  Live) from GitHub Releases.
qr:
  HzLoad2026.cia: https://db.universal-team.net/assets/images/qr/hzload2026-cia.png
  HzLoad2026_HIMEM.cia: https://db.universal-team.net/assets/images/qr/hzload2026_himem-cia.png
  HzMod2026.cia: https://db.universal-team.net/assets/images/qr/hzmod2026-cia.png
recent_releases: 0
release_is_git: false
source: https://github.com/VinceGuyMan/old-new-hzmod
stars: 0
systems:
- 3DS
title: Old "New" HzMod
unique_ids:
- '0xCF026'
- '0xDFA26'
- '0xDFA27'
update_notes: '<h2 dir="auto">What''s New in v2.7.7</h2>

  <ul dir="auto">

  <li><strong>README Compatibility Caution &amp; Documentation Links:</strong> Added
  a prominent red GitHub caution box in <code class="notranslate">README.md</code>
  warning users to match Standard (<code class="notranslate">64 MB</code>) vs. Extended
  HIMEM (<code class="notranslate">80 MB</code>) mode to each game, linking directly
  to <a href="https://github.com/VinceGuyMan/old-new-hzmod/blob/main/COMPATIBILITY.md"><code
  class="notranslate">COMPATIBILITY.md</code></a>, <a href="https://github.com/VinceGuyMan/old-new-hzmod/blob/main/BENCHMARKS.md"><code
  class="notranslate">BENCHMARKS.md</code></a>, and <a href="https://github.com/VinceGuyMan/old-new-hzmod/blob/main/FREEZES_AND_FIXES.md"><code
  class="notranslate">FREEZES_AND_FIXES.md</code></a>.</li>

  <li><strong>Hardware Stability Fixes (Verified on Old 3DS):</strong>

  <ul dir="auto">

  <li>Sleep/wake deadlock fixed (<code class="notranslate">RunnableOnSleep: false</code>
  + ACK-free <code class="notranslate">0x106</code> PTM wake handling).</li>

  <li>10-second periodic freeze fixed (<code class="notranslate">s_client_sends_keepalive</code>
  watchdog gating + 2 s <code class="notranslate">PING</code> keepalives across <code
  class="notranslate">HorizonMac Live</code> &amp; <code class="notranslate">HorizonPC</code>).</li>

  <li>Reopening <code class="notranslate">HzLoad2026</code> while streaming no longer
  blacks out or freezes the console (zero-hold <code class="notranslate">mcu::HWC</code>
  LED &amp; <code class="notranslate">ns:s</code> initialization).</li>

  </ul>

  </li>

  <li><strong>Polished <code class="notranslate">HzLoad2026</code> / <code class="notranslate">HzLoad2026_HIMEM</code>
  UI &amp; Clean Swift 6 Concurrency:</strong> Clean dual-screen status layout with
  clear mode/compatibility warnings, plus 0 Swift concurrency warnings in <code class="notranslate">HorizonMac
  Live</code>.</li>

  </ul>

  <div class="markdown-alert markdown-alert-caution" dir="auto"><p class="markdown-alert-title"
  dir="auto"><svg data-component="Octicon" class="octicon octicon-stop mr-2" viewBox="0
  0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path d="M4.47.22A.749.749
  0 0 1 5 0h6c.199 0 .389.079.53.22l4.25 4.25c.141.14.22.331.22.53v6a.749.749 0 0
  1-.22.53l-4.25 4.25A.749.749 0 0 1 11 16H5a.749.749 0 0 1-.53-.22L.22 11.53A.749.749
  0 0 1 0 11V5c0-.199.079-.389.22-.53Zm.84 1.28L1.5 5.31v5.38l3.81 3.81h5.38l3.81-3.81V5.31L10.69
  1.5ZM8 4a.75.75 0 0 1 .75.75v3.5a.75.75 0 0 1-1.5 0v-3.5A.75.75 0 0 1 8 4Zm0 8a1
  1 0 1 1 0-2 1 1 0 0 1 0 2Z"></path></svg>Caution</p><p dir="auto">Do <strong>not</strong>
  launch standard <code class="notranslate">64 MB</code> games (e.g., <em>MGS3D</em>,
  <em>Mario Kart 7</em>, <em>Ocarina of Time 3D</em>) while booted in <code class="notranslate">80
  MB</code> Extended HIMEM mode, or Extended-Memory games (e.g., <em>Pokémon Sun/Moon/USUM</em>,
  <em>Smash Bros.</em>, <em>MH4U/XX</em>) without HIMEM. See <a href="https://github.com/VinceGuyMan/old-new-hzmod/blob/main/COMPATIBILITY.md"><code
  class="notranslate">COMPATIBILITY.md</code></a> first.</p>

  </div>'
updated: '2026-12-12T21:51:08Z'
version: v2.7.7
version_title: Old "New" HzMod v2.7.7 — Compatibility Caution, Freeze Fixes & Loader
  Polish
---
