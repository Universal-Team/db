---
author: Max Bolhar
avatar: https://avatars.githubusercontent.com/u/38209425?v=4
categories:
- utility
color: '#4479d1'
color_bg: '#294a80'
created: '2026-10-24T07:17:06Z'
description: Додає в друзі всіх учасників спільної бази кодів друзів (Pretendo).
download_filter: ^FriendAutoAddTool-.*\.cia$
download_page: https://github.com/BolgarMaxym97/friend-auto-add-tool-3ds/releases
downloads:
  FriendAutoAddTool-1.0.2.cia:
    size: 3224512
    size_str: 3 MiB
    url: https://github.com/BolgarMaxym97/friend-auto-add-tool-3ds/releases/download/v1.0.2/FriendAutoAddTool-1.0.2.cia
github: BolgarMaxym97/friend-auto-add-tool-3ds
icon: https://raw.githubusercontent.com/BolgarMaxym97/friend-auto-add-tool-3ds/main/app/art/icon.png
image: https://raw.githubusercontent.com/BolgarMaxym97/friend-auto-add-tool-3ds/main/app/art/icon.png
image_length: 2122
layout: app
llm_generation: 'yes'
preinstall_message: 'Потрібна Pretendo Network через Nimbus

  (сервери Nintendo Network для 3DS вимкнені).


  Після встановлення відкрийте застосунок,

  натисніть "Оновити базу", потім "Додати друзів".'
qr:
  FriendAutoAddTool-1.0.2.cia: https://db.universal-team.net/assets/images/qr/friendautoaddtool-1-0-2-cia.png
screenshots:
- description: Adding friends
  url: https://db.universal-team.net/assets/images/screenshots/friend-auto-add-tool/adding-friends.png
- description: Console check
  url: https://db.universal-team.net/assets/images/screenshots/friend-auto-add-tool/console-check.png
- description: Main screen
  url: https://db.universal-team.net/assets/images/screenshots/friend-auto-add-tool/main-screen.png
- description: Summary
  url: https://db.universal-team.net/assets/images/screenshots/friend-auto-add-tool/summary.png
source: https://github.com/BolgarMaxym97/friend-auto-add-tool-3ds
stars: 2
systems:
- 3DS
title: Friend Auto Add Tool
unique_ids:
- '0xFE040'
update_notes: '<p dir="auto">Встановіть <code class="notranslate">FriendAutoAddTool-1.0.2.cia</code>
  через FBI поверх попередньої версії.</p>

  <p dir="auto"><strong>Коли сервіс друзів Pretendo недоступний</strong></p>

  <ul dir="auto">

  <li>Якщо увійти в сервіс друзів не вдалося, застосунок одразу зупиняє додавання
  й пояснює причину: «Сервіс друзів Pretendo зараз недоступний (0x…). Спробуйте пізніше»,
  а не перебирає коди з 15-секундними спробами входу й порадою перевірити Wi-Fi.</li>

  <li>Для <code class="notranslate">0xC960C501</code> (меню HOME — <code class="notranslate">002-0122</code>)
  підказка — оновити Nimbus до 2.2.0.</li>

  <li>Якщо вхід пропав посеред додавання і повторно увійти не вийшло, додавання теж
  зупиняється одразу.</li>

  <li>Підказка на екрані «Перевірка» пояснює, що без входу коди не додаються.</li>

  </ul>

  <p dir="auto">У README — скріншоти екранів.</p>

  <p dir="auto">SHA-256: <code class="notranslate">c734f086348d18108782cfa547278d5c901b078b0b97a4aa53ac42fabbd39796</code></p>'
updated: '2026-10-24T12:31:02Z'
version: v1.0.2
version_title: Friend Auto Add Tool v1.0.2
website: https://github.com/BolgarMaxym97/friend-auto-add-tool-3ds
---
Застосунок завантажує спільну базу кодів друзів спільноти n3ds_ua (t.me/n3ds_ua) і додає в друзі всіх, кого ще немає у списку. Двоє людей запускають його, кожен має код іншого в базі - і вони стають друзями.

Якщо людина ще не додала ваш код, запис лишається заявкою ("тимчасово зареєстрований" у Списку друзів); щойно вона додасть вас, ви станете друзями. Коли місць менше, ніж кодів, першими йдуть новіші. Є журнал по кожному коду і видалення друзів (лише з бази або всіх).

Потрібна Luma3DS, Pretendo Network через Nimbus, обліковий запис друзів на консолі і Wi-Fi. Перший екран перевіряє все це і підказує, чого бракує.