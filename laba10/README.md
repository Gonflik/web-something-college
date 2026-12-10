# Звіт до лабораторної роботи №10

## Тема

Створення серверного застосунку на Node.js на прикладі навчального проєкту «Акустична варта».

## Мета роботи

Навчитися створювати простий серверний застосунок на Node.js та Express, запускати його локально, працювати з HTTP-маршрутами та розгортати сервер у мережі Інтернет на Render.com.

## Виконання роботи

- перевірено встановлення `node`, `npm` та `git`;
- створено проєкт `acoustic-watch-server` командою `npm init -y`, встановлено Express (`npm install express`);
- створено `.gitignore` з `node_modules/` та `.env`;
- у `package.json` додано `"type": "module"` та npm-скрипти `start` (`node src/server.js`) і `dev` (`node --watch src/server.js`);
- створено `src/data/sensors.js` з масивом із п'яти датчиків, який тимчасово замінює базу даних;
- у `src/server.js` створено Express-застосунок і підключено `express.json()`;
- реалізовано маршрути `GET /`, `GET /api/sensors` та `GET /api/sensors/:id`;
- для `/api/sensors/:id` `req.params.id` перетворюється на число через `Number()`, а для неіснуючого датчика повертається код `404` з повідомленням `Sensor not found`;
- порт читається з `process.env.PORT` (локально за замовчуванням `3000`), сервер слухає на `0.0.0.0`;
- сервер запущено локально через `npm run dev`, маршрути перевірено в браузері;
- проєкт завантажено в GitHub-репозиторій у папку `acoustic-watch-server`;
- на Render.com створено Web Service (Node, гілка `main`, Root Directory `acoustic-watch-server`, Build Command `npm install`, Start Command `npm start`, план Free);
- публічний API перевірено за адресою Render;
- змінено текст у головному маршруті та виконано `git push`, після чого Render автоматично запустив новий deployment.

## Структура проєкту

```
acoustic-watch-server/
├── src/
│   ├── data/
│   │   └── sensors.js
│   └── server.js
├── .gitignore
├── package.json
└── package-lock.json
```
#### Проект в папці [/acoustic-watch-server](/acoustic-watch-server/)

## Результат

Посилання на опублікований сервер: https://acoustic-watch-server-vgbf.onrender.com/

Маршрути:

- https://acoustic-watch-server-vgbf.onrender.com/
- https://acoustic-watch-server-vgbf.onrender.com/api/sensors
- https://acoustic-watch-server-vgbf.onrender.com/api/sensors/1

Скріншоти:


![Render: статус Live](screenshots/render-live.png)

![GET /api/sensors](screenshots/api-sensors.png)

![GET /api/sensors/1](screenshots/api-sensors-1.png)

## Висновок

Під час виконання лабораторної роботи створено серверний застосунок на Node.js з використанням Express. Реалізовано три GET-маршрути, що повертають JSON: перевірку роботи сервера, список усіх датчиків та датчик за `id`; для неіснуючого `id` повертається код `404`. Дані тимчасово зберігаються в масиві `sensors.js`. Порт сервера береться зі змінної середовища `process.env.PORT`, тому застосунок однаково працює і локально, і на хостингу. Проєкт завантажено на GitHub та розгорнуто на Render.com, після чого перевірено доступність API через публічний URL і автоматичний deployment після `git push`.