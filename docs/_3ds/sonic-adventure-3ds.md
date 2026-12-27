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
    size: 38481344
    size_str: 36 MiB
    url: https://github.com/EthanB100/SARecomp3DS/releases/download/v0.5.1/sarecomp3ds.cia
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

  <p dir="auto">This is a smaller update after 0.5.0. It repairs what players and
  we have found since: a freeze, lost button presses and sounds that went missing.
  It also brings 3D to the game''s menus and gives light and gloss their real colours.</p>

  <p dir="auto"><strong>Coming from 0.5.0?</strong> Choose Update now when the game
  offers it, or install the new file over your game. Your saves and settings stay.</p>

  <p dir="auto"><strong>Coming from 0.2.0?</strong> Download <code class="notranslate">sarecomp3ds.cia</code>
  at the bottom of this page and install it over the game you have, with FBI as before,
  or get it with Universal-Updater. What else is new for you stands on the <a href="https://github.com/EthanB100/SARecomp3DS/releases/tag/v0.5.0">page
  of 0.5.0</a>.</p>

  <h2 dir="auto">Fixed</h2>

  <ul dir="auto">

  <li><strong>Choosing "Sound Output" in the game''s own Options no longer freezes
  the game.</strong> Mono really plays both sides together now, in the game and in
  its films, and your choice is still there the next time you play.</li>

  <li><strong>Buttons and the stick work while the game saves.</strong> While "NOW
  SAVING" showed, the game could miss your presses, or keep running after you had
  let go of the stick. In our test START worked from about the middle of "NOW SAVING"
  on.</li>

  <li><strong>Sounds no longer go missing after many stages.</strong> After 16 or
  more stage loads without closing the game, some sounds, such as Sonic''s jump and
  Spin Dash, were heard once in each stage and then no more, until you started the
  game again.</li>

  <li><strong>The sound keeps up in Twinkle Park''s kart section</strong> when a kart
  scrapes along a barrier, and near the end of Speed Highway 1. Before, it could crackle
  in both places.</li>

  <li><strong>The update check tries a second time</strong> before it says "Could
  not check for updates", if the network broke off before GitHub had answered.</li>

  <li><strong>The bars behind the names in the game''s menus are blue, as on the Dreamcast:</strong>
  in Options, Sound Test, Emblem Results and Trial Action Stage, and the four fields
  on Select a file. Before, they were black. The selected song''s bar in Sound Test
  is red.</li>

  <li><strong>The game tells you when the copy of your disc on the SD card is not
  complete,</strong> for example because copying broke off: a page at the start says
  so and what to do. Before, the game stood still a few seconds after the start, without
  a word, or single stages were broken. It finds files that are cut off or missing
  at the end of the copy, not every kind of damage. Your save is not touched. Such
  a copy may have started in 0.5.0; now the game starts again once the copy is whole.</li>

  <li><strong>The page "The game could not be prepared on this console" also asks
  whether your disc is modified,</strong> and says what to do then: start once with
  the unmodified disc.</li>

  <li><strong>Opening Luma''s own menu while the game shows 3D no longer switches
  3D off.</strong> That could happen if you left the menu open for more than two seconds
  just while the game waited for the graphics chip, and 3D then stayed off. If that
  happened to you, this version tries 3D again by itself, at its second start at the
  latest. Nobody has reported it; it turned up while the code was being checked.</li>

  <li><strong>The progress bar on the bottom screen shows where Amy and Gamma are
  also with the HUD on the top screen or off.</strong> Their icon was missing on the
  bar then.</li>

  <li><strong>A full SD card no longer holds the game up when the session log is on.</strong>
  Before, the game stood still once for about 2 seconds, and from then on START skipped
  nothing until you closed the game. While "Bug-report recording" is on too, the game
  still waits for its log. On your own save START may still skip nothing until the
  card has room again: the save is copied first, and the copy takes 128 KB.</li>

  <li><strong>Rare cases:</strong> if the SD card fails once while the game reads
  your disc copy, the game asks again. Four ways in which a film could have frozen
  the game are closed; nobody has reported such a freeze.</li>

  <li><strong>A warp that you choose while the Chao Race''s own menu is open</strong>
  gives the right reason for waiting: "Warp goes when you can move again".</li>

  </ul>

  <h2 dir="auto">New</h2>

  <ul dir="auto">

  <li><strong>3D in the game''s menus.</strong> With the 3D slider up, the title screen,
  the menus behind it and the character select now have depth. The pause box, the
  results and GAME OVER stay flat. One thing is still wrong there, see Known issues.</li>

  <li><strong>Stronger 3D</strong>, a switch in Settings &gt; Picture. It makes the
  3D 1.4 times as deep and can strain your eyes more, so it is Off unless you turn
  it on. Sky Chase stays flat.</li>

  <li><strong>Reset rings at bosses</strong>, a switch in Settings &gt; Game. On,
  you start every boss with 0 rings, and those you brought are gone; only Super Sonic
  still gets his 50 against Perfect Chaos. It is Off unless you turn it on.</li>

  <li><strong>The update page can show a longer list of what is new:</strong> choose
  "What''s new" there. You will see it at the next update, because the version you
  have draws that page.</li>

  </ul>

  <h2 dir="auto">Looks different</h2>

  <ul dir="auto">

  <li><strong>Light and gloss on surfaces have their colours.</strong> Before, they
  were grey: the blue moonlight in Big''s opening scene, the sheen on the snow in
  Ice Cap 2 and 3 and the green light inside the Egg Carrier, among other places such
  as Egg Viper, E-101 Beta and Hot Shelter 1.</li>

  <li><strong>The sky in Ice Cap 2 has its colours,</strong> dark blue above and violet
  and pink below, as on the Dreamcast. Before, it was dark blue all over. You see
  it only where the camera looks past the mountain.</li>

  <li><strong>Some distant surfaces look calmer</strong>, such as the trees and banks
  around Chaos 4 and the far water in Windy Valley 1. A few lose fine detail with
  it: the far wire mesh in Windy Valley 3, and the emblem on a table in Casinopolis.
  If you would rather see every texture in full, set Distant textures (Settings &gt;
  Picture) to Sharp and start the game again; distant surfaces shimmer more then.
  <code class="notranslate">mipmake=0</code> in <code class="notranslate">config.txt</code>
  brings the old look back.</li>

  <li><strong>Error texts on the black pages are a brighter red,</strong> easier to
  read.</li>

  </ul>

  <h2 dir="auto">Faster</h2>

  <ul dir="auto">

  <li><strong>The breaking glass at the end of Speed Highway 2.</strong> The slowest
  second of the whole stage now has 28.5 pictures, with 3D on (30 is full speed).
  A test version of 0.5.0 fell to 19 to 21 when the glass broke, without 3D.</li>

  <li><strong>Chaos 4.</strong> As Sonic it averaged 28.1 pictures a second in 3D
  and 29.5 without; in 0.5.0 it was 19.4 and 25.6. As Tails it is slower: 23.8 and
  25.3. These are single fights on a New 3DS XL, and no two fights are the same.</li>

  </ul>

  <h2 dir="auto">Long sessions</h2>

  <ul dir="auto">

  <li><strong>E-101 mkII, Chaos 4 and the Chao Garden in Station Square should hardly
  get slower any more the longer you play without closing the game.</strong> This
  is by a calculation, not measured on a console. The picture stays the same.</li>

  </ul>

  <h2 dir="auto">What we have tried</h2>

  <p dir="auto">We played this version on a New 3DS XL for about 35 minutes, before
  the last two fixes for films were in it: 19 acts of 10 stages, many of them only
  for a few seconds, the fight with Chaos 4 and the adventure fields. With those fixes
  in it we watched the opening film to its end, skipped it with START, and played
  a few more minutes, in Twinkle Park as Amy and in Hot Shelter as Gamma. Some things
  we have only checked on the PC, for example the pages about the disc copy, the full
  SD card and the sky in Ice Cap 2. <a href="https://github.com/EthanB100/SARecomp3DS/blob/v0.5.1/CHANGELOG.md">CHANGELOG.md</a>
  names them all and has the details.</p>

  <h2 dir="auto">Known issues</h2>

  <ul dir="auto">

  <li>A player of an earlier version reported that the last fight, Perfect Chaos,
  now and then stood still for a few seconds at a time. In our own fights it never
  did, and what made it stand still for that player is not found. If this version
  does it to you, please <a href="https://github.com/EthanB100/SARecomp3DS/issues">report
  it</a>.</li>

  <li>In one of our own tests the opening film stopped for good. We have closed two
  ways in which a film can stop like that, but we do not know whether it was one of
  them. If a film stands still for you all the same, hold POWER until the console
  is off and start the game again.</li>

  <li>On the title screen in 3D the logo''s shadow does not fit the logo: it looks
  flat, or much deeper than the logo.</li>

  <li>The others are in the <a href="https://github.com/EthanB100/SARecomp3DS#status">README</a>.</li>

  </ul>

  <h2 dir="auto">New here? How to install</h2>

  <ul dir="auto">

  <li>First put your disc''s files (about 1.2 GB) and a sound file on the SD card:
  the README has <a href="https://github.com/EthanB100/SARecomp3DS#what-you-need">what
  you need</a> and <a href="https://github.com/EthanB100/SARecomp3DS#install">every
  step</a>.</li>

  <li>With Universal-Updater: with the console online, search for "Sonic Adventure
  3DS" there and install <code class="notranslate">sarecomp3ds.cia</code>. A new version
  can take an hour or two to show up.</li>

  <li>With a QR code: with the console online, open FBI, choose Remote Install, then
  Scan QR Code, and scan this code.</li>

  <li>Or download <code class="notranslate">sarecomp3ds.cia</code> below, copy it
  to the SD card and install it with FBI.</li>

  </ul>

  <p dir="auto"><a target="_blank" rel="noopener noreferrer nofollow" href="https://raw.githubusercontent.com/EthanB100/SARecomp3DS/2e361b4980bae1fe5b9b22a7fc76c0f8a68dd8fc/docs/install-qr.png"><img
  src="https://raw.githubusercontent.com/EthanB100/SARecomp3DS/2e361b4980bae1fe5b9b22a7fc76c0f8a68dd8fc/docs/install-qr.png"
  alt="QR code that installs sarecomp3ds.cia, version 0.5.1" style="max-width: 100%;"></a></p>

  <p dir="auto">To go back to <a href="https://github.com/EthanB100/SARecomp3DS/releases/tag/v0.5.0">0.5.0</a>,
  install it over this version: it uses the same save.</p>

  <h2 dir="auto">The file</h2>

  <p dir="auto"><code class="notranslate">sarecomp3ds.cia</code>, 38,481,344 bytes<br>

  SHA-256 <code class="notranslate">3781ed71f1e36d682d5d5e379f5b0daccc5fe7f0768ed571a79ba9ea9d55d363</code></p>

  <p dir="auto">Licences of the parts made by others: <a href="https://github.com/EthanB100/SARecomp3DS/blob/v0.5.1/THIRD_PARTY_NOTICES.md">THIRD_PARTY_NOTICES.md</a></p>

  <p dir="auto">This is an unofficial homebrew project, not affiliated with SEGA or
  Nintendo.</p>'
updated: '2026-12-27T02:25:57Z'
version: v0.5.1
version_title: Sonic Adventure 3DS v0.5.1
---
