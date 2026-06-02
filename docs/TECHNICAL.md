# Техническая документация — PETRA Car Import

> Репозиторий: [github.com/5eeee/petra-car-import](https://github.com/5eeee/petra-car-import)  
> Автор: Владимир Кутомкин

## 1. Назначение

Сайт импорта премиальных автомобилей: каталог с 3D-превью, карточки авто, промо-баннеры, форма заявки, админ-панель, Telegram-уведомления, ежедневная статистика (cron).

## 2. Стек

Node.js · Express 4 · SQLite3 · JWT · bcryptjs · multer · axios · node-cron · Google Model Viewer (3D)

## 3. Структура

```
├── server.js           # Точка входа Express
├── index.html          # Публичный каталог
├── car.js, script.js   # Клиентская логика
├── admin.html/js/css   # Админка
├── lib/
│   ├── database.js     # SQLite init
│   ├── catalog.js      # CRUD авто
│   ├── leads.js        # Заявки
│   ├── telegram.js     # Bot API
│   └── scheduler.js    # Cron-отчёты
├── data/petra.db       # SQLite (auto-create)
└── uploads/            # Медиа авто
```

## 4. API

| Метод | Путь | Auth |
|-------|------|------|
| GET | `/api/health` | — |
| GET | `/api/cars`, `/api/cars/:id` | — |
| GET | `/api/cars/:id/gallery`, `/:id/similar` | — |
| GET | `/api/banners` | — |
| POST | `/api/leads`, `/api/events` | — |
| POST | `/api/admin/login` | — |
| GET/PATCH | `/api/admin/overview`, `/leads`, `/cars` | JWT |
| POST/PUT/DELETE | `/api/admin/cars`, `/banners`, `/upload` | JWT |

## 5. База данных (SQLite)

Таблицы: `cars`, `car_gallery`, `promo_banners`, `leads`, `events`, `admin_users`, `daily_stats`

Seed: `data/seed/cars.json` при первом запуске.

## 6. Переменные окружения

| Переменная | Описание |
|------------|----------|
| `PORT` | Порт (3000) |
| `JWT_SECRET` | Секрет JWT |
| `ADMIN_EMAIL`, `ADMIN_PASSWORD` | Админ по умолчанию |
| `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID` | Уведомления |

## 7. Запуск

```bash
npm install
# создайте .env с переменными выше
npm start        # production
npm run dev      # nodemon
```

## 8. Админка

URL: `/admin` — JWT-авторизация, CRUD автомобилей, загрузка изображений, просмотр лидов.

## 9. Telegram

- Мгновенные уведомления о новых заявках
- Ежедневный отчёт по cron (node-cron)
