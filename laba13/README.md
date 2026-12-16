# Звіт до лабораторної роботи №13

## Тема

Angular-додаток з серверною частиною на прикладі навчального проєкту «Акустична варта».

## Мета роботи

Створити Angular-клієнт, який працює з REST API на Express та MongoDB Atlas через `HttpClient`, виконує CRUD, пошук і відображає статистику, та розгорнути backend і frontend на Render.

## Виконання роботи

- до репозиторію додано папку `laba13` з двома частинами: `frontend` (Angular 21, standalone-компоненти, signals, Router) та `backend` (Express 5, Mongoose, MongoDB Atlas з лабораторної №12);
- локально запущено backend (`npm start`, порт 3000) та Angular (`npm start`, порт 4200), роботу перевірено через DevTools → Network;
- описано типи даних у `models/sensor.ts` (`Sensor`, `SensorInput`, `SensorQuery`, `SensorPage`, `Summary`);
- уся робота з HTTP винесена в сервіс `SensorApiService` (`HttpClient`, `HttpParams`): `search`, `create`, `update` (PATCH), `remove`, `summary`;
- у `SensorsComponent` стан сторінки зберігається в signals, відповіді обробляються через `subscribe` та `finalize`, помилки (немає відповіді API, 400, 404, 500) показуються користувачу;
- у шаблоні використано `[(ngModel)]`, `@if`, `@for`; форма перевіряє поля на клієнті (обов'язкові поля, заряд 0–100, шум 0–140);
- реалізовано пошук за назвою або містом, фільтр за статусом, сортування, створення, редагування та видалення з підтвердженням;
- Dashboard показує статистику всієї колекції через `GET /statistics/summary`: кількість сенсорів, активні, неактивні, низький заряд, середній заряд і шум, максимальний шум;
- адресу API винесено в `environment.development.ts` (localhost) та `environment.ts` (production URL Render);
- виконано production-збірку `npm run build`, результат у `dist/acoustic-watch/browser`;
- `package-lock.json` для обох частин закомічено, зміни завантажено на GitHub;
- на Render створено Static Site для Angular (Root Directory `laba13/frontend`, Build Command `npm ci --include=dev && npm run build`, Publish Directory `dist/acoustic-watch/browser`) та додано правило Rewrite `/*` → `/index.html` для Angular Router;
- використано backend із лабораторної №12 на Render, у змінну `CORS_ORIGIN` додано адресу Angular-сайту;
- створення, перезавантаження сторінки, редагування, пошук і видалення перевірено на розгорнутому сайті, дані порівняно з колекцією в Atlas.

## Структура проєкту

```
laba13/
├── frontend/
│   ├── src/
│   │   ├── app/
│   │   │   ├── models/
│   │   │   │   └── sensor.ts
│   │   │   ├── services/
│   │   │   │   └── sensor-api.service.ts
│   │   │   ├── sensors/
│   │   │   │   ├── sensors.component.ts
│   │   │   │   ├── sensors.component.html
│   │   │   │   └── sensors.component.css
│   │   │   ├── app.component.ts
│   │   │   ├── app.config.ts
│   │   │   └── app.routes.ts
│   │   ├── environments/
│   │   │   ├── environment.ts
│   │   │   └── environment.development.ts
│   │   ├── index.html
│   │   ├── main.ts
│   │   └── styles.css
│   ├── angular.json
│   ├── package.json
│   └── package-lock.json
├── backend/
│   ├── src/
│   ├── data/
│   ├── scripts/
│   ├── .env.example
│   ├── package.json
│   └── package-lock.json
├── screenshots/
└── README.md
```

## Результат

Посилання на опублікований Angular-застосунок: https://acoustic-watch-lab13-2a25.onrender.com/sensors

Посилання на REST API: https://acoustic-watch-server-vgbf.onrender.com/api/sensors

Скріншоти:

![Головна сторінка з Dashboard і таблицею](screenshots/main.png)

![Network: запити на HTTPS backend](screenshots/network.png)

![Фільтрація](screenshots/filter.png)

![MongoDB Atlas: колекція sensors](screenshots/atlas.png)

## Висновок

Під час виконання лабораторної роботи створено Angular-клієнт для REST API з лабораторної №12. Усю роботу з HTTP винесено в сервіс `SensorApiService`, а компонент зберігає стан у signals і оновлює сторінку після відповіді сервера. Реалізовано пошук, фільтрацію, сортування, створення, редагування та видалення сенсорів, а Dashboard отримує статистику з агрегації MongoDB. Адресу API винесено в `environment`-файли, тому локально застосунок звертається до `localhost`, а після production-збірки до сервера на Render. Backend і Angular розгорнуто як окремі сервіси Render; щоб браузер дозволяв запити між різними доменами, у `CORS_ORIGIN` додано адресу Angular-сайту. Дані зберігаються в MongoDB Atlas, тому після перезавантаження сторінки вони залишаються.