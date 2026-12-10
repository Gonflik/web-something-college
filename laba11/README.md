# Звіт до лабораторної роботи №11

## Тема

Створення REST API для керування датчиками на Node.js та Express на прикладі навчального проєкту «Акустична варта».

## Мета роботи

Розширити наявний Express-сервер: реалізувати створення, читання, повне оновлення та видалення датчиків, перевірку вхідних даних і коректні HTTP-відповіді, перевірити API через Postman та оновити застосунок на Render.

## Виконання роботи

- продовжено проєкт `acoustic-watch-server` з лабораторної №10, файл `src/data/sensors.js` залишено без змін;
- створено `src/app.js`, у якому налаштовано Express, `express.json()`, головний маршрут, підключення роутера `/api/sensors`, обробник `404` для невідомих шляхів та обробник помилок (`Invalid JSON`, `500`);
- `src/server.js` спрощено: він лише імпортує `app` і запускає сервер на `process.env.PORT` (за замовчуванням `3000`) та `0.0.0.0`;
- створено `src/routes/sensors.routes.js` з `express.Router()` та маршрутами `GET /`, `GET /:id`, `POST /`, `PUT /:id`, `DELETE /:id`;
- реалізовано валідацію `validSensor()`: `name` і `district` — непорожні рядки, `noiseLevel` — скінченне число від 0 до 120, `status` — `active` або `inactive`;
- реалізовано `parseId()`, яка перетворює `id` на додатне ціле число; для некоректного `id` повертається `400`;
- `id` нового датчика генерує сервер через лічильник `nextId`, тому після видалення `id` не повторюються;
- відповіді: `200` для GET і PUT, `201` для POST, `204` для DELETE, `400` для некоректних даних або `id`, `404` для неіснуючого датчика;
- самостійне завдання 8.1: `GET /api/sensors` підтримує необов'язкові параметри `status` і `district` через `req.query`, їх можна комбінувати;
- самостійне завдання 8.2: додано `GET /api/sensors/stats` (кількість усіх, активних і неактивних датчиків та середній рівень шуму), маршрут оголошено перед `/:id`;
- API перевірено локально через Postman: успішні запити та помилкові сценарії;
- зміни завантажено в GitHub, Render виконав новий deployment, після чого API перевірено за публічним URL.

## Структура проєкту

```
acoustic-watch-server/
├── src/
│   ├── data/
│   │   └── sensors.js
│   ├── routes/
│   │   └── sensors.routes.js
│   ├── app.js
│   └── server.js
├── .gitignore
├── package.json
└── package-lock.json
```

#### Проект в папці [/acoustic-watch-server](/acoustic-watch-server/)

## Результат

Посилання на опублікований сервер: https://acoustic-watch-server-vgbf.onrender.com/

Маршрути:

- `GET /api/sensors`
- `GET /api/sensors?status=active`
- `GET /api/sensors/stats`
- `GET /api/sensors/:id`
- `POST /api/sensors`
- `PUT /api/sensors/:id`
- `DELETE /api/sensors/:id`

Скріншоти (Postman):

![POST /api/sensors — 201 Created](screenshots/post-201.png)

![PUT /api/sensors/:id — 200 OK](screenshots/put-200.png)

![DELETE /api/sensors/:id — 204 No Content](screenshots/delete-204.png)

![POST з некоректними даними — 400 Bad Request](screenshots/post-400.png)

![GET /api/sensors?status=active — фільтрація](screenshots/filter.png)

![GET /api/sensors/stats — статистика](screenshots/stats.png)

Render:

![Запит до API на Render](screenshots/render-api.png)

## Висновок

Під час виконання лабораторної роботи Express-сервер розширено до повноцінного REST API для датчиків. Маршрути винесено в окремий роутер, а налаштування застосунку відокремлено від запуску сервера (`app.js` і `server.js`). Реалізовано операції CRUD з відповідними HTTP-кодами: `200`, `201`, `204`, `400` та `404`. Вхідні дані перевіряються функцією `validSensor()`, а `id` у шляху — функцією `parseId()`, тому сервер не записує некоректні значення. Додатково реалізовано фільтрацію списку через `req.query` та маршрут статистики, який оголошено перед `/:id`, щоб слово `stats` не сприймалося як ідентифікатор. API перевірено в Postman локально та після розгортання на Render. Дані зберігаються лише в пам'яті процесу, тому після перезапуску сервера повертаються до початкових п'яти датчиків; для постійного зберігання потрібна база даних.