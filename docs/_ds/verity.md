---
author: Bailey Lissington
avatar: https://avatars.githubusercontent.com/u/54869395?v=4
categories:
- save-tool
color: '#b14b33'
color_bg: '#803625'
created: '2026-10-31T05:46:15Z'
description: Legality-aware Pokémon Gen 4/5 save editor (DPPt, HGSS, BW, B2W2) for
  the browser and DS homebrew. PKHeX-compatible legality checks, Rust core.
download_page: https://github.com/llamington/verity/releases
downloads:
  verity.nds:
    size: 3258368
    size_str: 3 MiB
    url: https://github.com/llamington/verity/releases/download/v0.1.0/verity.nds
github: llamington/verity
icon: https://raw.githubusercontent.com/llamington/verity/main/assets/logo/mark-512.png
image: https://raw.githubusercontent.com/llamington/verity/main/assets/logo/mark-512.png
image_length: 2650
layout: app
license: gpl-3.0
license_name: GNU General Public License v3.0
llm_generation: 'yes'
qr:
  verity.nds: https://db.universal-team.net/assets/images/qr/verity-nds.png
recent_releases: 0
release_is_git: false
source: https://github.com/llamington/verity
stars: 1
systems:
- DS
title: verity
update_notes: '<p dir="auto">The first release of Verity: a legality-aware save editor
  for Pokémon Diamond, Pearl, Platinum, HeartGold, SoulSilver, Black, White, Black
  2 and White 2. It checks every Pokémon against the rules PKHeX uses and refuses
  edits that would make one illegal.</p>

  <p dir="auto">Verity runs in two places:</p>

  <ul dir="auto">

  <li><strong>In your browser</strong> at <a href="https://verity.llamington.workers.dev"
  rel="nofollow">https://verity.llamington.workers.dev</a>. There''s nothing to install,
  it works offline once loaded, and your save never leaves your device.</li>

  <li><strong>On the DS itself</strong>, as homebrew. That''s this download.</li>

  </ul>

  <h2 dir="auto">Features</h2>

  <ul dir="auto">

  <li><strong>Legality checks:</strong> origin, moves, IVs and PID, met data and ribbons,
  with the reason a check failed.</li>

  <li><strong>An editor that stays legal:</strong> levels, moves, IVs/EVs, items,
  met data, nicknames and ribbons, with a live legality preview.</li>

  <li><strong>Add legal Pokémon:</strong> wild encounters (Synchronize, Cute Charm,
  Poké Radar) and Gen 4 eggs, generated the way the games do.</li>

  <li><strong>Mystery Gifts:</strong> deliver Wonder Cards and event gifts as the
  games do.</li>

  <li><strong>Bag, Memory Link and keys.</strong></li>

  </ul>

  <h2 dir="auto">Installing on the DS</h2>

  <ol dir="auto">

  <li>Download <code class="notranslate">verity.nds</code> below and copy it to your
  SD card.</li>

  <li>Open it from TWiLight Menu++ or a flashcart, or load it in melonDS.</li>

  <li>Pick a save from the card. On first boot Verity builds its fonts and sprites
  from a Gen 4 or 5 game on the card, so no Nintendo assets ship with it.</li>

  </ol>

  <p dir="auto">Playing from a cartridge? Copy the save to the SD card with GodMode9i
  (DSi) or Checkpoint (3DS) first, and restore it with the same tool afterwards.</p>

  <h2 dir="auto">Your saves</h2>

  <p dir="auto">Verity checks every write by reading it back and keeps your last three
  versions beside the save (<code class="notranslate">.bak1</code> to <code class="notranslate">.bak3</code>).
  Still, <strong>keep your own copy of the original</strong> before editing.</p>

  <p dir="auto">Tested on a DSi XL and in melonDS. If something goes wrong, please
  <a href="https://github.com/llamington/verity/issues/new/choose">open an issue</a>
  with your game, its language and how you ran Verity.</p>'
updated: '2026-11-14T00:35:24Z'
version: v0.1.0
version_title: v0.1.0
---
Verity is a save editor for the Gen 4 and 5 Pokémon games (DPPt, HGSS, BW, B2W2) that checks legality as you edit.

You need a Gen 4 or 5 game on your SD card: Verity loads its fonts and sprites from it, so nothing from Nintendo is included in the download.

Features:
- Legality checks ported from PKHeX, run on the DS itself
- Won't let an edit make a Pokémon illegal
- Generate legal wild encounters and Gen 4 eggs
- Receive event gifts from the deliveryman
- Edit the bag
- BW to B2W2 Memory Link

It edits saves on the SD card directly and keeps your previous three saves as .bak1 to .bak3.

There's also a browser version at https://verity.llamington.workers.dev