---
author: tinaut1986
avatar: https://avatars.githubusercontent.com/u/2151921?v=4
categories:
- game-port
color: '#40565d'
color_bg: '#40565d'
created: '2026-08-16T20:07:59Z'
description: 'Native 3DS port of Metroid: Zero Mission from the decompilation: 60
  fps, stereoscopic 3D, widescreen and a touch bottom screen'
download_filter: ^mzm-3ds-v[0-9.]+\.cia$
download_page: https://github.com/tinaut1986/mzm/releases
downloads:
  mzm-3ds-v0.9.3.cia:
    size: 3699648
    size_str: 3 MiB
    url: https://github.com/tinaut1986/mzm/releases/download/v0.9.3/mzm-3ds-v0.9.3.cia
github: tinaut1986/mzm
icon: https://raw.githubusercontent.com/tinaut1986/mzm/main/platform/3ds/assets/icon-48.png
image: https://raw.githubusercontent.com/tinaut1986/mzm/main/platform/3ds/assets/banner.png
image_length: 62197
layout: app
license: gpl-3.0
license_name: GNU General Public License v3.0
llm_generation: 'yes'
preinstall_message: 'Requires a legally obtained Metroid: Zero Mission GBA ROM (EUR,
  USA or JAP) in sdmc:/3ds/Metroid Zero Mission 3DS/.'
qr:
  mzm-3ds-v0.9.3.cia: https://db.universal-team.net/assets/images/qr/mzm-3ds-v0-9-3-cia.png
recent_releases: 1
release_is_git: false
screenshots:
- description: Bottom map
  url: https://db.universal-team.net/assets/images/screenshots/metroid-zero-mission-3ds/bottom-map.png
- description: Bottom status
  url: https://db.universal-team.net/assets/images/screenshots/metroid-zero-mission-3ds/bottom-status.png
- description: Title wide
  url: https://db.universal-team.net/assets/images/screenshots/metroid-zero-mission-3ds/title-wide.png
- description: Top gameplay bezel
  url: https://db.universal-team.net/assets/images/screenshots/metroid-zero-mission-3ds/top-gameplay-bezel.png
- description: Top gameplay wide
  url: https://db.universal-team.net/assets/images/screenshots/metroid-zero-mission-3ds/top-gameplay-wide.png
source: https://github.com/tinaut1986/mzm
stars: 76
systems:
- 3DS
title: Metroid Zero Mission 3DS
unique_ids:
- '0x1986'
update_notes: '

  <h2 dir="auto">What''s new</h2>

  <ul dir="auto">

  <li>Web guide, on 3DS, PS Vita and Wii U (new on Wii U and not yet tried on a real
  one). Turn on OPTIONS &gt; WEB GUIDE and open the address it shows in a browser
  on the same Wi-Fi: a live map with Samus, the rooms, items, bosses, your percentage
  and the equipment you have or still need, and where it is.</li>

  <li>Wii U: save states, in the third tab of the GamePad. New, and so far only tried
  in an emulator: keep a copy of your save.</li>

  <li>Wii U: fixed the wrong colours of the game on the TV (reds shown as green or
  pink), there since v0.9.0. If they still look wrong on your console, please report
  it.</li>

  <li>Wii U: RetroAchievements, in the fourth tab of the GamePad: sign in with the
  console''s keyboard, see the list, and get the unlock notice on the TV or the GamePad.
  New, and so far only tried in an emulator.</li>

  <li>Wii U: OPTIONS &gt; CONTROLS now works: button mapping, the right stick as C-stick,
  automatic bomb jump and automatic space jump. X, Y, ZL and ZR have actions too.</li>

  <li>3DS: in OPTIONS &gt; CONTROLS, the list of actions closes after choosing one,
  and CANCEL works.</li>

  <li>Save state messages follow the language of the second screen.</li>

  <li>Fixed save states made during the Ridley fight, or in a close-up scene, that
  could fail after an update. Ridley states made before this version may still fail.</li>

  <li>The battery is shown in percent, with an animation while it charges.</li>

  <li>PS Vita: RetroAchievements that depend on story events could never unlock. Fixed.</li>

  <li>3DS: fixed RetroAchievements failing when a download was cut half way.</li>

  <li>3DS: closing the game right after saving could crash, or lose that save. Fixed.</li>

  </ul>


  <h2 dir="auto">Downloads</h2>

  <h3 dir="auto">3DS</h3>

  <p dir="auto"><a target="_blank" rel="noopener noreferrer" href="https://github.com/tinaut1986/mzm/releases/download/v0.9.3/QR-v0.9.3.png"><img
  src="https://github.com/tinaut1986/mzm/releases/download/v0.9.3/QR-v0.9.3.png" alt="QR
  code for the v0.9.3 CIA" style="max-width: 100%;"></a></p>

  <ul dir="auto">

  <li><a href="https://github.com/tinaut1986/mzm/releases/download/v0.9.3/mzm-3ds-v0.9.3.cia">mzm-3ds-v0.9.3.cia</a></li>

  </ul>

  <p dir="auto">Install the CIA. No <code class="notranslate">.3dsx</code> is published:
  a 3dsx cannot<br>

  declare its own memory budget, so it inherits whatever the<br>

  Homebrew Launcher host has left -- not enough for the 8MB<br>

  ROM buffer plus the GPU buffers this port reserves. The CIA<br>

  asks for 64MB of its own (see cia/mzm3ds.rsf).</p>

  <h3 dir="auto">Wii U</h3>

  <ul dir="auto">

  <li><a href="https://github.com/tinaut1986/mzm/releases/download/v0.9.3/mzm-wiiu-v0.9.3.wuhb">mzm-wiiu-v0.9.3.wuhb</a></li>

  </ul>

  <p dir="auto">Copy it to <code class="notranslate">sd:/wiiu/apps/mzm/mzm-wiiu.wuhb</code>
  (Aroma), next to the ROM<br>

  (<code class="notranslate">mzm_eu.gba</code>, <code class="notranslate">mzm_us.gba</code>,
  <code class="notranslate">mzm_jp.gba</code> or <code class="notranslate">mzm.gba</code>).
  Later versions update themselves from the game.</p>

  <h3 dir="auto">PS Vita</h3>

  <ul dir="auto">

  <li><a href="https://github.com/tinaut1986/mzm/releases/download/v0.9.3/mzm-vita-v0.9.3.vpk">mzm-vita-v0.9.3.vpk</a></li>

  </ul>

  <p dir="auto">Install the VPK with VitaShell and put the ROM in <code class="notranslate">ux0:data/mzm/</code><br>

  (<code class="notranslate">mzm_eu.gba</code>, <code class="notranslate">mzm_us.gba</code>,
  <code class="notranslate">mzm_jp.gba</code> or <code class="notranslate">mzm.gba</code>).
  Later versions download from the game; with HENkaku''s<br>

  "Enable unsafe homebrew" on they install themselves, otherwise install<br>

  <code class="notranslate">ux0:data/mzm/update/mzm-vita.vpk</code> with VitaShell.</p>

  <h2 dir="auto">Changelog</h2>

  <ul dir="auto">

  <li>Wii U: RetroAchievements (<a class="commit-link" data-hovercard-type="commit"
  data-hovercard-url="https://github.com/tinaut1986/mzm/commit/0d68f88612f0048b89535337a313e6cd0ddc9c56/hovercard"
  href="https://github.com/tinaut1986/mzm/commit/0d68f88612f0048b89535337a313e6cd0ddc9c56"><tt>0d68f88</tt></a>)</li>

  <li>Wii U: fix the game''s colours on the TV (<a class="commit-link" data-hovercard-type="commit"
  data-hovercard-url="https://github.com/tinaut1986/mzm/commit/c5c52caee8f1f57fc69d1eb3d3321791d27fd8dd/hovercard"
  href="https://github.com/tinaut1986/mzm/commit/c5c52caee8f1f57fc69d1eb3d3321791d27fd8dd"><tt>c5c52ca</tt></a>)</li>

  <li>Release notes for v0.9.3 (<a class="commit-link" data-hovercard-type="commit"
  data-hovercard-url="https://github.com/tinaut1986/mzm/commit/19ae02e4cfc20b065495b5c6224ce4d9801bbd81/hovercard"
  href="https://github.com/tinaut1986/mzm/commit/19ae02e4cfc20b065495b5c6224ce4d9801bbd81"><tt>19ae02e</tt></a>)</li>

  <li>Web guide: lifts marked in their shaft in the real rooms, Crateria''s to Brinstar
  in its room (<a class="commit-link" data-hovercard-type="commit" data-hovercard-url="https://github.com/tinaut1986/mzm/commit/78809f9ffb7654a13ad4732d4d94ebc1410ab280/hovercard"
  href="https://github.com/tinaut1986/mzm/commit/78809f9ffb7654a13ad4732d4d94ebc1410ab280"><tt>78809f9</tt></a>)</li>

  <li>Web guide: the game''s own icons, without a box behind, and Samus''s ship in
  its place (<a class="commit-link" data-hovercard-type="commit" data-hovercard-url="https://github.com/tinaut1986/mzm/commit/41e61f306be9ecaf1ba91a3fa4a9f4d23f0c1295/hovercard"
  href="https://github.com/tinaut1986/mzm/commit/41e61f306be9ecaf1ba91a3fa4a9f4d23f0c1295"><tt>41e61f3</tt></a>)</li>

  <li>Web guide: a tab for the equipment, had and missing, that leads to each piece
  on the map (<a class="commit-link" data-hovercard-type="commit" data-hovercard-url="https://github.com/tinaut1986/mzm/commit/7ce6d77ff9eae66d2ccea1ea52389f937aa0f1a3/hovercard"
  href="https://github.com/tinaut1986/mzm/commit/7ce6d77ff9eae66d2ccea1ea52389f937aa0f1a3"><tt>7ce6d77</tt></a>)</li>

  <li>3DS: finish the save and the web guide before closing (<a class="commit-link"
  data-hovercard-type="commit" data-hovercard-url="https://github.com/tinaut1986/mzm/commit/6f19fa7dc282cea640c55b019a0937d02f118191/hovercard"
  href="https://github.com/tinaut1986/mzm/commit/6f19fa7dc282cea640c55b019a0937d02f118191"><tt>6f19fa7</tt></a>)</li>

  <li>Web guide on the PS Vita and the Wii U (<a class="commit-link" data-hovercard-type="commit"
  data-hovercard-url="https://github.com/tinaut1986/mzm/commit/dfc015fd99ecafe0bb2d8dfdcdbc8edd4f57fa42/hovercard"
  href="https://github.com/tinaut1986/mzm/commit/dfc015fd99ecafe0bb2d8dfdcdbc8edd4f57fa42"><tt>dfc015f</tt></a>)</li>

  <li>Docs: the web guide in the notes of v0.9.3 (<a class="commit-link" data-hovercard-type="commit"
  data-hovercard-url="https://github.com/tinaut1986/mzm/commit/8baeac4dabfd7ba0aa442489797db89163b2500b/hovercard"
  href="https://github.com/tinaut1986/mzm/commit/8baeac4dabfd7ba0aa442489797db89163b2500b"><tt>8baeac4</tt></a>)</li>

  <li>PS Vita: a replay no longer hangs on the RetroAchievements lock (<a class="commit-link"
  data-hovercard-type="commit" data-hovercard-url="https://github.com/tinaut1986/mzm/commit/8bb737099b31a43c475d11bd5c2d584bddfd4430/hovercard"
  href="https://github.com/tinaut1986/mzm/commit/8bb737099b31a43c475d11bd5c2d584bddfd4430"><tt>8bb7370</tt></a>)</li>

  <li>Release notes for v0.9.3 (draft) (<a class="commit-link" data-hovercard-type="commit"
  data-hovercard-url="https://github.com/tinaut1986/mzm/commit/6d114ab2ada516752d2e93fc3b4c23c3176daf27/hovercard"
  href="https://github.com/tinaut1986/mzm/commit/6d114ab2ada516752d2e93fc3b4c23c3176daf27"><tt>6d114ab</tt></a>)</li>

  <li>Wii U: OPTIONS &gt; CONTROLS reaches the game (<a class="commit-link" data-hovercard-type="commit"
  data-hovercard-url="https://github.com/tinaut1986/mzm/commit/ac5e27887830a5f9b012b32b89a950056d5b700d/hovercard"
  href="https://github.com/tinaut1986/mzm/commit/ac5e27887830a5f9b012b32b89a950056d5b700d"><tt>ac5e278</tt></a>)</li>

  <li>CONTROLS: the action picker closes on the 3DS, and opens on Cemu (<a class="commit-link"
  data-hovercard-type="commit" data-hovercard-url="https://github.com/tinaut1986/mzm/commit/b42d9e8012fbaea35fa52cbc6c172686b53bb4d4/hovercard"
  href="https://github.com/tinaut1986/mzm/commit/b42d9e8012fbaea35fa52cbc6c172686b53bb4d4"><tt>b42d9e8</tt></a>)</li>

  <li>Save states: relocate gSubSpriteData2 (<a class="commit-link" data-hovercard-type="commit"
  data-hovercard-url="https://github.com/tinaut1986/mzm/commit/064b86464a5d48073c42c96b8d70422c730a4baf/hovercard"
  href="https://github.com/tinaut1986/mzm/commit/064b86464a5d48073c42c96b8d70422c730a4baf"><tt>064b864</tt></a>)</li>

  <li>Wii U: save states (<a class="issue-link js-issue-link" data-error-text="Failed
  to load title" data-id="6903981029" data-permission-text="Title is private" data-url="https://github.com/tinaut1986/mzm/issues/43"
  data-hovercard-type="issue" data-hovercard-url="/tinaut1986/mzm/issues/43/hovercard"
  href="https://github.com/tinaut1986/mzm/issues/43">#43</a>) (<a class="commit-link"
  data-hovercard-type="commit" data-hovercard-url="https://github.com/tinaut1986/mzm/commit/e3a4e57ec62fc0a0a4e0aab3c36b1781c60f75e5/hovercard"
  href="https://github.com/tinaut1986/mzm/commit/e3a4e57ec62fc0a0a4e0aab3c36b1781c60f75e5"><tt>e3a4e57</tt></a>)</li>

  <li>Save states: relocate gSubSpriteData2, read the game modes at their size (<a
  class="commit-link" data-hovercard-type="commit" data-hovercard-url="https://github.com/tinaut1986/mzm/commit/1c13264c55d63611a30967521e7bf8456bf6b009/hovercard"
  href="https://github.com/tinaut1986/mzm/commit/1c13264c55d63611a30967521e7bf8456bf6b009"><tt>1c13264</tt></a>)</li>

  <li>fix: save state messages follow the interface''s language (<a class="issue-link
  js-issue-link" data-error-text="Failed to load title" data-id="7424714521" data-permission-text="Title
  is private" data-url="https://github.com/tinaut1986/mzm/issues/45" data-hovercard-type="issue"
  data-hovercard-url="/tinaut1986/mzm/issues/45/hovercard" href="https://github.com/tinaut1986/mzm/issues/45">#45</a>)
  (<a class="commit-link" data-hovercard-type="commit" data-hovercard-url="https://github.com/tinaut1986/mzm/commit/c0d89c4ac3cbc554172c311b8d7ed6c92a6320cc/hovercard"
  href="https://github.com/tinaut1986/mzm/commit/c0d89c4ac3cbc554172c311b8d7ed6c92a6320cc"><tt>c0d89c4</tt></a>)</li>

  <li>Docs: the cost of loading rooms, the in game cutscene in save states (<a class="commit-link"
  data-hovercard-type="commit" data-hovercard-url="https://github.com/tinaut1986/mzm/commit/3577bd7182aa2910fab84aa83cc069ccb36ed71a/hovercard"
  href="https://github.com/tinaut1986/mzm/commit/3577bd7182aa2910fab84aa83cc069ccb36ed71a"><tt>3577bd7</tt></a>)</li>

  <li>Save states: the in game cutscene''s function is not the saved address (<a class="commit-link"
  data-hovercard-type="commit" data-hovercard-url="https://github.com/tinaut1986/mzm/commit/66ab83bc4eec8ae33205dc5738d5a89cb3e38f4e/hovercard"
  href="https://github.com/tinaut1986/mzm/commit/66ab83bc4eec8ae33205dc5738d5a89cb3e38f4e"><tt>66ab83b</tt></a>)</li>

  <li>Web guide: the icons follow the zoom (<a class="commit-link" data-hovercard-type="commit"
  data-hovercard-url="https://github.com/tinaut1986/mzm/commit/64e8960a97d972255bd0c2faa31bc7bd88de6882/hovercard"
  href="https://github.com/tinaut1986/mzm/commit/64e8960a97d972255bd0c2faa31bc7bd88de6882"><tt>64e8960</tt></a>)</li>

  <li>Web guide: the real rooms, drawn with the ROM''s graphics (<a class="commit-link"
  data-hovercard-type="commit" data-hovercard-url="https://github.com/tinaut1986/mzm/commit/a074f600c8dfdad7ebc5f31963a64b05a5ddf7ad/hovercard"
  href="https://github.com/tinaut1986/mzm/commit/a074f600c8dfdad7ebc5f31963a64b05a5ddf7ad"><tt>a074f60</tt></a>)</li>

  <li>Web guide button: no accent, the capital is not in the font (<a class="commit-link"
  data-hovercard-type="commit" data-hovercard-url="https://github.com/tinaut1986/mzm/commit/d0f1f4fe243d6b641c5930eb2cc064c245eef621/hovercard"
  href="https://github.com/tinaut1986/mzm/commit/d0f1f4fe243d6b641c5930eb2cc064c245eef621"><tt>d0f1f4f</tt></a>)</li>

  <li>Web guide: keep the spoiler option before a game is loaded; measured cost (<a
  class="commit-link" data-hovercard-type="commit" data-hovercard-url="https://github.com/tinaut1986/mzm/commit/2b11642b8bf6525783024125d2d607fa89416c70/hovercard"
  href="https://github.com/tinaut1986/mzm/commit/2b11642b8bf6525783024125d2d607fa89416c70"><tt>2b11642</tt></a>)</li>

  <li>docs: how the web guide works (<a class="commit-link" data-hovercard-type="commit"
  data-hovercard-url="https://github.com/tinaut1986/mzm/commit/7ebd4a28a38a0d4e9371d1cd4f0f323de15059a2/hovercard"
  href="https://github.com/tinaut1986/mzm/commit/7ebd4a28a38a0d4e9371d1cd4f0f323de15059a2"><tt>7ebd4a2</tt></a>)</li>

  <li>Web guide: a live map of the game in a browser of the local network (<a class="commit-link"
  data-hovercard-type="commit" data-hovercard-url="https://github.com/tinaut1986/mzm/commit/f89630dd9e5d8331254173bb2b01b7944119bfba/hovercard"
  href="https://github.com/tinaut1986/mzm/commit/f89630dd9e5d8331254173bb2b01b7944119bfba"><tt>f89630d</tt></a>)</li>

  <li>feat(3ds): RetroAchievements answers are downloaded compressed (<a class="commit-link"
  data-hovercard-type="commit" data-hovercard-url="https://github.com/tinaut1986/mzm/commit/cdf2358bab68685c8d51beb81814d815feb23637/hovercard"
  href="https://github.com/tinaut1986/mzm/commit/cdf2358bab68685c8d51beb81814d815feb23637"><tt>cdf2358</tt></a>)</li>

  <li>Author credit: Tinaut1986 in the publisher and at the foot of OPTIONS (<a class="commit-link"
  data-hovercard-type="commit" data-hovercard-url="https://github.com/tinaut1986/mzm/commit/d78e0b1aeccac3bbf408fb5bb699f37825f41c7d/hovercard"
  href="https://github.com/tinaut1986/mzm/commit/d78e0b1aeccac3bbf408fb5bb699f37825f41c7d"><tt>d78e0b1</tt></a>)</li>

  <li>Bottom screen: the battery in percent, with energy gathering while it charges
  (<a class="commit-link" data-hovercard-type="commit" data-hovercard-url="https://github.com/tinaut1986/mzm/commit/76f4cf39a35f0be4309d4e79acdb5c5885980178/hovercard"
  href="https://github.com/tinaut1986/mzm/commit/76f4cf39a35f0be4309d4e79acdb5c5885980178"><tt>76f4cf3</tt></a>)</li>

  <li>fix(3ds): a RetroAchievements download cut half way is a failed transfer (<a
  class="commit-link" data-hovercard-type="commit" data-hovercard-url="https://github.com/tinaut1986/mzm/commit/0e249ed0c2d963a4416f8ced0807587a1a92d3aa/hovercard"
  href="https://github.com/tinaut1986/mzm/commit/0e249ed0c2d963a4416f8ced0807587a1a92d3aa"><tt>0e249ed</tt></a>)</li>

  </ul>

  <p dir="auto"><strong>Full Changelog</strong>: <a class="commit-link" href="https://github.com/tinaut1986/mzm/compare/v0.9.2...v0.9.3"><tt>v0.9.2...v0.9.3</tt></a></p>'
updated: '2027-01-01T19:59:14Z'
version: v0.9.3
version_title: Release v0.9.3 (3DS + Wii U + PS Vita)
---
