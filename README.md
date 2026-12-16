# Night Drift — сборка APK

Игра целиком лежит в `app/src/main/assets/index.html`. Интернет приложению не нужен.
Библиотека three.js должна лежать рядом: `app/src/main/assets/three.min.js`.

## Вариант 1. Сборка в облаке GitHub (компьютер и Android Studio не нужны)
1. Загрузите все файлы проекта в репозиторий GitHub с сохранением папок.
2. Откройте вкладку **Actions** → **Build APK** → **Run workflow**.
3. Через 3–5 минут откройте завершённый запуск, внизу в **Artifacts** скачайте `NightDrift-apk` (zip), внутри лежит `app-debug.apk`.
4. Перенесите APK на телефон и установите (Android попросит разрешить установку из этого источника).

## Вариант 2. Android Studio
1. Скачайте https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js и положите файл в `app/src/main/assets/` под именем `three.min.js`.
2. Откройте папку проекта в Android Studio, дождитесь синхронизации.
3. **Build → Build APK(s)**. Готовый файл: `app/build/outputs/apk/debug/app-debug.apk`.

Для публикации в Google Play нужна подписанная сборка: **Build → Generate Signed Bundle / APK**.
