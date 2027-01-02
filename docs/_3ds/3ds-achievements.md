---
author: LiamTrader
autogen_scripts: false
avatar: https://avatars.githubusercontent.com/u/146754564?v=4
categories:
- utility
color: '#c8a34e'
color_bg: '#806832'
created: '2026-10-20T20:31:01Z'
description: Unlock achievements on real 3DS hardware
download_page: https://github.com/LiamTrader43/3ds-Achievements/releases
downloads:
  3ds-achievements.zip:
    size: 8824551
    size_str: 8 MiB
    url: https://github.com/LiamTrader43/3ds-Achievements/releases/download/v2.10.1/3ds-achievements.zip
  SHA256SUMS.txt:
    size: 87
    size_str: 87 Bytes
    url: https://github.com/LiamTrader43/3ds-Achievements/releases/download/v2.10.1/SHA256SUMS.txt
github: LiamTrader43/3ds-Achievements
icon: https://raw.githubusercontent.com/LiamTrader43/3ds-Achievements/main/app/cia/icon.png
image: https://raw.githubusercontent.com/LiamTrader43/3ds-Achievements/main/assets/banner.png
image_length: 18068
layout: app
license: gpl-3.0
license_name: GNU General Public License v3.0
llm_generation: 'yes'
recent_releases: 4
release_is_git: false
source: https://github.com/LiamTrader43/3ds-Achievements
stars: 77
systems:
- 3DS
title: 3DS Achievements
unique_ids:
- '0xAC410'
update_notes: '<p dir="auto">This update makes downloads much faster and lets them
  get through a patchy Wi-Fi connection. It also fixes Mario Kart 7''s Clean Sweep,
  which could never unlock.</p>

  <h2 dir="auto">Faster downloads</h2>

  <p dir="auto">Downloading games, store items and app updates is much faster, most
  of all on an Old 3DS:</p>

  <ul dir="auto">

  <li><strong>One connection for everything.</strong> The app used to open a new secure
  connection for every single file, which cost an Old 3DS a second or more each time.
  Now it opens one and keeps it.</li>

  <li><strong>Saving alongside downloading.</strong> Files are saved to the SD card
  while the next ones download. Creating a game''s folder can take the SD card about
  a second, and that no longer holds up the download.</li>

  <li><strong>Less drawing.</strong> The progress popup only redraws when a file is
  done, so the download gets the 3DS''s time.</li>

  <li><strong>Full speed on a New 3DS</strong> in the Homebrew Launcher version too.
  Until now only the HOME Menu version used the New 3DS''s faster mode.</li>

  </ul>

  <p dir="auto">On an Old 3DS, all the current games and store items took about 110
  seconds to download before, and now take about 40. The check for updates takes less
  than half the time.</p>

  <h2 dir="auto">Downloads that don''t give up</h2>

  <ul dir="auto">

  <li><strong>A file that fails is tried again</strong>, up to 4 times, on a fresh
  connection.</li>

  <li><strong>A file that still can''t be had is skipped</strong>, and the rest keep
  coming. The next time you open the app, it fetches only what''s missing.</li>

  <li><strong>An app update that breaks off carries on</strong> from where it stopped,
  instead of starting over.</li>

  <li>While it downloads, the app keeps the Wi-Fi on the internet connection, so StreetPass
  and SpotPass wait until it''s done.</li>

  </ul>

  <p dir="auto">If something goes wrong, <code class="notranslate">/achievements/update.log</code>
  now says where each download''s time went and which tries failed.</p>

  <h2 dir="auto">Achievement fixes</h2>

  <ul dir="auto">

  <li><strong>Mario Kart 7, Clean Sweep</strong> never unlocked, because the game
  adds your cup points later than the achievement looked for them. It now counts your
  wins: four 1st places in one 150cc or Mirror cup.</li>

  <li><strong>Paper Mario: Sticker Star, the No Hit achievements</strong> could unlock
  when you switched save files. Thanks to ArcticPenguin17 for the fix.</li>

  </ul>

  <p dir="auto">These come as a game update in older versions of the app too.</p>

  <h2 dir="auto">Updating from 2.0.2 or newer</h2>

  <p dir="auto">Open the app with Wi-Fi on. It offers version 2.10.1. Press <strong>A</strong>
  and it installs the new app, then restarts. Your unlocks and purchases are kept.
  The tracker hasn''t changed, so there''s no need to restart your 3DS.</p>

  <h2 dir="auto">Updating from 2.0.1 or older</h2>

  <p dir="auto"><strong>HOME Menu version (CIA):</strong> the app''s own updater in
  these versions can''t install a CIA, so update by hand:</p>

  <ol dir="auto">

  <li>Download <code class="notranslate">3ds-achievements.zip</code> below, extract
  it, and copy everything inside to the root of your SD card, merging with the folders
  already there. Your unlocks are kept.</li>

  <li>Install <code class="notranslate">cias/achievements.cia</code> with FBI.</li>

  <li>Restart your 3DS so the new tracker is used.</li>

  </ol>

  <p dir="auto"><strong>Homebrew Launcher version, from 1.4.0 or newer:</strong> open
  the app with Wi-Fi on and press <strong>A</strong> when it offers 2.10.1.</p>

  <p dir="auto"><strong>1.3.0 or older:</strong> follow the three steps above, skipping
  step 2 if you use the Homebrew Launcher version.</p>

  <h2 dir="auto">New installs</h2>

  <p dir="auto">Follow the <a href="https://github.com/LiamTrader43/3ds-Achievements#installation">installation
  steps in the README</a>.</p>'
updated: '2027-01-01T23:52:38Z'
version: v2.10.1
version_title: 3DS Achievements v2.10.1
---
A background module for Luma3DS that adds achievements on real 3DS hardware. Unlocks are saved to your SD card, with a banner on the bottom screen and a gold notification light. The app lists every game and achievement, and R + A + Left shows your achievements in-game.

New achievement sets are pulled from the GitHub and added to the app over WI-FI.

**Setup:** hold SELECT while turning on your 3DS and enable "Enable loading external FIRMs and modules" in Luma's configuration. Then open 3DS Achievements once after each boot to start the tracker.

This doesn't run in emulators. It's an unofficial fan project, not affiliated with Nintendo or RetroAchievements.

### Installation instructions

<div class="alert alert-info">These installation instructions have been automatically generated based on Universal-Updater's installation scripts</div>
<details class="alert alert-secondary"><summary>3DS-Achievements.cia</summary>
<ol>
<li>Download <code>3ds-achievements.zip</code></li>
<li>Extract <code>/luma/sysmodules/0004013000AC4102.cxi</code> from the zip to <code>/luma/sysmodules/0004013000AC4102.cxi</code> on your SD card</li>
<li>Extract the contents of <code>/achievements/</code> from the zip to <code>/achievements/</code> on your SD card</li>
<li>Extract the contents of <code>/licenses/</code> from the zip to <code>/achievements/licenses/</code> on your SD card</li>
<li>Extract <code>/cias/achievements.cia</code> from the zip to <code>/cias/3ds-achievements.cia</code> on your SD card</li>
<li>Insert your SD card back into your 3DS and turn it on</li>
<li>Install and delete <code>/cias/3ds-achievements.cia</code> using FBI or GodMode9</li>
</ol>
</details>

<details class="alert alert-secondary"><summary>3DS-Achievements.3dsx</summary>
<ol>
<li>Download <code>3ds-achievements.zip</code></li>
<li>Extract <code>/luma/sysmodules/0004013000AC4102.cxi</code> from the zip to <code>/luma/sysmodules/0004013000AC4102.cxi</code> on your SD card</li>
<li>Extract the contents of <code>/achievements/</code> from the zip to <code>/achievements/</code> on your SD card</li>
<li>Extract the contents of <code>/licenses/</code> from the zip to <code>/achievements/licenses/</code> on your SD card</li>
<li>Extract <code>/3ds/achievements-viewer.3dsx</code> from the zip to <code>/3ds/3ds-achievements.3dsx</code> on your SD card</li>
</ol>
</details>

