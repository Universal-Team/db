---
author: 2b-zipper, cooolgamer, Rep, LumaTeam
avatar: https://avatars.githubusercontent.com/u/119087427?v=4
categories:
- utility
color: '#56a659'
color_bg: '#428044'
created: '2024-11-24T02:02:43Z'
description: Luma3DS fork with experimental features!
download_page: https://github.com/2b-zipper/Nexus3DS/releases
github: 2b-zipper/Nexus3DS
icon: https://github.com/2b-zipper/Nexus3DS/raw/master/img/logo_icon.png
image: https://github.com/2b-zipper/Nexus3DS/raw/master/img/logo_1.png
image_length: 102768
layout: app
license: gpl-3.0
license_name: GNU General Public License v3.0
llm_generation: minor
preinstall_message: 'This is a fork of Luma3DS. Using alternate forks of Luma3DS can
  cause system instability and other unexpected issues.


  If you experience any issues please reinstall the normal "Luma3DS" before anything
  else.'
prerelease:
  download_page: https://github.com/2b-zipper/Nexus3DS/releases/tag/0.4.1
  downloads:
    boot.3nr:
      size: 164087
      size_str: 160 KiB
      url: https://github.com/2b-zipper/Nexus3DS/releases/download/0.4.1/boot.3nr
    boot.firm:
      size: 336896
      size_str: 329 KiB
      url: https://github.com/2b-zipper/Nexus3DS/releases/download/0.4.1/boot.firm
  update_notes: '<h1 dir="auto">What''s new?</h1>

    <ul dir="auto">

    <li>Added support to load the new Sysplugins <code class="notranslate">.3nx</code>
    file format. This new system allows external code to attach directly onto Loader
    and Rosalina, extending the features of Nexus3DS.</li>

    <li>Place any amount of <code class="notranslate">.3nx</code> files in <code class="notranslate">/luma/plugins/</code>
    to dynamically load these. ''<strong>Load external FIRMs and modules</strong>''
    must be enabled for Sysplugins to take effect.<br>Check out the <a href="https://github.com/Blurro/3NX-Plugin-DevKit">3NX
    Documentation and Development Kit here</a></li>

    <li><code class="notranslate">boot.firm</code> now comes with a pair file <code
    class="notranslate">boot.3nr</code>, this allows Sysplugins to repair themselves
    against the current Nexus3DS build.<br><strong>This <code class="notranslate">.3nr</code>
    file can be ignored if you do not intend to use Sysplugins.</strong></li>

    </ul>

    <h3 dir="auto">Place both <code class="notranslate">boot.firm</code> and <code
    class="notranslate">boot.3nr</code> on your SD root, or download from Universal
    Updater!</h3>'
  update_notes_md: '# What''s new?


    - Added support to load the new Sysplugins `.3nx` file format. This new system
    allows external code to attach directly onto Loader and Rosalina, extending the
    features of Nexus3DS.

    - Place any amount of `.3nx` files in `/luma/plugins/` to dynamically load these.
    ''**Load external FIRMs and modules**'' must be enabled for Sysplugins to take
    effect.<br>Check out the [3NX Documentation and Development Kit here](https://github.com/Blurro/3NX-Plugin-DevKit)

    - `boot.firm` now comes with a pair file `boot.3nr`, this allows Sysplugins to
    repair themselves against the current Nexus3DS build.<br>**This `.3nr` file can
    be ignored if you do not intend to use Sysplugins.**


    ### Place both `boot.firm` and `boot.3nr` on your SD root, or download from Universal
    Updater!'
  updated: '2026-09-07T18:35:33Z'
  version: 0.4.1
  version_title: Nexus3DS v0.4.1
recent_releases: 0
screenshots:
- description: Config menu
  url: https://db.universal-team.net/assets/images/screenshots/nexus3ds/config-menu.png
- description: Rosalina menu
  url: https://db.universal-team.net/assets/images/screenshots/nexus3ds/rosalina-menu.png
source: https://github.com/2b-zipper/Nexus3DS
stars: 102
systems:
- 3DS
title: Nexus3DS
update_notes: '<h1 dir="auto">What''s new?</h1>

  <ul dir="auto">

  <li>Added support to load the new Sysplugins <code class="notranslate">.3nx</code>
  file format. This new system allows external code to attach directly onto Loader
  and Rosalina, extending the features of Nexus3DS.</li>

  <li>Place any amount of <code class="notranslate">.3nx</code> files in <code class="notranslate">/luma/plugins/</code>
  to dynamically load these. ''<strong>Load external FIRMs and modules</strong>''
  must be enabled for Sysplugins to take effect.<br>Check out the <a href="https://github.com/Blurro/3NX-Plugin-DevKit">3NX
  Documentation and Development Kit here</a></li>

  <li><code class="notranslate">boot.firm</code> now comes with a pair file <code
  class="notranslate">boot.3nr</code>, this allows Sysplugins to repair themselves
  against the current Nexus3DS build.<br><strong>This <code class="notranslate">.3nr</code>
  file can be ignored if you do not intend to use Sysplugins.</strong></li>

  </ul>

  <h3 dir="auto">Place both <code class="notranslate">boot.firm</code> and <code class="notranslate">boot.3nr</code>
  on your SD root, or download from Universal Updater!</h3>'
updated: '2026-09-07T18:35:33Z'
version: 0.4.1
version_title: Nexus3DS v0.4.1
website: https://discord.gg/StUs5bsw2S
---
Please refer to the README on the github repo for more info: https://github.com/2b-zipper/Nexus3DS/blob/dev/README.md

### Installation instructions

<div class="alert alert-info">These installation instructions have been automatically generated based on Universal-Updater's installation scripts</div>
<details class="alert alert-secondary"><summary>[latest] boot.firm + boot.3nr</summary>
<ol>
<li>Download <code>boot.firm</code> to <code>/boot.firm</code> on your SD card</li>
<li>Download <code>boot.3nr</code> to <code>/boot.3nr</code> on your SD card</li>
</ol>
</details>

