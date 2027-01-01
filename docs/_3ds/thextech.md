---
author: TheXTech Developers
autogen_scripts: true
avatar: https://avatars.githubusercontent.com/u/160427994?v=4
categories:
- game
color: '#5f6dc0'
color_bg: '#3f4880'
created: '2020-02-12T20:02:49Z'
description: The full port of the SMBX engine from VB6 into C++ and SDL2, FreeImage
  and MixerX
download_filter: 3ds
download_page: https://github.com/TheXTech/TheXTech/releases
downloads:
  thextech-3ds-assets-aod-v1.7.4.3.zip:
    size: 60789396
    size_str: 57 MiB
    url: https://github.com/TheXTech/TheXTech/releases/download/v1.7.4.3/thextech-3ds-assets-aod-v1.7.4.3.zip
  thextech-3ds-assets-smbx13-v1.7.4.3.zip:
    size: 44728315
    size_str: 42 MiB
    url: https://github.com/TheXTech/TheXTech/releases/download/v1.7.4.3/thextech-3ds-assets-smbx13-v1.7.4.3.zip
  thextech-3ds-v1.7.4.3.zip:
    size: 4246857
    size_str: 4 MiB
    url: https://github.com/TheXTech/TheXTech/releases/download/v1.7.4.3/thextech-3ds-v1.7.4.3.zip
github: TheXTech/TheXTech
icon: https://raw.githubusercontent.com/TheXTech/TheXTech/main/resources/icon/thextech_48.png
image: https://raw.githubusercontent.com/TheXTech/TheXTech/main/resources/wiiu/wuhb-splash.png
image_length: 121515
layout: app
license: gpl-3.0
license_name: GNU General Public License v3.0
llm_generation: 'no'
nightly:
  downloads:
    thextech-3ds-main.zip:
      url: https://builds.wohlsoft.ru/3ds/thextech-3ds-main.zip
recent_releases: 0
release_is_git: false
screenshots:
- description: Editor
  url: https://db.universal-team.net/assets/images/screenshots/thextech/editor.png
- description: Loading
  url: https://db.universal-team.net/assets/images/screenshots/thextech/loading.png
- description: Smbx menu
  url: https://db.universal-team.net/assets/images/screenshots/thextech/smbx-menu.png
- description: Smbx title
  url: https://db.universal-team.net/assets/images/screenshots/thextech/smbx-title.png
source: https://github.com/TheXTech/TheXTech
stars: 437
systems:
- 3DS
title: TheXTech
update_notes: '<p dir="auto">This release fixes several bugs reported and encounted
  after two previous releases (1.7.4.1 and 1.7.4.2 hotfix), but the biggest improvement
  of this update is a significant improvement of the 3DS performance: there was an
  issue that led to slowdowns and hangs when saving the game. And now, this problem
  has finally been solved, and playing on 3DS is really enjoyable!</p>

  <h1 dir="auto">Full changelog for 1.7.4.3</h1>

  <details><summary>Details</summary>

  <h2 dir="auto">New features:</h2>

  <h3 dir="auto">Behaviour changes</h3>

  <ul dir="auto">

  <li>Adjusted the condition for drawing the climb animation when "fix-climb-bgo-speed-adding"
  is enabled and "enable-climb-bgo-layer-move" is disabled (Classic Mode) (<a class="user-mention
  notranslate" data-hovercard-type="user" data-hovercard-url="/users/ds-sloth/hovercard"
  data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/ds-sloth">@ds-sloth</a>)</li>

  <li>Compat change: compat flag "fix-climb-bgo-speed-adding" is now enabled in Classic
  Mode. This fixes "Murder Death Place Zone" by Raocow. (<a class="user-mention notranslate"
  data-hovercard-type="user" data-hovercard-url="/users/ds-sloth/hovercard" data-octo-click="hovercard-link-click"
  data-octo-dimensions="link_type:self" href="https://github.com/ds-sloth">@ds-sloth</a>,
  thanks to @BabyPinkSnail for the report)</li>

  </ul>

  <h2 dir="auto">Platforms support</h2>

  <ul dir="auto">

  <li>Added asynchronous game saving process to resolve the hanging problem on systems
  with slow file systems. (<a class="user-mention notranslate" data-hovercard-type="user"
  data-hovercard-url="/users/Wohlstand/hovercard" data-octo-click="hovercard-link-click"
  data-octo-dimensions="link_type:self" href="https://github.com/Wohlstand">@Wohlstand</a>)</li>

  </ul>

  <h2 dir="auto">TheXTech bugfixes</h2>

  <ul dir="auto">

  <li>Wii: disable smoothing filter on 480i TVs, improving image clarity (<a class="user-mention
  notranslate" data-hovercard-type="user" data-hovercard-url="/users/ds-sloth/hovercard"
  data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/ds-sloth">@ds-sloth</a>,
  thanks to <a class="user-mention notranslate" data-hovercard-type="user" data-hovercard-url="/users/mahougomi/hovercard"
  data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/mahougomi">@mahougomi</a>
  for the report)</li>

  <li>3DS: Fixed an inability to play custom world map music on 3DS in ROMFS-packed
  episodes due to double-slash in the path (<a class="user-mention notranslate" data-hovercard-type="user"
  data-hovercard-url="/users/Wohlstand/hovercard" data-octo-click="hovercard-link-click"
  data-octo-dimensions="link_type:self" href="https://github.com/Wohlstand">@Wohlstand</a>)</li>

  <li>Fix TheXTech 1.7.4.1 bug affecting TheXTech-exclusive content, where custom-height
  BGOs might disappear when partially offscreen (<a class="user-mention notranslate"
  data-hovercard-type="user" data-hovercard-url="/users/ds-sloth/hovercard" data-octo-click="hovercard-link-click"
  data-octo-dimensions="link_type:self" href="https://github.com/ds-sloth">@ds-sloth</a>,
  thanks to <a class="user-mention notranslate" data-hovercard-type="user" data-hovercard-url="/users/Adynargir/hovercard"
  data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/Adynargir">@Adynargir</a>
  for the report)</li>

  <li>Editor: fix inability to set path unlocks on world map levels without level
  files (<a class="user-mention notranslate" data-hovercard-type="user" data-hovercard-url="/users/ds-sloth/hovercard"
  data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/ds-sloth">@ds-sloth</a>,
  thanks to <a class="user-mention notranslate" data-hovercard-type="user" data-hovercard-url="/users/jolt/hovercard"
  data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/jolt">@jolt</a>
  for the report)</li>

  <li>Editor: fix inability to disable world''s intro level option, and the inability
  to unset the file of a world map level (<a class="user-mention notranslate" data-hovercard-type="user"
  data-hovercard-url="/users/ds-sloth/hovercard" data-octo-click="hovercard-link-click"
  data-octo-dimensions="link_type:self" href="https://github.com/ds-sloth">@ds-sloth</a>)</li>

  <li>Fix TheXTech 1.3.1 inaccuracy where a poison NPC disappeared instead of being
  spit out if a player got hurt while eating it on a pet mount. (<a class="user-mention
  notranslate" data-hovercard-type="user" data-hovercard-url="/users/ds-sloth/hovercard"
  data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/ds-sloth">@ds-sloth</a>,
  thanks to @Liebning for the report)</li>

  <li>Fix TheXTech 1.3.7 bug where the game could crash when a large number of earthquake
  blocks triggered at once (This affected Hazy Underground in SM64X). (<a class="user-mention
  notranslate" data-hovercard-type="user" data-hovercard-url="/users/ds-sloth/hovercard"
  data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/ds-sloth">@ds-sloth</a>,
  thanks to <a class="user-mention notranslate" data-hovercard-type="user" data-hovercard-url="/users/Agatha/hovercard"
  data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/Agatha">@Agatha</a>
  for the report)</li>

  <li>Editor: Fixed an unwanted cursor drift/jitter problem happen on iOS and on other
  platforms with special conditions. (<a class="user-mention notranslate" data-hovercard-type="user"
  data-hovercard-url="/users/ds-sloth/hovercard" data-octo-click="hovercard-link-click"
  data-octo-dimensions="link_type:self" href="https://github.com/ds-sloth">@ds-sloth</a>,
  <a class="user-mention notranslate" data-hovercard-type="user" data-hovercard-url="/users/Wohlstand/hovercard"
  data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/Wohlstand">@Wohlstand</a>)</li>

  </ul>

  <h2 dir="auto">New Vanilla bugfixes</h2>

  <ul dir="auto">

  <li>Fix SMBX 1.3 softlock caused by the player getting horizontally trapped between
  an NPC and a wall/other NPC, guarded by compat flag "fix-player-clip-wall-at-npc"
  (Modern/Classic Mode) (<a class="user-mention notranslate" data-hovercard-type="user"
  data-hovercard-url="/users/ds-sloth/hovercard" data-octo-click="hovercard-link-click"
  data-octo-dimensions="link_type:self" href="https://github.com/ds-sloth">@ds-sloth</a>)</li>

  <li>Fix vanilla peculiarity where Warp generator NPCs would hide themselves if they
  hid the generator in their activation event, guarded by compat flag "fix-warp-gen-self-hide"
  [Modern Mode]. (Note: TheXTech v1.3.6-1.3.7.1 incorrectly enabled this bugfix on
  all content.) (<a class="user-mention notranslate" data-hovercard-type="user" data-hovercard-url="/users/ds-sloth/hovercard"
  data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/ds-sloth">@ds-sloth</a>)</li>

  </ul>

  </details>

  <h1 dir="auto">Known issues</h1>

  <ul dir="auto">

  <li>Audio may be choppy on Old 3DS.</li>

  <li>Texture load stutter is present on Wii.</li>

  <li>The screen may slightly judder during section resizes on 3DS and Wii.</li>

  <li>On 3DS, background texture may start to flashing. (<a class="issue-link js-issue-link"
  data-error-text="Failed to load title" data-id="2501320790" data-permission-text="Title
  is private" data-url="https://github.com/TheXTech/TheXTech/issues/816" data-hovercard-type="issue"
  data-hovercard-url="/TheXTech/TheXTech/issues/816/hovercard" href="https://github.com/TheXTech/TheXTech/issues/816">#816</a>)
  (Possibly solved, the primary reason of this is an out of memory).</li>

  <li>On 3DS the crash happens on attempt to quit by the home menu. (<a class="issue-link
  js-issue-link" data-error-text="Failed to load title" data-id="2165417679" data-permission-text="Title
  is private" data-url="https://github.com/TheXTech/TheXTech/issues/738" data-hovercard-type="issue"
  data-hovercard-url="/TheXTech/TheXTech/issues/738/hovercard" href="https://github.com/TheXTech/TheXTech/issues/738">#738</a>)</li>

  <li>On Windows 10 when running OpenGL with some ~2006 Intel iGPU on laptop, game
  would crash (possibly fixed).</li>

  <li>On Windows XP SP0 that uses <strong>S3 Savage 4</strong> video card is impossible
  to dynamically switch video modes: the game just crashes (blame video drivers by
  theme selves as they were always very bad, according to <a href="https://www.kv.by/forum/forum1000000590.htm"
  rel="nofollow">random talk of people from the 2000s</a> (in Russian) ).</li>

  <li>On Linux/Wayland, Window icon can''t be changed while running game. (<a class="issue-link
  js-issue-link" data-error-text="Failed to load title" data-id="2973606814" data-permission-text="Title
  is private" data-url="https://github.com/TheXTech/TheXTech/issues/939" data-hovercard-type="issue"
  data-hovercard-url="/TheXTech/TheXTech/issues/939/hovercard" href="https://github.com/TheXTech/TheXTech/issues/939">#939</a>)</li>

  <li>On Linux/Wayland, Mouse cursor doesn''t gets unlocked from window on toggling
  windowed mode after fullscreen. (<a class="issue-link js-issue-link" data-error-text="Failed
  to load title" data-id="2965199291" data-permission-text="Title is private" data-url="https://github.com/TheXTech/TheXTech/issues/937"
  data-hovercard-type="issue" data-hovercard-url="/TheXTech/TheXTech/issues/937/hovercard"
  href="https://github.com/TheXTech/TheXTech/issues/937">#937</a>)</li>

  <li>Editor doesn''t supports large fonts (I.e. Chinese, Korean, etc). (<a class="issue-link
  js-issue-link" data-error-text="Failed to load title" data-id="2791602944" data-permission-text="Title
  is private" data-url="https://github.com/TheXTech/TheXTech/issues/884" data-hovercard-type="issue"
  data-hovercard-url="/TheXTech/TheXTech/issues/884/hovercard" href="https://github.com/TheXTech/TheXTech/issues/884">#884</a>)</li>

  <li>At Web version (Emscripten-built) the framerate may go incorrectly. (<a class="issue-link
  js-issue-link" data-error-text="Failed to load title" data-id="2628102912" data-permission-text="Title
  is private" data-url="https://github.com/TheXTech/TheXTech/issues/851" data-hovercard-type="issue"
  data-hovercard-url="/TheXTech/TheXTech/issues/851/hovercard" href="https://github.com/TheXTech/TheXTech/issues/851">#851</a>)</li>

  <li>On some hardware, randomly and rare, alpha-channel might me messed up when using
  OpenGL render backend. (<a class="issue-link js-issue-link" data-error-text="Failed
  to load title" data-id="2213103655" data-permission-text="Title is private" data-url="https://github.com/TheXTech/TheXTech/issues/743"
  data-hovercard-type="issue" data-hovercard-url="/TheXTech/TheXTech/issues/743/hovercard"
  href="https://github.com/TheXTech/TheXTech/issues/743">#743</a>)</li>

  <li>The LunaDLL''s timer gets overlapped with the medals tracker. (<a class="issue-link
  js-issue-link" data-error-text="Failed to load title" data-id="3890223500" data-permission-text="Title
  is private" data-url="https://github.com/TheXTech/TheXTech/issues/1102" data-hovercard-type="issue"
  data-hovercard-url="/TheXTech/TheXTech/issues/1102/hovercard" href="https://github.com/TheXTech/TheXTech/issues/1102">#1102</a>)</li>

  <li>On iOS devices (iPhone 6S and newer that has the Taptic Engine equipped), when
  the tactile vibration is activated while playing using touch screen, the device
  might start to infinitely buzz at any random moment. To escape this problem it''s
  need to switch from the game app to any other or to the main screen using home button
  or the home bar (depending on the device model) and wait when vibration will stop,
  and then, return to the game. (<a class="issue-link js-issue-link" data-error-text="Failed
  to load title" data-id="5703832487" data-permission-text="Title is private" data-url="https://github.com/TheXTech/TheXTech/issues/1189"
  data-hovercard-type="issue" data-hovercard-url="/TheXTech/TheXTech/issues/1189/hovercard"
  href="https://github.com/TheXTech/TheXTech/issues/1189">#1189</a>)</li>

  </ul>'
updated: '2026-12-13T18:24:35Z'
version: v1.7.4.3
version_title: 'TheXTech v1.7.4.3: Mostly a bug fix release, but with 3DS performance
  improvements!'
wiki: https://github.com/TheXTech/TheXTech/wiki
---
This is a direct continuation of the SMBX 1.3 engine. Originally it was written in VB6 for Windows, and later, it got ported/rewritten into C++ and became a cross-platform engine. It completely reproduces the old SMBX 1.3 engine (aside from its Editor), includes many of its logical bugs (critical bugs that lead the game to crash or freeze got fixed), and also adds a lot of new updates and features. The original SMBX assets are not included, but a compatible preservation asset packs are available from wohlsoft.ru.

### Installation instructions

<div class="alert alert-info">These installation instructions have been automatically generated based on Universal-Updater's installation scripts</div>
<details class="alert alert-secondary"><summary>[assets] Adventures of Demo</summary>
<ol>
<li>Download <code>thextech-adventure-of-demo-assets-full-3ds.zip</code></li>
<li>Extract <code>/thextech-adventure-of-demo-assets-full-3ds.romfs</code> from the zip to <code>/3ds/thextech/assets-aod.romfs</code> on your SD card</li>
</ol>
</details>

<details class="alert alert-secondary"><summary>thextech.3dsx</summary>
<ol>
<li>Download <code>thextech-3ds-v1.7.4.3.zip</code></li>
<li>Extract <code>/thextech-3ds/thextech.3dsx</code> from the zip to <code>/3ds/thextech.3dsx</code> on your SD card</li>
</ol>
</details>

<details class="alert alert-secondary"><summary>[git] thextech.3dsx</summary>
<ol>
<li>Download <code>thextech-3ds-main.zip</code></li>
<li>Extract <code>/thextech-3ds/thextech.3dsx</code> from the zip to <code>/3ds/thextech.3dsx</code> on your SD card</li>
</ol>
</details>

