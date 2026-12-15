# MaxFit Mini App

Персональный Telegram Mini App (хостинг: GitHub Pages, вариант Б — без плашки Google).

## Файлы
- `index.html` — приложение (единый файл, тема из Telegram, 6 экранов).
- `config.json` — `{"api": "<URL>/exec"}` — адрес Apps Script API.

## Обновление приложения
1. Замени `index.html` в этом репозитории (новой версией из коробки MaxFit).
2. Более ничего: `config.json` не меняется, если деплой Apps Script тот же.

## Связка с Apps Script
- API: Google Apps Script Web App (`/exec`, Execute as: Me, Anyone with the link).
- PIN: стартовый код приходит сообщением бота; при первом входе сменить на свой (4 цифры).
- Данные: твоя Google-книга (листы goals/plan/food_log/venues/…).
