---
author: EthanB100
avatar: https://avatars.githubusercontent.com/u/191284015?v=4
categories:
- game-port
color: '#9995ae'
color_bg: '#706d80'
created: '2026-11-22T22:12:12Z'
description: Sonic Adventure (Dreamcast) recompilation project for the New 3DS
download_page: https://github.com/EthanB100/SARecomp3DS/releases
downloads:
  sarecomp3ds.cia:
    size: 38567360
    size_str: 36 MiB
    url: https://github.com/EthanB100/SARecomp3DS/releases/download/v0.5.2/sarecomp3ds.cia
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
recent_releases: 3
release_is_git: false
source: https://github.com/EthanB100/SARecomp3DS
stars: 28
systems:
- 3DS
title: Sonic Adventure 3DS
unique_ids:
- '0xFF35E'
update_notes: '<p dir="auto">You need your own Sonic Adventure disc (the European
  release) and a New 3DS, or a New 2DS XL (we have not tried one), with custom firmware.</p>

  <p dir="auto">The game is faster, most of all when you play as Tails. The 3D is
  deeper. And two settings are On now that were Off before: please read "What changes
  by itself".</p>

  <p dir="auto"><strong>Coming from 0.5.1 or 0.5.0?</strong> Choose Update now when
  the game offers it, or install the new file over your game. Your save stays, and
  so do your other settings.</p>

  <p dir="auto"><strong>Coming from 0.2.0?</strong> Install <code class="notranslate">sarecomp3ds.cia</code>
  from the bottom of this page over the game you have, with FBI or Universal-Updater.
  If yours is the separate "Sonic Adventure 3D", the README says <a href="https://github.com/EthanB100/SARecomp3DS#updating">what
  to do</a>.</p>

  <h2 dir="auto">Faster</h2>

  <p dir="auto">Measured on a New 3DS XL with test versions of 0.5.1 and 0.5.2, one
  play each, with the 3D slider down and Keep game speed Off. Full speed is 30 pictures
  a second.</p>

  <markdown-accessiblity-table><table role="table">

  <thead>

  <tr>

  <th></th>

  <th>Pictures a second, 0.5.1</th>

  <th>0.5.2</th>

  <th>Time at full speed, 0.5.1</th>

  <th>0.5.2</th>

  </tr>

  </thead>

  <tbody>

  <tr>

  <td>Chaos 4 as Tails</td>

  <td>25.4</td>

  <td>29.4</td>

  <td>4%</td>

  <td>76%</td>

  </tr>

  <tr>

  <td>Sky Deck 3 as Sonic</td>

  <td>28.5</td>

  <td>29.2</td>

  <td>66%</td>

  <td>82%</td>

  </tr>

  </tbody>

  </table></markdown-accessiblity-table>

  <p dir="auto">We also let the console play one recording with and without the new
  speed-ups. With them, one picture takes about a fifth less work in Chaos 4 and Windy
  Valley 3 as Tails, a tenth less in Chaos 4 and Sky Deck 3 as Sonic, 5% less in Hot
  Shelter 3 as Gamma and 3% less in Twinkle Park 2 as Amy. Holding Tails'' spin attack
  and charging Sonic''s Light Speed Dash slow the game down less than before.</p>

  <p dir="auto">It is still not at full speed everywhere. Hot Shelter 3 as Gamma,
  for example, is not.</p>

  <h2 dir="auto">What changes by itself</h2>

  <p dir="auto">To change a setting, hold SELECT and choose Settings.</p>

  <ul dir="auto">

  <li><strong>Keep game speed is On.</strong> Where the console cannot keep up, the
  game now skips single pictures, and slows down less or not at all. In 0.5.1 this
  setting went down to 20 pictures a second at once; now it skips only as many as
  it needs. In Sky Deck 3 that was 28.6 pictures a second instead of 29.2. The motion
  can be a little less even. It works only while you play, and not in 50 Hz, Sky Chase,
  Twinkle Circuit, the Chao gardens or the Chao races. To turn it off: Settings &gt;
  Game &gt; Keep game speed.</li>

  <li><strong>Reset rings at bosses is On.</strong> You start a boss with 0 rings,
  and those you brought are gone. You keep them in Trial, at the three robots that
  Gamma fights inside a stage, and in the fights between two characters. In the original
  game you keep your rings at every boss but Perfect Chaos: to have it that way, turn
  off Settings &gt; Game &gt; Reset rings at bosses.</li>

  <li><strong>The switch "Stronger 3D" is gone, because the 3D is always that deep
  now:</strong> 1.4 times as deep as 0.5.1 without the switch. Sky Chase stays flat.
  If it strains your eyes, lower the 3D slider. A little above the middle it is as
  deep as the most was before.</li>

  <li><strong>Of the game''s menus only the character select is still in 3D.</strong>
  The title screen and the other pages are flat now: in our test the title was hard
  on the eyes.</li>

  </ul>

  <p dir="auto">If you had turned one of the first two settings on and off again in
  0.5.1, turn it off once more: 0.5.1 did not note the difference.</p>

  <h2 dir="auto">New in the Warp menu</h2>

  <ul dir="auto">

  <li><strong>The parts of Sonic''s Casinopolis have names:</strong> Main hall, Sonic
  pinball table, Nights pinball table and Sewers.</li>

  <li><strong>Ice Cap 3 as Sonic begins in the cave,</strong> and you run to the snowboard
  yourself.</li>

  <li><strong>Twinkle Park as Amy has a third section:</strong> the castle after the
  hall of mirrors.</li>

  </ul>

  <h2 dir="auto">Fixed</h2>

  <ul dir="auto">

  <li><strong>The progress bar begins and ends with your character''s own part of
  the stage.</strong> Before, it was wrong for Amy in Twinkle Park and Hot Shelter
  1, for Gamma in Emerald Coast, Final Egg and Hot Shelter, and for Sonic in Final
  Egg 1 and 2. In some places it still stands still for a while and then jumps.</li>

  <li><strong>The credits can be read in 3D.</strong> With the 3D slider up, their
  text was cut off at the left and jumped now and then. They are flat now.</li>

  <li><strong>The frame rate on the bottom screen</strong> could show 0.0 for one
  second, once in many hours of play. The game itself was not slower then.</li>

  </ul>

  <h2 dir="auto">What we have tried</h2>

  <p dir="auto">We played this version on a New 3DS XL for about ten minutes: with
  the 3D slider up the menus and the character select, Sonic''s story in the Mystic
  Ruins and Station Square with five saves, the start of Ice Cap 3 as Sonic, and the
  fight with Chaos 4 as Tails, partly in 3D. A test version before it was played for
  about ten minutes, in the fight with Chaos 4 as Tails, Sky Deck 3 as Sonic and Twinkle
  Park 3 as Amy.</p>

  <p dir="auto">Some things we have only checked on the PC, for example that you keep
  your rings in Trial, and the progress bar in Final Egg, Hot Shelter 1 and Emerald
  Coast.</p>

  <p dir="auto"><a href="https://github.com/EthanB100/SARecomp3DS/blob/v0.5.2/CHANGELOG.md">CHANGELOG.md</a>
  has the details, and says which numbers are measured and which are worked out on
  the PC.</p>

  <h2 dir="auto">Known issues</h2>

  <ul dir="auto">

  <li>A player of an earlier version reported that the last fight, Perfect Chaos,
  now and then stood still for a few seconds at a time. In our own fights it never
  did, and what made it stand still for that player is not found. If this version
  does it to you, please <a href="https://github.com/EthanB100/SARecomp3DS/issues">report
  it</a>.</li>

  <li>In one of our own tests of 0.5.1 the opening film stopped for good. We have
  closed two ways in which a film can stop like that, but we do not know whether it
  was one of them. If a film stands still for you all the same, hold POWER until the
  console is off and start the game again.</li>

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

  <p dir="auto"><a target="_blank" rel="noopener noreferrer nofollow" href="https://raw.githubusercontent.com/EthanB100/SARecomp3DS/496bec08a2d918515cabe08b1795fdaba8d81ee9/docs/install-qr.png"><img
  src="https://raw.githubusercontent.com/EthanB100/SARecomp3DS/496bec08a2d918515cabe08b1795fdaba8d81ee9/docs/install-qr.png"
  alt="QR code that installs sarecomp3ds.cia, version 0.5.2" style="max-width: 100%;"></a></p>

  <p dir="auto">To go back to <a href="https://github.com/EthanB100/SARecomp3DS/releases/tag/v0.5.1">0.5.1</a>,
  install it over this version: it uses the same save.</p>

  <h2 dir="auto">The file</h2>

  <p dir="auto"><code class="notranslate">sarecomp3ds.cia</code>, 38,567,360 bytes<br>

  SHA-256 <code class="notranslate">345af6429fe95944ffffefc4fcde51d76438247b564aa39fe05e11e0f232ffd3</code></p>

  <p dir="auto">Licences of the parts made by others: <a href="https://github.com/EthanB100/SARecomp3DS/blob/v0.5.2/THIRD_PARTY_NOTICES.md">THIRD_PARTY_NOTICES.md</a></p>

  <p dir="auto">This is an unofficial homebrew project, not affiliated with SEGA or
  Nintendo.</p>'
updated: '2026-12-28T16:32:59Z'
version: v0.5.2
version_title: Sonic Adventure 3DS v0.5.2
---
