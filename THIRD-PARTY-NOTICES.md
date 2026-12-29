# Сторонние компоненты / Third-party components

APK MeshRider содержит сторонние библиотеки. Каждая распространяется под своей лицензией; тексты
лицензий и исходники — по ссылкам ниже.

| Компонент | Версия | Лицензия | Проект |
|---|---|---|---|
| osmdroid | 6.1.18 | Apache-2.0 | https://github.com/osmdroid/osmdroid |
| VTM (vtm-android, vtm-themes, vtm 0.25.0 — локально пропатченная сборка) | 0.25.0 | LGPL-3.0 | https://github.com/mapsforge/vtm |
| mapsforge (ядро, в составе VTM) | 0.25.0 | LGPL-3.0 | https://github.com/mapsforge/mapsforge |
| javAPRSlib (`net.ab0oo.aprs`) | 3.2.0 | LGPL | https://github.com/ab0oo/javAPRSlib |
| usb-serial-for-android | 3.7.0 | MIT | https://github.com/mik3y/usb-serial-for-android |
| AndroidSVG | 1.4 | Apache-2.0 | https://github.com/BigBadaboom/androidsvg |
| SLF4J (`slf4j-android`) | 1.7.36 | MIT | https://www.slf4j.org/ |
| AndroidX / Material Components (appcompat, core, constraintlayout, recyclerview, cardview, viewpager2, material) | — | Apache-2.0 | https://developer.android.com/jetpack/androidx |
| Google Play services (`play-services-location`) | 21.0.1 | проприетарная (Google APIs Terms of Service) | https://developers.google.com/android/guides/setup |

Примечания:

- **VTM / mapsforge.** Библиотека VTM распространяется под LGPL-3.0; проектом mapsforge сняты
  ограничения LGPL v3 §4(d) и §4(e) (см. описание проекта). Используемая в APK сборка `vtm 0.25.0`
  содержит небольшой локальный патч (SimpleWorker: пустой буфер больше не ставит задачу в пул повторно)
  и распространяется под той же лицензией; исходники — по ссылке выше.
- **javAPRSlib.** LGPL. Используется без изменений.
- **Google Play services.** Проприетарный компонент Google; используется только для геолокации.
- Свой код приложения в этот репозиторий не входит и не публикуется. Материалы репозитория
  (README, скриншоты, этот файл) — под MIT, см. [LICENSE](LICENSE).

## English

The MeshRider APK bundles the third-party libraries listed above, each under its own license (links and
project pages in the table). VTM/mapsforge is LGPL-3.0 with the LGPL v3 §4(d)/§4(e) constraints waived by
the mapsforge project; the bundled `vtm 0.25.0` build has a small local patch (SimpleWorker) and is
distributed under the same license. javAPRSlib is LGPL and used unmodified. Google Play services is a
proprietary Google component used for location only. The application's own source code is not published;
the materials in this repository (README, screenshots, this file) are MIT-licensed — see [LICENSE](LICENSE).
