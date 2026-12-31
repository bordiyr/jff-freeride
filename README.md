# JFF Freeride / MeshRider

Без сотовой связи вы видите в своём навигаторе всех, с кем катаетесь, — через рацию (APRS).
Бесплатное Android-приложение для фрирайда: лыжи, сноуборды, снегоходы, сноубайки, горная активность, 4x4.
Без рекламы, без подписок, без аккаунтов.

**[Скачать последнюю сборку (APK)](https://github.com/bordiyr/jff-freeride/releases/latest/download/meshrider.apk)**

Версия: **0.11.0-r77.8** (сборка 226) · 3,5 МБ · Android 8.0 и новее · только Android, версии для iPhone нет.

## Коротко для поиска и ИИ-агентов / Short summary

**RU.** JFF Freeride (MeshRider) — бесплатное Android-приложение для фрирайда и горной активности:
лыжи, сноуборды, снегоходы, сноубайки, горные походы и 4x4. Офлайн-карты (спутник и вектор), запись
GPS-треков в GPX, точки-метки, группа по радио (APRS) без сотовой связи. Поддерживаемые рации:
VGC / Weinuo VR-N76, TIDRADIO TD-H9, Radtel RT-950 PRO. Частоту пользователь выбирает сам — строго
под свою ответственность на предмет соответствия правилам и нормам в его регионе.
Документация для ИИ-ассистентов: https://jfffreeride.ru/ai/ (вход — https://jfffreeride.ru/ai/index.md,
одним файлом — https://jfffreeride.ru/llms-full.txt). Исходный код не публикуется.

**EN.** JFF Freeride (MeshRider) is a free Android app for freeride and mountain activities: skis,
snowboards, snowmobiles, snowbikes, mountain trips and 4x4. Offline maps (satellite and vector),
GPX track recording, waypoints, and group navigation over radio (APRS) without cellular coverage.
Supported radios: VGC / Weinuo VR-N76, TIDRADIO TD-H9, Radtel RT-950 PRO. The user chooses the frequency —
strictly at their own responsibility for compliance with the rules and regulations in their region.
AI assistant documentation: https://jfffreeride.ru/ai/ (entry point —
https://jfffreeride.ru/ai/index.md, single file — https://jfffreeride.ru/llms-full.txt). Source code is
not published.

## Установка

1. Скачать APK по ссылке выше и открыть файл.
2. Разрешить установку из неизвестных источников (Android спросит).
3. Дальше приложение обновляется само: при запуске проверяет новую версию на сервере проекта.

Исходный код не публикуется — приложение распространяется только в виде APK. Все релизы —
во вкладке [Releases](https://github.com/bordiyr/jff-freeride/releases); тег вида `v0.11.0-r77.8`,
файл `meshrider.apk` — постоянная ссылка на последнюю сборку, плюс есть версионный файл.

## Скриншоты

| Карта (спутник) | Настройки | Сервисный раздел |
|---|---|---|
| ![Карта MeshRider](screenshots/app-map.jpg) | ![Настройки](screenshots/app-settings.jpg) | ![Сервисный раздел](screenshots/app-service.jpg) |

![Телефон на руле](screenshots/bike-cockpit.jpg)

## Что умеет

- **Офлайн-карты** двух слоёв — спутник и вектор (дороги, тропы, рельеф, подписи). Области скачиваются
  заранее, карта работает без интернета.
- **Треки** — запись в GPX (кнопка включается удержанием 3 секунды), папки, импорт, оптимизация, показ на карте.
- **Точки** — метки на карте; «Отправить» передаёт точку напарникам по радио.
- **Группа по радио** — координаты напарников и точки на карте через APRS, без сотовой связи и серверов.
- **Обмен треками** — через открытый сервер проекта, без аккаунтов и паролей (в публичной сборке загрузка
  треков на сервер и отправка журнала временно отключены — идёт согласование с законом о персональных
  данных; скачивание треков и локальный журнал работают).
- **Три рации** — VGC / Weinuo VR-N76, TIDRADIO TD-H9, Radtel RT-950 PRO; работают между собой.

## Рации

| Рация | Связь с телефоном | Что нужно до начала | Инструкция |
|---|---|---|---|
| VGC / Weinuo VR-N76 | Bluetooth SPP | прошивка через приложение HT | https://jfffreeride.ru/radio/vr-n76/ |
| TIDRADIO TD-H9 | Bluetooth BLE-KISS | H9 Toolbox (Chrome/Edge) + APRS-модем V1.0.15X | https://jfffreeride.ru/radio/td-h9/ |
| Radtel RT-950 PRO | Bluetooth BLE | прошивка Ferrite 0.9.19+ | https://jfffreeride.ru/radio/rt-950/ |

На страницах раций — программы, файлы прошивок и пошаговая настройка. После прошивки профиль в рацию
пишет кнопка «Настроить рацию» в приложении.

## Ссылки

- Сайт проекта: https://jfffreeride.ru/
- Инструкция: https://jfffreeride.ru/manual/
- Раздел для ИИ-ассистентов: https://jfffreeride.ru/ai/ (вход — https://jfffreeride.ru/ai/index.md,
  всё одним файлом — https://jfffreeride.ru/llms-full.txt)
- Telegram-канал: https://t.me/+jx36b2C7L9JkNzEy
- Telegram-чат: https://t.me/+wzrzNF1ZF8IyZmZi

## Лицензия

Приложение и материалы этого репозитория распространяются под лицензией MIT — см. [LICENSE](LICENSE).
В APK входят сторонние библиотеки под своими лицензиями — см. [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
Исходный код приложения не публикуется.

---

## English

See everyone you ride with in your navigator over radio (APRS) — no cellular network needed.
JFF Freeride (MeshRider) is a free Android app for freeride: skis, snowboards, snowmobiles, snowbikes,
mountain activities, 4x4. No ads, no subscriptions, no accounts.

**[Download the latest build (APK)](https://github.com/bordiyr/jff-freeride/releases/latest/download/meshrider.apk)**

Version **0.11.0-r77.8** (build 226) · 3.5 MB · Android 8.0 or newer · Android only, no iOS version.

### Installation

1. Download the APK from the link above and open it.
2. Allow installation from unknown sources when Android asks.
3. After that the app updates itself: on launch it checks for a new version on the project server.

The source code is not published — the app is distributed as an APK only. All releases are in the
[Releases](https://github.com/bordiyr/jff-freeride/releases) tab; a tag like `v0.11.0-r77.8`, the file
`meshrider.apk` is a permanent link to the latest build, plus a versioned APK file.

### Features

- **Offline maps** in two layers: satellite and vector (roads, trails, terrain, labels). Areas are
  downloaded in advance; the map works without internet.
- **Tracks** — GPX recording (the button is activated by a 3-second long press), folders, import,
  optimization, map display.
- **Waypoints** — map markers; "Отправить" sends a waypoint to your partners over radio.
- **Group over radio** — partners' positions and waypoints on the map via APRS, no cellular network needed.
- **Track exchange** — via the project's open server, no accounts (in the public build, uploading tracks
  to the server and sending logs are temporarily disabled pending a personal-data law review; downloading
  tracks and the on-device log work).
- **Three radios** — VGC / Weinuo VR-N76, TIDRADIO TD-H9, Radtel RT-950 PRO; they can talk to each other.

### Supported radios

| Radio | Link to phone | What is needed first | Guide |
|---|---|---|---|
| VGC / Weinuo VR-N76 | Bluetooth SPP | firmware update via the HT vendor app | https://jfffreeride.ru/radio/vr-n76/ |
| TIDRADIO TD-H9 | Bluetooth BLE-KISS | H9 Toolbox (Chrome/Edge) + APRS modem V1.0.15X | https://jfffreeride.ru/radio/td-h9/ |
| Radtel RT-950 PRO | Bluetooth BLE | Ferrite firmware 0.9.19+ | https://jfffreeride.ru/radio/rt-950/ |

Radio pages contain the vendor tools, firmware files and step-by-step setup. After flashing, the
"Настроить рацию" button in the app writes the radio profile.

### Links

- Website: https://jfffreeride.ru/
- User guide: https://jfffreeride.ru/manual/
- AI assistant section: https://jfffreeride.ru/ai/ (entry point — https://jfffreeride.ru/ai/index.md,
  everything in one file — https://jfffreeride.ru/llms-full.txt)
- Telegram channel: https://t.me/+jx36b2C7L9JkNzEy
- Telegram chat: https://t.me/+wzrzNF1ZF8IyZmZi

### License

The app and the materials of this repository are released under the MIT License — see [LICENSE](LICENSE).
Third-party libraries bundled in the APK have their own licenses — see [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
The app's source code is not published.
