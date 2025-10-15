# TEAMmy's Run — Mascot Edition (PWA)

Одностраничная игра-раннер с маскотом TEAM University. Всё офлайн, работает как PWA на GitHub Pages.

## Файлы
- `index.html` — игра (встроенные ассеты, русский интерфейс).
- `manifest.webmanifest` — манифест приложения.
- `sw.js` — сервис-воркер для офлайн-режима.
- `icons/icon-192.png`, `icons/icon-512.png` — иконки PWA.

## Запуск на GitHub Pages
1. Создай репозиторий и загрузите все файлы из этого пакета в корень.
2. В настройках **Settings → Pages** выбери источник: **Branch: `main`, Folder: `/ (root)`**.
3. Открой выданный URL. При первом визите сервис-воркер закэширует файлы, дальше игра работает офлайн.

## Управление
- Тап / Пробел — прыжок.
- После столкновения — ещё раз тап/пробел для мгновенного рестарта.

## Настройки сложности
В начале `<script>` в `index.html` есть константы: `BASE_SPEED`, `MAX_SPEED`, `SPEED_RAMP`, `SPAWN_MIN_GAP`, `SPAWN_MAX_GAP`, `INIT_GRACE_MS`, `INIT_NO_DOUBLE_MS`.
