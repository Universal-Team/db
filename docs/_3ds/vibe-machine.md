---
author: Ronald Noble
avatar: https://avatars.githubusercontent.com/u/11269012?v=4
categories:
- game
- app
- media
color: '#7b8898'
color_bg: '#677280'
created: '2026-11-20T11:55:40Z'
description: 'Vibe Machine: a loud 90s pocket synth & groovebox for the Nintendo 3DS
  (homebrew), powered by AMY'
download_page: https://github.com/noble1911/vibe-machine/releases
downloads:
  LICENSE:
    size: 1081
    size_str: 1 KiB
    url: https://github.com/noble1911/vibe-machine/releases/download/v0.4.0/LICENSE
  LICENSE-AMY.txt:
    size: 1090
    size_str: 1 KiB
    url: https://github.com/noble1911/vibe-machine/releases/download/v0.4.0/LICENSE-AMY.txt
  vibe-machine.3dsx:
    size: 5242800
    size_str: 4 MiB
    url: https://github.com/noble1911/vibe-machine/releases/download/v0.4.0/vibe-machine.3dsx
  vibe-machine.cia:
    size: 5321664
    size_str: 5 MiB
    url: https://github.com/noble1911/vibe-machine/releases/download/v0.4.0/vibe-machine.cia
github: noble1911/vibe-machine
icon: https://raw.githubusercontent.com/noble1911/vibe-machine/main/cia/icon.png
image: https://raw.githubusercontent.com/noble1911/vibe-machine/main/docs/images/banner.png
image_length: 1051584
layout: app
license: mit
license_name: MIT License
llm_generation: 'yes'
prerelease:
  download_page: https://github.com/noble1911/vibe-machine/releases/tag/v0.5.2-beta
  downloads:
    LICENSE:
      size: 1081
      size_str: 1 KiB
      url: https://github.com/noble1911/vibe-machine/releases/download/v0.5.2-beta/LICENSE
    LICENSE-AMY.txt:
      size: 1090
      size_str: 1 KiB
      url: https://github.com/noble1911/vibe-machine/releases/download/v0.5.2-beta/LICENSE-AMY.txt
    vibe-machine.3dsx:
      size: 5339104
      size_str: 5 MiB
      url: https://github.com/noble1911/vibe-machine/releases/download/v0.5.2-beta/vibe-machine.3dsx
    vibe-machine.cia:
      size: 5387200
      size_str: 5 MiB
      url: https://github.com/noble1911/vibe-machine/releases/download/v0.5.2-beta/vibe-machine.cia
  qr:
    vibe-machine.cia: https://db.universal-team.net/assets/images/qr/prerelease/vibe-machine-cia.png
  update_notes: '<h2 dir="auto">Radio sampling and time stretch</h2>

    <p dir="auto">Grab the last <strong>1, 2, 4 or 8 seconds</strong> of a station,
    trim the loop and fit it to your song.</p>

    <ul dir="auto">

    <li><strong>Android</strong> — Open <strong>Sound → Sampler → Radio</strong>.
    The 27 presets include <strong>Rinse FM</strong> and <strong>Kool FM</strong>
    using Android''s AAC decoder.</li>

    <li><strong>3DS</strong> — Open <strong>Synth → SMPL → Radio</strong>. The button
    stays visible when CHOP is on. The 25 presets shared with Android include <strong>KISS
    UK, BBC World Service, Flex FM, Subtle Radio, Capital Dance</strong> and <strong>Mi-Soul</strong>.</li>

    <li><strong>Both</strong> — Tap <strong>Grab</strong> after the bit you want.
    Save an existing take in <strong>LIB</strong> first if you want to keep it. Radio
    stops the transport. Use the arrows to tune and <strong>Fav</strong> to save stations.</li>

    </ul>

    <h3 dir="auto">Fit a sample or SHOTS pad to the beat</h3>

    <p dir="auto">Trim the audio, then tap <strong>FIT</strong> (<strong>STRETCH</strong>
    in the 3DS sampler). Choose one or two beats, or one, two or four bars. <strong>Preview</strong>
    renders offline at the original pitch. Cancel keeps the original. <strong>Apply</strong>
    replaces it and resets trim, recalculates chops on a take, and resets tune on
    a pad. The eight-second limit applies to the result. Large changes can blur attacks.</p>

    <p dir="auto">To play a radio take once, select a <strong>SHOTS</strong> pad and
    load the part''s sample from <strong>Samples</strong> or <strong>LIB</strong>.</p>

    <h3 dir="auto">Installation and stream notes</h3>

    <p dir="auto">Install the APK over the previous Android beta. On 3DS choose the
    3DSX for Homebrew Launcher or the CIA for the HOME Menu. A custom radio.txt on
    the SD card overrides the bundled list. Stations use direct, unencrypted HTTP
    audio and can vary by location or go offline.</p>

    <p dir="auto"><a href="https://github.com/noble1911/vibe-machine/blob/v0.5.2-beta/README.md#radio-sampling-and-time-stretch">Sampler
    guide</a> · <a href="https://github.com/noble1911/vibe-machine/blob/v0.5.2-beta/tests/PERF.md">3DS
    performance tests and hardware results</a> · <a href="https://github.com/noble1911/vibe-machine/compare/v0.5.1-beta...v0.5.2-beta">Full
    changes</a></p>'
  update_notes_md: "\uFEFF## Radio sampling and time stretch\n\nGrab the last **1,\
    \ 2, 4 or 8 seconds** of a station, trim the loop and fit it to your song.\n\n\
    - **Android** — Open **Sound → Sampler → Radio**. The 27 presets include **Rinse\
    \ FM** and **Kool FM** using Android's AAC decoder.\n- **3DS** — Open **Synth\
    \ → SMPL → Radio**. The button stays visible when CHOP is on. The 25 presets shared\
    \ with Android include **KISS UK, BBC World Service, Flex FM, Subtle Radio, Capital\
    \ Dance** and **Mi-Soul**.\n- **Both** — Tap **Grab** after the bit you want.\
    \ Save an existing take in **LIB** first if you want to keep it. Radio stops the\
    \ transport. Use the arrows to tune and **Fav** to save stations.\n\n### Fit a\
    \ sample or SHOTS pad to the beat\n\nTrim the audio, then tap **FIT** (**STRETCH**\
    \ in the 3DS sampler). Choose one or two beats, or one, two or four bars. **Preview**\
    \ renders offline at the original pitch. Cancel keeps the original. **Apply**\
    \ replaces it and resets trim, recalculates chops on a take, and resets tune on\
    \ a pad. The eight-second limit applies to the result. Large changes can blur\
    \ attacks.\n\nTo play a radio take once, select a **SHOTS** pad and load the part's\
    \ sample from **Samples** or **LIB**.\n\n### Installation and stream notes\n\n\
    Install the APK over the previous Android beta. On 3DS choose the 3DSX for Homebrew\
    \ Launcher or the CIA for the HOME Menu. A custom radio.txt on the SD card overrides\
    \ the bundled list. Stations use direct, unencrypted HTTP audio and can vary by\
    \ location or go offline.\n\n[Sampler guide](https://github.com/noble1911/vibe-machine/blob/v0.5.2-beta/README.md#radio-sampling-and-time-stretch)\
    \ · [3DS performance tests and hardware results](https://github.com/noble1911/vibe-machine/blob/v0.5.2-beta/tests/PERF.md)\
    \ · [Full changes](https://github.com/noble1911/vibe-machine/compare/v0.5.1-beta...v0.5.2-beta)\n"
  updated: '2026-12-14T22:16:36Z'
  version: v0.5.2-beta
  version_title: v0.5.2-beta — Radio sampling and time stretch
qr:
  vibe-machine.cia: https://db.universal-team.net/assets/images/qr/vibe-machine-cia.png
source: https://github.com/noble1911/vibe-machine
stars: 0
systems:
- 3DS
title: vibe-machine
update_notes: '<p dir="auto">The biggest update so far, for the 3DS and Android: everything
  from the v0.3 betas, now in a stable release.</p>

  <p dir="auto"><strong>Android has its own interface</strong></p>

  <ul dir="auto">

  <li>Made for a phone instead of copying the 3DS''s two screens, with big pads, a
  beat strip on every page and a visualiser you can tap to fill the screen</li>

  <li>The sounds are creatures, as on the 3DS. They hop to their own track''s notes,
  watch your finger and sleep while muted</li>

  </ul>

  <p dir="auto"><strong>New on the 3DS and Android</strong></p>

  <ul dir="auto">

  <li><strong>SHOTS</strong>: a fifth track for things that play once, like a line
  of a vocal or a riser. Eight pads of up to 8 seconds each, from the microphone,
  your WAVs or the tape</li>

  <li><strong>SAMPLER</strong>: every part now has its own recording, start, end and
  CHOP</li>

  <li><strong>144 ready-made patterns in 12 genres</strong>, in your song''s key</li>

  <li><strong>Tape</strong>: bounce any mix of parts and drums, with the echo and
  reverb ringing out. Loop tracks, choose which rows of a song they play in, or turn
  a bar into a sample</li>

  <li><strong>Quantize</strong> for live recording, from 1/4 to 1/32 and triplets</li>

  <li><strong>Main menu and options</strong>: continue, your mixes, themes, metronome,
  count-in, calmer backgrounds</li>

  <li><strong>Clearer songs</strong>: the row, the time and how far through you are</li>

  <li>A new HOME Menu jingle on the 3DS</li>

  </ul>

  <p dir="auto"><strong>Good to know</strong></p>

  <ul dir="auto">

  <li>Your songs from v0.2.4 and the betas open in this version. Going back afterwards
  isn''t recommended: older versions don''t have the shots or the parts'' own samples</li>

  <li>Tested with automated checks and on the Android emulator, including an update
  from v0.2.4. The new features haven''t been measured on an original 3DS, so if a
  busy song starts to break up, please <a href="https://github.com/noble1911/vibe-machine/issues">say
  so</a></li>

  </ul>

  <p dir="auto"><strong>Installing</strong>: <code class="notranslate">vibe-machine.apk</code>
  for Android (it updates any earlier version and keeps your songs), <code class="notranslate">vibe-machine.cia</code>
  or <code class="notranslate">vibe-machine.3dsx</code> for the 3DS. The <a href="https://github.com/noble1911/vibe-machine/blob/v0.4.0/docs/TUTORIAL.md">guide</a>
  covers everything.</p>

  <p dir="auto"><strong>Full changelog</strong>: <a class="commit-link" href="https://github.com/noble1911/vibe-machine/compare/v0.2.4...v0.4.0"><tt>v0.2.4...v0.4.0</tt></a></p>'
updated: '2026-12-13T22:42:31Z'
version: v0.4.0
version_title: v0.4.0
website: https://noble1911.github.io/vibe-machine/
wiki: https://noble1911.github.io/vibe-machine/
---
