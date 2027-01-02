---
author: Togetoge
avatar: https://avatars.githubusercontent.com/u/18244518?v=4
categories:
- game
color: '#ce753b'
color_bg: '#804825'
created: '2017-10-09T10:22:35Z'
description: Play taiko charts (TJA, etc.) on 3DS.
download_page: https://github.com/togetg/TJAPlayer_for_3DS_2/releases
downloads:
  TJAPlayer_for_3DS_2.3dsx:
    size: 3407396
    size_str: 3 MiB
    url: https://github.com/togetg/TJAPlayer_for_3DS_2/releases/download/v2.0.3/TJAPlayer_for_3DS_2.3dsx
  TJAPlayer_for_3DS_2.cia:
    size: 3613632
    size_str: 3 MiB
    url: https://github.com/togetg/TJAPlayer_for_3DS_2/releases/download/v2.0.3/TJAPlayer_for_3DS_2.cia
github: togetg/TJAPlayer_for_3DS_2
icon: https://raw.githubusercontent.com/togetg/TJAPlayer_for_3DS_2/master/resource/icon.png
image: https://raw.githubusercontent.com/togetg/TJAPlayer_for_3DS_2/master/docs/images/logo.png
image_length: 81926
layout: app
license: All Rights Reserved
llm_generation: 'yes'
qr:
  TJAPlayer_for_3DS_2.cia: https://db.universal-team.net/assets/images/qr/tjaplayer_for_3ds_2-cia.png
recent_releases: 4
release_is_git: false
source: https://github.com/togetg/TJAPlayer_for_3DS_2
stars: 46
systems:
- 3DS
title: TJAPlayer for 3DS 2
unique_ids:
- '0x876C0'
update_notes: '<details>

  <summary>v2.0.3 TJAPlayer for 3DS 2</summary>

  <h2 dir="auto">新機能</h2>

  <ul dir="auto">

  <li>譜面エディタを追加</li>

  <li>ギミック譜面用に、太鼓さん次郎、太鼓さん次郎2の互換モードを追加</li>

  <li>リプレイ機能を追加</li>

  </ul>

  <h2 dir="auto">譜面ファイル</h2>

  <ul dir="auto">

  <li>エンドレス（COURSE:EndlessDan）に対応</li>

  <li>でんでん音符に対応</li>

  <li>ダミー音符（#DUMMYSTART / #DUMMYEND）に対応</li>

  <li>BGIMG に対応</li>

  </ul>

  <h2 dir="auto">効果音</h2>

  <ul dir="auto">

  <li>コンボボイスに対応</li>

  <li>#SECTION の効果音に対応</li>

  </ul>

  </details>

  <p dir="auto"><a target="_blank" rel="noopener noreferrer nofollow" href="https://raw.githubusercontent.com/togetg/TJAPlayer_for_3DS_2/master/docs/images/qr_cia.png"><img
  src="https://raw.githubusercontent.com/togetg/TJAPlayer_for_3DS_2/master/docs/images/qr_cia.png"
  alt="CIA 版の QR コード" width="180" style="max-width: 100%;"></a></p>'
updated: '2027-01-01T08:27:53Z'
version: v2.0.3
version_title: v2.0.3 TJAPlayer for 3DS 2
---
# Screenshots

| Song select | Gameplay | Results |
| :---: | :---: | :---: |
| <img src="docs/images/select.png" width="260"> | <img src="docs/images/play.png" width="260"> | <img src="docs/images/result.png" width="260"> |

| Dan-i Dojo | Taiko Tower | Practice mode |
| :---: | :---: | :---: |
| <img src="docs/images/dan.png" width="260"> | <img src="docs/images/tower.png" width="260"> | <img src="docs/images/practice.png" width="260"> |
# Adding Charts

1. Create a folder named `tjafiles` in the root of the SD card.
2. Create a folder for each song and put the TJA file and the audio file in it. Folders can be nested as deeply as you like.

```
SD card
└ tjafiles
   └ Song name
      ├ Song name.tja
      └ Song name.ogg
```

- Supported audio formats are Ogg Vorbis, MP3, WAV, AIFF and FLAC.
- The first launch takes a while because the songs have to be read, but songs are added to the list as they are found and you can play while loading continues. From the second launch on, the list appears right away.
- Added or changed songs are picked up automatically at launch.

For further details, please refer to the README.md on GitHub.
https://github.com/togetg/TJAPlayer_for_3DS_2