# Деплой проекта Вирт РПЛ на свой VPS (Nginx / Caddy + PM2)

Проект полностью работает напрямую на вашем сервере без промежуточных прокси (Layero удалён).
В `package.json` и `deploy/vps-server/ecosystem.config.cjs` лимит памяти Node.js установлен в **1600 МБ** (`--max-old-space-size=1600`), а в `server.ts` уже настроены `trust proxy` и таймауты для долгих SSE-трансляций `/api/live/:id`.

## Шаги запуска на VPS

1. Установите зависимости и соберите проект:
   ```bash
   npm install
   npm run build
   ```
2. Создайте `.env` из `.env.example` и укажите ваш домен в `APP_URL=https://твой-домен`.
3. Положите `secrets.json` (если используете внешний файл секретов) в корень проекта или настройте переменные окружения.
4. Запустите приложение через PM2:
   ```bash
   pm2 start deploy/vps-server/ecosystem.config.cjs
   pm2 save
   pm2 startup
   ```
5. Настройте реверс-прокси перед портом `3000` с помощью `deploy/vps-server/nginx.conf` или `deploy/vps-server/Caddyfile` (там уже отключена буферизация для `/api/live/*`).
