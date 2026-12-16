# Звіт до лабораторної роботи №12

## Тема

Операції CRUD та пошук даних з використанням агрегацій в MongoDB на прикладі навчального проєкту «Акустична варта».

## Мета роботи

Навчитися підключати MongoDB до Express, описувати дані схемою Mongoose, виконувати CRUD, фільтрувати та сортувати документи, повертати сторінки результатів, будувати aggregation pipelines та розгортати сервер на Render.

## Виконання роботи

- до репозиторію додано папку `lab_12` з серверним застосунком `acoustic-watch-server` на Node.js, Express 5 та Mongoose;
- у MongoDB Atlas створено безкоштовний кластер (Free), користувача бази даних з роллю `readWrite` для `acoustic_guard` та дозволено мережевий доступ для Render (`0.0.0.0/0`);
- рядок підключення `MONGODB_URI` зберігається в змінних середовища (локально в `.env`, який виключено з Git через `.gitignore`, на Render в розділі Environment);
- підключення до бази виконується в `src/config/database.js`, HTTP-сервер стартує лише після успішного `mongoose.connect()`;
- описано схему та модель `Sensor` (`name`, `location`, `district`, `status`, `batteryLevel`, `noiseLevel`, `isOnline`) з валідацією (`required`, `enum`, `min`/`max`, `trim`), `timestamps` та індексами за `location`, `status` і `batteryLevel`;
- колекцію `sensors` наповнено 30 демонстраційними датчиками через seed-скрипт (`data/sensors.json`);
- CRUD-маршрути `/api/sensors` (`GET`, `GET /:id`, `POST`, `PUT`/`PATCH`, `DELETE`) працюють через методи моделі; ідентифікатор перевіряється через `mongoose.isObjectIdOrHexString()`, тіло запиту відхиляє невідомі поля та неправильні типи;
- список датчиків підтримує фільтри (`status`, `location`, `minBattery`, `maxBattery`, `minNoise`, `maxNoise`, `search`, `isOnline`), сортування та пагінацію (`page`, `limit`); `req.query` не передається у `find()` напряму, а проходить через `parseQuery()`;
- аналітику побудовано на aggregation pipeline: `summary` (`$group`, `$cond`, `$avg`, `$max`), `by-location`, `by-status`, `low-battery` (`$match`, `$sort`, `$set`, `$project`), `top-noise` (`$sort`, `$limit`) та розширений пошук `search` з `$facet` (сторінка даних і загальна кількість);
- статичні маршрути `/search` і `/statistics/*` оголошено перед `/:id`;
- на Render змінено Root Directory на `lab_12`, додано змінні `MONGODB_URI`, `MONGODB_DB`, `SEED_ON_START`, `CORS_ORIGIN`, виконано deployment;
- API перевірено через браузер за публічним URL, дані порівняно з документами колекції в Atlas.

## Структура проєкту

```
lab_12/
├── src/
│   ├── config/
│   │   └── database.js
│   ├── models/
│   │   └── sensor.model.js
│   ├── controllers/
│   │   ├── sensor.controller.js
│   │   ├── statistics.controller.js
│   │   └── query.js
│   ├── routes/
│   │   └── sensor.routes.js
│   ├── services/
│   │   └── seed.js
│   ├── app.js
│   └── server.js
├── scripts/
│   └── seed.js
├── data/
│   └── sensors.json
├── examples/
│   └── aggregation.mongodb.js
├── screenshots/
│   └── ...
├── .gitignore
├── package.json
├── package-lock.json
└── requests.http
```

## Результат

Посилання на опублікований сервер: https://acoustic-watch-server-vgbf.onrender.com

Перевірені маршрути:

- https://acoustic-watch-server-vgbf.onrender.com/api/sensors/statistics/summary
- https://acoustic-watch-server-vgbf.onrender.com/api/sensors/statistics/by-status

Скріншоти:

![Render: статус Live](screenshots/render-live.png)

![MongoDB Atlas: колекція sensors](screenshots/atlas-sensors.png)

![GET /api/sensors/statistics/summary](screenshots/summary.png)

![GET /api/sensors/statistics/by-status](screenshots/by-status.png)

## Висновок

Під час виконання лабораторної роботи масив JavaScript у серверному застосунку замінено базою даних MongoDB Atlas, а доступ до неї організовано через Mongoose. Структуру документа описано схемою з валідацією та індексами, тому дані зберігаються постійно і не зникають після перезапуску сервера. Реалізовано CRUD, фільтрацію, сортування та пагінацію з перевіркою параметрів запиту, а також статистику на aggregation pipeline (`$match`, `$group`, `$project`, `$sort`, `$limit`, `$facet`), що дозволяє обчислювати підсумки на стороні бази. Рядок підключення передається через змінні середовища і не потрапляє до Git. Застосунок розгорнуто на Render, а результати API збігаються з документами колекції в Atlas.