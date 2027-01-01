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
    size: 8806288
    size_str: 8 MiB
    url: https://github.com/LiamTrader43/3ds-Achievements/releases/download/v2.10.0/3ds-achievements.zip
  SHA256SUMS.txt:
    size: 87
    size_str: 87 Bytes
    url: https://github.com/LiamTrader43/3ds-Achievements/releases/download/v2.10.0/SHA256SUMS.txt
github: LiamTrader43/3ds-Achievements
icon: https://raw.githubusercontent.com/LiamTrader43/3ds-Achievements/main/app/cia/icon.png
image: https://raw.githubusercontent.com/LiamTrader43/3ds-Achievements/main/assets/banner.png
image_length: 18068
layout: app
license: gpl-3.0
license_name: GNU General Public License v3.0
llm_generation: 'yes'
recent_releases: 3
release_is_git: false
source: https://github.com/LiamTrader43/3ds-Achievements
stars: 76
systems:
- 3DS
title: 3DS Achievements
unique_ids:
- '0xAC410'
update_notes: '<p dir="auto">This update adds a <strong>Check for updates</strong>
  button to the settings, and lets an achievement''s whole parts list scroll, in the
  app and in games.</p>

  <h2 dir="auto">New</h2>

  <h3 dir="auto">Check for updates</h3>

  <p dir="auto"><strong>Check for updates</strong> is the last line of the settings
  (X). Press <strong>A</strong> and the app asks GitHub for a new version of the app,
  new or updated achievements, and new things in the store:</p>

  <ul dir="auto">

  <li><strong>Nothing new:</strong> it says you''re up to date.</li>

  <li><strong>Something new:</strong> it offers it, the same way as when the app opens.</li>

  <li><strong>GitHub can''t be reached:</strong> it says why, and <strong>A</strong>
  tries again.</li>

  </ul>

  <p dir="auto">The line itself shows what the last check found: <strong>Up to date</strong>,
  <strong>2.x.x is out</strong>, <strong>Available</strong> or <strong>Couldn''t check</strong>.
  You can press <strong>B</strong> while it checks, and the check keeps going.</p>

  <h3 dir="auto">Every part of an achievement</h3>

  <p dir="auto">Some achievements are done in parts, like Sticker Star''s 35 Secret
  Doors. An achievement''s full view used to show only the parts that fit on the screen,
  then "and N more". Now every part is there:</p>

  <ul dir="auto">

  <li><strong>L and R</strong> (or <strong>Left</strong> and <strong>Right</strong>)
  page through them, and a drag with the stylus scrolls them.</li>

  <li>The heading says which ones are shown, like "1-10 of 35".</li>

  <li><strong>R More parts</strong> in the corner shows the next page. On the last
  page it says <strong>R First parts</strong> and goes back to the start.</li>

  </ul>

  <p dir="auto">The list that opens in games with <strong>R + A + Left</strong> does
  the same. Open an achievement there and page through its parts with <strong>L</strong>
  and <strong>R</strong>.</p>

  <h2 dir="auto">Fixes</h2>

  <ul dir="auto">

  <li><strong>A button pressed just as an update popup came up acted on the popup.</strong>
  For example, pressing <strong>A</strong> to open a game could start an app update
  you hadn''t seen. Now the popup waits for your next press.</li>

  <li><strong>In games, an achievement with more than 25 parts</strong> counted only
  its first 25 in "N of M done".</li>

  </ul>

  <h2 dir="auto">Themes</h2>

  <p dir="auto">Every theme pages through parts lists, including the store''s DS,
  GameCube, Star Chart and Sticker Star themes. Their store update is already out.
  With app versions older than 2.10.0 they keep showing the first parts and "and N
  more".</p>

  <h3 dir="auto">For theme makers</h3>

  <p dir="auto">Theme API 15 adds <code class="notranslate">Ui_PartsView</code>, which
  lays out an achievement''s parts in one or two columns at the page the player chose.
  Themes built for older versions still load. See <a href="https://github.com/LiamTrader43/3ds-Achievements/blob/main/docs/creating-themes.md">Creating
  themes</a>.</p>

  <h2 dir="auto">Updating from 2.0.2 or newer</h2>

  <p dir="auto">Open the app with Wi-Fi on. It offers version 2.10.0. Press <strong>A</strong>
  and it installs the new app and the new tracker, then restarts. Your unlocks and
  purchases are kept.</p>

  <p dir="auto">If it says the tracker updates when you restart your 3DS, restart
  it to get the new parts list in games.</p>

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
  the app with Wi-Fi on and press <strong>A</strong> when it offers 2.10.0.</p>

  <p dir="auto"><strong>1.3.0 or older:</strong> follow the three steps above, skipping
  step 2 if you use the Homebrew Launcher version.</p>

  <h2 dir="auto">New installs</h2>

  <p dir="auto">Follow the <a href="https://github.com/LiamTrader43/3ds-Achievements#installation">installation
  steps in the README</a>.</p>'
updated: '2026-12-31T03:58:55Z'
version: v2.10.0
version_title: 3DS Achievements v2.10.0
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

