---
author: Ethan Bar
avatar: https://avatars.githubusercontent.com/u/191284015?v=4
categories:
- game
color: '#9995ae'
color_bg: '#706d80'
created: '2026-11-22T22:12:12Z'
description: Sonic Adventure (Dreamcast) recompilation project for the New 3DS
download_page: https://github.com/EthanB100/SARecomp3DS/releases
downloads:
  sarecomp3ds.cia:
    size: 37920192
    size_str: 36 MiB
    url: https://github.com/EthanB100/SARecomp3DS/releases/download/v0.5.0/sarecomp3ds.cia
github: EthanB100/SARecomp3DS
icon: https://raw.githubusercontent.com/EthanB100/universal-db-images/main/icon%2048x48.png
image: https://raw.githubusercontent.com/EthanB100/universal-db-images/main/banner%20256x128.png
image_length: 35256
layout: app
license: gpl-2.0
license_name: GNU General Public License v2.0
llm_generation: 'yes'
preinstall_message: 'Attention: New 3DS ONLY. You need your own game files of the
  Dreamcast (.gdi), PAL version of the game and put them into 3ds/sarecomp. Sound
  needs the file dspfirm.cdc which goes into the 3ds folder itself.'
qr:
  sarecomp3ds.cia: https://db.universal-team.net/assets/images/qr/sarecomp3ds-cia.png
source: https://github.com/EthanB100/SARecomp3DS
stars: 26
systems:
- 3DS
title: Sonic Adventure 3DS
unique_ids:
- '0xFF35E'
update_notes: '<p dir="auto">You need your own Sonic Adventure disc (the European
  release) and a New 3DS, or a New 2DS XL (we have not tried one), with custom firmware.</p>

  <h2 dir="auto">The big changes</h2>

  <p dir="auto"><strong>The game is much faster in general:</strong> at all 60 places
  we timed across the game, an earlier build of this version showed 7 to 44% more
  pictures a second (in an emulator). On a New 3DS XL the main processor now needs
  on average about 40% less time for a picture in five of the slowest acts, and the
  slowest second of the last fight, Perfect Chaos, shows about 20 pictures instead
  of 13 (30 is full speed). <strong>The top screen now shows its full 800 pixels across</strong>
  instead of 400, so edges and small text are sharper. <strong>Flat and 3D are one
  game now:</strong> 800 pixels while the 3D slider is all the way down, 3D when you
  push it up, and no separate 3D version any more. <strong>And you can update from
  inside the game:</strong> it tells you when a new version is out, and "Update now"
  in the Menu downloads and installs it.</p>

  <h2 dir="auto">Coming from 0.2.0?</h2>

  <p dir="auto">Download <code class="notranslate">sarecomp3ds.cia</code> at the bottom
  of this page, or scan the QR code further down, and install it over the game you
  have, with FBI as before. <strong>That''s it:</strong> your save, your settings
  and your game files stay as they are. 0.2.0 has no updater, so this version goes
  in by hand. From 0.5.0 on you can update from inside the game.</p>

  <p dir="auto">Coming from the separate 3D version (0.2.0-3d)? Install this same
  file and start it once, then delete "Sonic Adventure 3D" in System Settings (Data
  Management &gt; Nintendo 3DS &gt; Software). Both use the same save.</p>

  <h2 dir="auto">Full update notes</h2>

  <p dir="auto"><strong>Speed and loading</strong></p>

  <ul dir="auto">

  <li>The game is much faster in general, not only in its slowest places: 60 places
  timed across the game, all of them faster (7 to 44% more pictures a second, in an
  emulator with an earlier build of this version, against the game without this version''s
  speed work).</li>

  <li>On a New 3DS XL, along a fixed test route through five of the slowest acts,
  the main processor needs on average about 40% less time for a picture than without
  this version''s speed work: the most in Windy Valley 2 (51.6 ms became 27.1), the
  least in Final Egg 2 (36.1 became 25.1). In one person''s play of a test version
  these acts averaged 28 to 30 pictures a second (30 is full speed), with 20 in the
  slowest second. The game still does not run at full speed everywhere. By the game''s
  own clock a change of level or section may now and then end 1/60 of a second sooner.</li>

  <li>The last fight, Perfect Chaos, no longer drops to half its speed in the seconds
  after each hit, when hundreds of small sprites are on the screen: in one whole fight
  on a New 3DS XL, with a test version of 24 December, its slowest second now shows
  about 20 pictures instead of 13.</li>

  <li>Less delay from a button to the picture: about 16 ms on average in five slow
  acts (9 to 22), worked out from the logs of two runs on a New 3DS XL.</li>

  <li>The film with the company''s name begins about 2.8 seconds sooner (measured
  on a New 3DS XL): the game''s black picture before it is not waited out any more.</li>

  <li>On a New 3DS XL loading a stage takes about 2 seconds less, and a start about
  1 second less from the second one on. For the quicker start, the first one makes
  a file of 4.3 MB on the SD card, once, and takes some seconds longer.</li>

  </ul>

  <p dir="auto"><strong>Top screen: 800 pixels and 3D</strong></p>

  <ul dir="auto">

  <li>With the 3D slider all the way down, the top screen shows its full width of
  800 pixels instead of 400: sharper edges and small text (with Supersampling on,
  not yet seen on a console). In five heavy stages that cost on average about 1% of
  the speed.</li>

  <li>Above that the picture is in 3D: gentle at first, strongest at the top. The
  game changes between the two by itself, also while you play. <strong>If your slider
  is up, the picture is now in 3D:</strong> lower it if the depth is too strong. Nothing
  comes out of the screen.</li>

  <li>3D at its strongest cost on average about 5% of the speed in those five stages
  (about 9% in Final Egg 2). That was measured before most of this version''s speed
  work, so the share is probably a little larger now. The most we have seen is in
  the fight with Chaos 4: about 19 pictures a second in 3D and 25 without, in one
  fight.</li>

  <li>In Sky Chase the picture is always flat: in 3D the aiming markers stood in front
  of their targets. With Supersampling on, the 3D pictures are drawn without it. A
  New 2DS XL has no 3D.</li>

  <li>The separate "Sonic Adventure 3D" is retired. Its settings 3D, Depth, Pop-out
  and Screen are gone, "3D: Off" too: the slider decides. If it froze on its last
  3D picture, 3D is off here for one start, and a page says so.</li>

  <li>The picture that slides in when an item box breaks is no longer blurred where
  that was reported, on the run down the building in Speed Highway.</li>

  <li>The red arrows on the floor in Sky Deck, act 3, no longer flicker from some
  views.</li>

  <li>The HUD on the top screen is larger, if you moved it there. <code class="notranslate">hud_top_scale=100</code>
  in <code class="notranslate">config.txt</code> brings the old size back.</li>

  <li>Big''s fishing display and Egg Viper''s long gauge stay in one piece on the
  top screen. Before, with the HUD on the bottom screen, parts of them were shown
  there without the rest.</li>

  </ul>

  <p dir="auto"><strong>Updates from inside the game</strong></p>

  <ul dir="auto">

  <li>At each start the game asks GitHub whether a newer version is out. If one is,
  a page tells you, once for each version, and the Menu keeps a reminder for up to
  14 days. If it cannot ask (wireless off, for example), a short note says so.</li>

  <li>"Update now" in the Menu (hold SELECT) downloads the new version, checks it,
  installs it over the game and closes the game; you start it again from the HOME
  Menu. It took a little over 4 minutes in our test, with 4 of the 38 MB already there
  from an earlier try. If the download stops, the next try goes on from there. Your
  save and settings stay.</li>

  <li>The game goes online only for its own updates. It sends nothing about you; GitHub
  sees your internet address, as for any web page. Settings &gt; Game &gt; Check for
  updates turns that off from the next start. To stop it before the first start, switch
  wireless off, or write <code class="notranslate">update_check=0</code> into <code
  class="notranslate">sdmc:/3ds/sarecomp/config.txt</code>. More in <a href="https://github.com/EthanB100/SARecomp3DS#privacy">Privacy</a>.</li>

  <li>Settings &gt; Game &gt; Check now asks again, as long as Check for updates is
  On.</li>

  </ul>

  <p dir="auto"><strong>Sound</strong></p>

  <ul dir="auto">

  <li>The sound now stops at once, with a short fade, when you open the Menu or the
  HOME Menu or close the lid, and fades in again when you go on. The way back from
  the HOME Menu no longer begins with a crack.</li>

  </ul>

  <p dir="auto"><strong>Bottom screen</strong></p>

  <ul dir="auto">

  <li>Between two stages the whole bottom screen goes dark with the top screen, and
  the new place''s name comes when that one fades in, with your own picture of the
  place if you have added one. Before, it flashed up in between. It also goes dark
  with the top screen from one area of a field to the next.</li>

  <li>Froggy, who turns on the bottom screen on Sand Hill and in Big''s stages, also
  stays when the setting Pictures is Off, over black. In Big''s stages he is now as
  large as on Sand Hill and turns as smoothly.</li>

  <li>In fights with a longer boss gauge (Chaos 2, 4 and 6 and Perfect Chaos, for
  example) the word "Target:" no longer lies on the time.</li>

  <li>In Sky Chase the score and the Tornado''s gauge go where the rest of the HUD
  goes. Before, they stayed small on the top screen.</li>

  <li>After a warp, your own picture of the place you left no longer stays under the
  new place''s name.</li>

  <li>Your own pictures get their memory when the game starts. Before, they could
  stay away until the next start if memory was short in the moment one was needed.</li>

  <li>A long sentence on the status line is shown in two lines instead of being shrunk
  to one.</li>

  </ul>

  <p dir="auto"><strong>Menu, warps and skipping</strong></p>

  <ul dir="auto">

  <li>START works in the cutscene a warp arrives in, from the first moment (Red Mountain
  1, Chaos 6, Egg Viper and Perfect Chaos as Sonic, for example). Before, a press
  in its first minute did nothing.</li>

  <li>The Warp page now says what Perfect Chaos begins with: two cutscenes (about
  4 minutes; START skips them), then the fight.</li>

  <li>The Warp page no longer offers "Twinkle Park 2 (Amy)" to Sonic. There the picture
  stayed black and he died at once. It stays on Amy''s page.</li>

  <li>A warp as Knuckles into a story not yet started ends his opening movie by itself,
  about 15 seconds sooner.</li>

  <li>When a warp is not possible at the moment, the Menu says why.</li>

  <li>In Settings the rows stay in place while the help text changes, and "N changed"
  stays on a row only while the change waits for the next start.</li>

  </ul>

  <p dir="auto"><strong>Small fixes</strong></p>

  <ul dir="auto">

  <li>With "Tails follows Sonic" On, the game could stand still as an act began. This
  was found on the PC, in Red Mountain 1, and is fixed.</li>

  <li>Holding START and SELECT to quit, SELECT for the Menu or a finger on the touch
  screen no longer ends too early when the console''s clock steps back a little in
  that moment.</li>

  <li>The game also closes when the console''s sound chip no longer answers. Nobody
  has seen that happen.</li>

  <li>If <code class="notranslate">postpal-main-ram.bin</code> on the SD card is cut
  short, the screen says what to do: delete it, and the next start makes it again
  from your disc.</li>

  <li>The game''s messages call the disc the European release instead of naming a
  version number.</li>

  </ul>

  <p dir="auto">Nearly every part of the speed work can be turned off in <code class="notranslate">config.txt</code>:
  <a href="https://github.com/EthanB100/SARecomp3DS/blob/v0.5.0/docs/CONFIG.md">CONFIG.md</a>
  lists the switches. <a href="https://github.com/EthanB100/SARecomp3DS/blob/v0.5.0/CHANGELOG.md">CHANGELOG.md</a>
  has the details, and what changed for people who build the project themselves.</p>

  <h2 dir="auto">Known issues</h2>

  <ul dir="auto">

  <li>A player of an earlier version reported that the last fight, Perfect Chaos,
  now and then stood still for a few seconds at a time. In our own fights it never
  did, and what made it stand still for that player is not found. If this version
  does it to you, please <a href="https://github.com/EthanB100/SARecomp3DS/issues">report
  it</a>.</li>

  <li>Now and then the check for updates at the start gets no answer although the
  console is online (once in 11 starts in our tests). The next start asks again.</li>

  <li>The others are in the <a href="https://github.com/EthanB100/SARecomp3DS#status">README</a>.</li>

  </ul>

  <h2 dir="auto">New here? How to install</h2>

  <ul dir="auto">

  <li>First put your disc''s files (about 1.2 GB) and a sound file on the SD card:
  the README has <a href="https://github.com/EthanB100/SARecomp3DS#what-you-need">what
  you need</a> and <a href="https://github.com/EthanB100/SARecomp3DS#install">every
  step</a>.</li>

  <li>With the console online: open FBI, choose Remote Install, then Scan QR Code,
  and scan this code.</li>

  <li>Or download <code class="notranslate">sarecomp3ds.cia</code> below, copy it
  to the SD card and install it with FBI.</li>

  </ul>

  <p dir="auto"><a target="_blank" rel="noopener noreferrer nofollow" href="https://raw.githubusercontent.com/EthanB100/SARecomp3DS/adf0227e66abf658d812ac2f0e4aefd7d6261949/docs/install-qr.png"><img
  src="https://raw.githubusercontent.com/EthanB100/SARecomp3DS/adf0227e66abf658d812ac2f0e4aefd7d6261949/docs/install-qr.png"
  alt="QR code that installs sarecomp3ds.cia, version 0.5.0" style="max-width: 100%;"></a></p>

  <p dir="auto">To go back to <a href="https://github.com/EthanB100/SARecomp3DS/releases/tag/v0.2.0">0.2.0</a>,
  install it over this version: it uses the same save.</p>

  <h2 dir="auto">The file</h2>

  <p dir="auto"><code class="notranslate">sarecomp3ds.cia</code>, 37,920,192 bytes<br>

  SHA-256 <code class="notranslate">7aecff63363ffe84add653f6650036314de0431b906015f458bd9f7003848512</code></p>

  <p dir="auto">Licences of the parts made by others: <a href="https://github.com/EthanB100/SARecomp3DS/blob/v0.5.0/THIRD_PARTY_NOTICES.md">THIRD_PARTY_NOTICES.md</a></p>

  <p dir="auto">This is an unofficial homebrew project, not affiliated with SEGA or
  Nintendo.</p>'
updated: '2026-12-25T00:14:40Z'
version: v0.5.0
version_title: Sonic Adventure 3DS v0.5.0
---
