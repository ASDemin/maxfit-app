# MaxFit Mini App — фронт Telegram Mini App

Персональный Mini App для Telegram: «Сегодня» (план и отчёт по тренировке),
Календарь недели, Прогресс по целям. Один файл `index.html`, тема берётся
из Telegram, данные — из твоей Google-книги через Apps Script API.

## Файлы

- `index.html` — приложение целиком (HTML + CSS + JS одним файлом).
- `config.json` — `{"api": "<URL>/exec"}` — адрес Apps Script Web App.

## Обновление приложения

1. Замени `index.html` в этом репозитории (новой версией из коробки MaxFit).
2. Больше ничего: `config.json` не меняется, если деплой Apps Script тот же.

## Связка с Apps Script

- API: Google Apps Script Web App (`/exec`, Execute as: Me, Anyone with the link).
- PIN: стартовый код приходит сообщением бота; при первом входе смени на свой
  (4 цифры).
- Данные: твоя Google-книга (листы goals/plan/food_log/venues/…).

## Почему репозиторий публичный

GitHub Pages на бесплатном плане GitHub обслуживает только публичные
репозитории — приватный сломал бы адрес приложения. Секретов в репозитории
нет: токен бота живёт в Script Properties Apps Script, ключ книги — у
владельца; API защищён PIN.

Смежные репозитории: `maxfit` — коробка MaxFit для запуска своего дневника;
`maxfit-dev` — приватная рабочая копия разработчика.
