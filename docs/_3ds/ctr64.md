---
author: gl91306
avatar: https://avatars.githubusercontent.com/u/75343148?v=4
categories:
- emulator
color: '#e6b58f'
color_bg: '#80644f'
created: '2026-11-14T08:14:24Z'
description: N64 emulator for the Nintendo 3DS, built on Mupen64Plus-Next and GLideN64
download_page: https://github.com/gl91306/ctr64/releases
downloads:
  ctr64-release.zip:
    size: 9344876
    size_str: 8 MiB
    url: https://github.com/gl91306/ctr64/releases/download/v0.9.7/ctr64-release.zip
  ctr64.cia:
    size: 4975552
    size_str: 4 MiB
    url: https://github.com/gl91306/ctr64/releases/download/v0.9.7/ctr64.cia
  ctr64_bigmem.cia:
    size: 4975552
    size_str: 4 MiB
    url: https://github.com/gl91306/ctr64/releases/download/v0.9.7/ctr64_bigmem.cia
  ctr64_o3ds_test.cia:
    size: 4975552
    size_str: 4 MiB
    url: https://github.com/gl91306/ctr64/releases/download/v0.9.7/ctr64_o3ds_test.cia
github: gl91306/ctr64
icon: https://raw.githubusercontent.com/gl91306/ctr64/main/ctr64/cia/icon.png
image: https://raw.githubusercontent.com/gl91306/ctr64/main/ctr64/cia/banner.png
image_length: 19185
layout: app
license: GPL 2.0
llm_generation: 'yes'
qr:
  ctr64.cia: https://db.universal-team.net/assets/images/qr/ctr64-cia.png
  ctr64_bigmem.cia: https://db.universal-team.net/assets/images/qr/ctr64_bigmem-cia.png
  ctr64_o3ds_test.cia: https://db.universal-team.net/assets/images/qr/ctr64_o3ds_test-cia.png
recent_releases: 1
release_is_git: false
source: https://github.com/gl91306/ctr64
stars: 111
systems:
- 3DS
title: ctr64
unique_ids:
- '0xF7640'
update_notes: '<p dir="auto"><strong>ctr64 0.9.7 (beta)</strong></p>

  <p dir="auto">The feature update: play together over Wi-Fi, 3D, 64DD disks, iQue
  games and your games right on the HOME Menu :))</p>

  <p dir="auto"><strong>Which cia should i choose?</strong></p>

  <ul dir="auto">

  <li><code class="notranslate">ctr64.cia</code>: use this one (New 3DS and Old 3DS).</li>

  <li><code class="notranslate">ctr64_bigmem.cia</code>: New 3DS only, 178 MB mode
  for games over about 48 MB (Conker, Resident Evil 2,<br>

  Pokemon Stadium 2, Dinosaur Planet, big hacks). The system restarts when ctr64 opens
  and closes.</li>

  <li><code class="notranslate">ctr64_o3ds_test.cia</code>: for Old 3DS that show
  a black screen at start with <code class="notranslate">ctr64.cia</code>.</li>

  </ul>

  <p dir="auto"><strong>New</strong></p>

  <ul dir="auto">

  <li>

  <p dir="auto"><strong>Multiplayer over Wi-Fi</strong>: play the multiplayer modes
  of N64 games with 2 to 4 3DSes on the same Wi-Fi. It works like everyone is plugged
  into the same N64.</p>

  <ol dir="auto">

  <li>Everyone needs the same ctr64 version and the same ROM.</li>

  <li>Everyone selects the game in the list and presses <strong>R</strong> (or taps
  Play together).</li>

  <li>One player picks <strong>Host</strong> and everyone else picks <strong>Join</strong>.</li>

  <li>Once everyone shows up the host presses <strong>Start</strong> and the game
  boots on every 3DS.</li>

  <li>Pick multiplayer in the game''s own menu. The host is player 1 and the rest
  are players 2 to 4 in the order they joined.</li>

  </ol>

  <p dir="auto">Every 3DS shows the full split screen. The game uses the host''s save
  and nobody else''s save gets touched. If someone opens the pause menu it pauses
  for everyone, and if someone leaves the game ends for everyone.</p>

  </li>

  <li>

  <p dir="auto"><strong>3D mode</strong> (<a class="issue-link js-issue-link" data-error-text="Failed
  to load title" data-id="6573243246" data-permission-text="Title is private" data-url="https://github.com/gl91306/ctr64/issues/16"
  data-hovercard-type="issue" data-hovercard-url="/gl91306/ctr64/issues/16/hovercard"
  href="https://github.com/gl91306/ctr64/issues/16">#16</a>): real stereoscopic 3D
  with the 3D slider. Some heavy games get slower with it on (Mario Kart 64 for example)
  so turn the slider down for those.</p>

  </li>

  <li>

  <p dir="auto"><strong>Games on the HOME Menu</strong> (<a class="issue-link js-issue-link"
  data-error-text="Failed to load title" data-id="7130813836" data-permission-text="Title
  is private" data-url="https://github.com/gl91306/ctr64/issues/37" data-hovercard-type="issue"
  data-hovercard-url="/gl91306/ctr64/issues/37/hovercard" href="https://github.com/gl91306/ctr64/issues/37">#37</a>):
  press <strong>SELECT</strong> on a game to give it its own icon and 3D banner on
  the HOME Menu. Opening it starts the game right away.</p>

  </li>

  <li>

  <p dir="auto"><strong>64DD</strong>: put <code class="notranslate">.ndd</code> disks
  next to your games. Changing disks is in the pause menu. Needs the 64DD IPL, see
  the README.</p>

  </li>

  <li>

  <p dir="auto"><strong>iQue Player games</strong> (<a class="issue-link js-issue-link"
  data-error-text="Failed to load title" data-id="6738247922" data-permission-text="Title
  is private" data-url="https://github.com/gl91306/ctr64/issues/25" data-hovercard-type="issue"
  data-hovercard-url="/gl91306/ctr64/issues/25/hovercard" href="https://github.com/gl91306/ctr64/issues/25">#25</a>):
  the Chinese releases run and save.</p>

  </li>

  <li>

  <p dir="auto"><strong>Random game</strong> (<a class="issue-link js-issue-link"
  data-error-text="Failed to load title" data-id="6738438545" data-permission-text="Title
  is private" data-url="https://github.com/gl91306/ctr64/issues/26" data-hovercard-type="issue"
  data-hovercard-url="/gl91306/ctr64/issues/26/hovercard" href="https://github.com/gl91306/ctr64/issues/26">#26</a>):
  press <strong>L</strong> in the game list.</p>

  </li>

  <li>

  <p dir="auto"><strong>Save converter</strong> (<a class="issue-link js-issue-link"
  data-error-text="Failed to load title" data-id="6836481202" data-permission-text="Title
  is private" data-url="https://github.com/gl91306/ctr64/issues/31" data-hovercard-type="issue"
  data-hovercard-url="/gl91306/ctr64/issues/31/hovercard" href="https://github.com/gl91306/ctr64/issues/31">#31</a>):
  fixed for SRAM saves like Ocarina of Time and Hero of Law.</p>

  </li>

  <li>

  <p dir="auto">New startup animation.</p>

  </li>

  <li>

  <p dir="auto">1:1 Pixel is gone because it looked the same as 4:3.</p>

  </li>

  </ul>

  <p dir="auto"><strong>Speed</strong></p>

  <ul dir="auto">

  <li>Auto frameskip is smoother and a lot of heavy scenes run faster (Space Invaders,
  Indiana Jones, Transformers, Wave Race and more).</li>

  <li>362 games were run on my New 3DS: 350 of them are at full speed in both a menu
  and a gameplay scene (it was 269 of 305 in 0.9.6). Nuclear Strike 64, Rogue Squadron,
  Golden Nugget 64 and Madden 2001 went from 54-81% to 100%.</li>

  <li>The slowest ones left are Stunt Racer 64 (51%), World Driver Championship (64%)
  and Rayman 2 (73%).</li>

  <li>The Old 3DS numbers in the list are still from 0.9.6. I''ll test those again
  after this release.</li>

  </ul>

  <p dir="auto"><strong>Fixed</strong></p>

  <ul dir="auto">

  <li>Castlevania 64: freeze at the giant skeleton and the empty black box in the
  file menu.</li>

  <li>Donkey Kong 64: black pause menu background and the stutter in the startup logos
  (it can still hitch once the first time you start it after updating).</li>

  <li>Looney Tunes Duck Dodgers: Planet E runs at full speed now. Roadsters Trophy
  and Battle for Naboo are faster too.</li>

  <li>World Driver Championship: loading a save state no longer freezes the game.</li>

  <li>Banjo-Tooie: menu pictures jumping back and forth.</li>

  <li>WCW/nWo Revenge: flicker in matches.</li>

  <li>Hey You, Pikachu!: flashing HUD.</li>

  <li>Air Boarder 64 and Choro Q 64 2: black screens.</li>

  <li>Doraemon: missing trees, objects and dialogue text.</li>

  <li>SM64 Last Impact and Mario in the Multiverse: they start and play now.</li>

  <li>Hero of Law: black room after dialogue.</li>

  <li>Vanish Cap (<a class="issue-link js-issue-link" data-error-text="Failed to load
  title" data-id="7170192252" data-permission-text="Title is private" data-url="https://github.com/gl91306/ctr64/issues/39"
  data-hovercard-type="issue" data-hovercard-url="/gl91306/ctr64/issues/39/hovercard"
  href="https://github.com/gl91306/ctr64/issues/39">#39</a>): see-through again instead
  of invisible.</li>

  <li>Mario Kart 64: fixed a crash that could happen when it starts (other games could
  hit it too).</li>

  <li>Rosalina screen filters stay on when a game starts (<a class="issue-link js-issue-link"
  data-error-text="Failed to load title" data-id="7166607510" data-permission-text="Title
  is private" data-url="https://github.com/gl91306/ctr64/issues/38" data-hovercard-type="issue"
  data-hovercard-url="/gl91306/ctr64/issues/38/hovercard" href="https://github.com/gl91306/ctr64/issues/38">#38</a>).</li>

  <li>Top Gear Hyper Bike: ground textures. Top Gear Overdrive: rev counter. Extreme-G
  2: the moon. Pokemon Stadium 2: lines on the menu panels.</li>

  <li>F1 Racing Championship, F1 Pole Position 64, Fighter Destiny 2, Battlezone,
  Deadly Arts, Batman Beyond, Bust-A-Move 2, All-Star Tennis 99, Super Bowling, Virtual
  Pro Wrestling 64, Namco Museum 64, NBA in the Zone ''98 and 2000: wrong or missing
  graphics.</li>

  <li>Resident Evil 2 no longer freezes on its first screen.</li>

  <li>Extreme-G 2 no longer stops during its intro. The cause could hit any game that
  loads its code in pieces.</li>

  <li>Vigilante 8: the title screen is no longer black. Taz Express: missing first
  letters are back.</li>

  <li>85 Japanese games were tested for the first time and a lot of their graphics
  problems are fixed (Pokemon Stadium (J), Eikou no Saint Andrews, Jikkyou World Soccer
  3, Bakushou Jinsei 64 and more).</li>

  <li>If ctr64 crashes while a game starts you now get the crash screen instead of
  a frozen console.</li>

  </ul>

  <p dir="auto"><strong>Known issues</strong></p>

  <ul dir="auto">

  <li>Multiplayer was tested with one 3DS and a PC but not with two real 3DSes yet.
  If you have two pls try it and lmk how it goes.</li>

  <li>64DD games don''t work in multiplayer yet and save states are off while you
  play together.</li>

  </ul>

  <p dir="auto">Full list: <a href="https://github.com/gl91306/ctr64/blob/main/ctr64/COMPATIBILITY.md">COMPATIBILITY.md</a>.</p>

  <p dir="auto"><strong>Install / update</strong>: scan the QR code in FBI (Remote
  Install &gt; Scan QR Code), or install <code class="notranslate">ctr64.cia</code>
  with FBI.<br>

  Copy the <code class="notranslate">3ds</code> folder from the zip to the SD card
  root (compile lists), and put your games in <code class="notranslate">sdmc:/3ds/ctr64/roms/</code>.</p>

  <p dir="auto"><a target="_blank" rel="noopener noreferrer nofollow" href="https://raw.githubusercontent.com/gl91306/ctr64/main/docs/ctr64-qr.png"><img
  src="https://raw.githubusercontent.com/gl91306/ctr64/main/docs/ctr64-qr.png" alt="QR
  code: install ctr64.cia with FBI" style="max-width: 100%;"></a></p>'
updated: '2026-12-26T04:53:02Z'
version: v0.9.7
version_title: ctr64 0.9.7 (beta)
---
### Installation instructions

<div class="alert alert-info">These installation instructions have been automatically generated based on Universal-Updater's installation scripts</div>
<details class="alert alert-secondary"><summary>ctr64.3dsx</summary>
<ol>
<li>Download <code>ctr64-release.zip</code></li>
<li>Extract <code>/3ds/ctr64</code> from the zip to <code>/3ds/ctr64</code> on your SD card</li>
<li>Extract <code>/ctr64.3dsx</code> from the zip to <code>/cias/3ds/ctr64.cia</code> on your SD card</li>
</ol>
</details>

<details class="alert alert-secondary"><summary>ctr64.cia</summary>
<ol>
<li>Download <code>ctr64-release.zip</code></li>
<li>Extract <code>/3ds/ctr64</code> from the zip to <code>/3ds/ctr64</code> on your SD card</li>
<li>Extract <code>/ctr64.cia</code> from the zip to <code>/cias/ctr64.cia</code> on your SD card</li>
<li>Insert your SD card back into your 3DS and turn it on</li>
<li>Install and delete <code>/cias/ctr64.cia</code> using FBI or GodMode9</li>
</ol>
</details>

<details class="alert alert-secondary"><summary>[New 3DS] ctr64_bigmem.cia</summary>
<ol>
<li>Download <code>ctr64-release.zip</code></li>
<li>Download <code>ctr64_bigmem.cia</code> to <code>/cias/ctr64_bigmem.cia</code> on your SD card</li>
<li>Extract <code>/3ds/ctr64</code> from the zip to <code>/3ds/ctr64</code> on your SD card</li>
<li>Insert your SD card back into your 3DS and turn it on</li>
<li>Install and delete <code>/cias/ctr64_bigmem.cia</code> using FBI or GodMode9</li>
</ol>
</details>

<details class="alert alert-secondary"><summary>[Old 3DS] ctr64_o3ds_test.cia</summary>
<ol>
<li>Download <code>ctr64-release.zip</code></li>
<li>Download <code>ctr64_bigmem.cia</code> to <code>/cias/ctr64_bigmem.cia</code> on your SD card</li>
<li>Extract <code>/3ds/ctr64</code> from the zip to <code>/3ds/ctr64</code> on your SD card</li>
<li>Insert your SD card back into your 3DS and turn it on</li>
<li>Install and delete <code>/cias/ctr64_o3ds_test.cia</code> using FBI or GodMode9</li>
</ol>
</details>

