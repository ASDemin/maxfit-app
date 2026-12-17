# MaxFit — фронт Telegram Mini App

Персональный Mini App для Telegram: «Сегодня» (план и отчёт по тренировке),
Неделя, Питание (таргеты дня и фото блюда), Прогресс и Цели. Один файл
`index.html`, тема подстраивается из Telegram, данные — из вашей Google-книги
через Apps Script API.

## Зачем этот репозиторий

HTML Mini App можно хостить прямо в Apps Script — но тогда Telegram
показывает сверху страницы надпись «создано в Apps Script», и убрать её
нельзя. Решение: фронт живёт на GitHub Pages — чистая страница без плашки,
по HTTPS-адресу, который Telegram принимает как Mini App (Menu Button бота),
а Apps Script остаётся чистым API. GitHub Pages на бесплатном плане GitHub
обслуживает только публичные репозитории — поэтому репозиторий публичный;
секретов в нём нет: токен бота — в Script Properties Apps Script, ключ
сервис-аккаунта — у владельца, сам API защищён PIN.

## Как работает

- `index.html` — приложение целиком (HTML + CSS + JS одним файлом).
- `config.json` — `{"api": "<URL>/exec"}` — адрес Apps Script Web App
  (Execute as: Me, Anyone with the link).
- Первый вход: код из сообщения бота → свой PIN (4 цифры) → автологин.
- Отчёты о тренировке и фото еды отправляются тем же API в Google-книгу.

## Обновление

1. Замените `index.html` новой версией из коробки MaxFit.
2. `config.json` не меняется, если деплой Apps Script тот же.

## Основной репозиторий

Хотите такой дневник себе? Коробка MaxFit — [github.com/ASDemin/maxfit]
(https://github.com/ASDemin/maxfit): протокол агента, шаблоны Apps Script,
движок книги и инструкция установки. Начните с
`maxfit-box/MaxFitSetup.md` — положите файл агенту и напишите
«настроить MaxFit»; репозиторий для фронта агент создаст сам (нужен только
ваш GitHub-аккаунт, подшаг 3.7 в MaxFitSetup.md).
