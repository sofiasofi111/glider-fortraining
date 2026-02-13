Простая инструкция для развёртывания бэкенда и привязки фронтенда

1) Подготовка репозитория (без node_modules)
- Убедитесь, что в корне есть `package.json`, `server.js`, файлы фронтенда (`index.html`, `auth.html`, `confirm.html`, `style.css`).
- Добавьте `.gitignore` с `node_modules/` (уже создан).

2) Загрузка на GitHub через веб (если Git не установлен)
- На GitHub нажмите «New repository».
- В репозитории: Add files → Upload files → перетащите все файлы проекта (НЕ загружайте `node_modules`).
- Commit changes.

3) Развёртывание на Render.com (бесплатно)
- Зарегистрируйтесь на https://render.com и подключите GitHub.
- Нажмите **New → Web Service** и выберите репозиторий.
- В поле **Build Command**: `npm install`
- В поле **Start Command**: `npm start`
- Plan: `Free`
- Create Web Service и дождитесь деплоя.

4) Переменные окружения в Render
- В Render → Environment → добавьте:
  - `SMTP_HOST` = smtp.gmail.com
  - `SMTP_PORT` = 587
  - `SMTP_USER` = sofikapustina8@gmail.com
  - `SMTP_PASS` = (ваш пароль приложения Gmail)
  - `FROM_EMAIL` = sofikapustina8@gmail.com

5) После деплоя
- Render даст URL (например `https://auth-server-xxx.onrender.com`).
- В `auth.html` и `confirm.html` замените `https://RENDER_URL/send-code` на `https://auth-server-xxx.onrender.com/send-code`.
- Обновите файлы на GitHub Pages (Netlify/Pages автоматически деплоят при пуше).

6) Тестирование
- Откройте `https://auth-server-xxx.onrender.com/health` — должно вернуть JSON с `ok:true`.
- Перейдите на ваш фронтенд (GitHub Pages URL) и попробуйте регистрацию с телефона.

Если хочешь, я могу:
- Поменять `RENDER_URL` в `auth.html`/`confirm.html` на конкретный URL, когда ты пришлёшь его.
- Подготовить ZIP без `node_modules` для ручной загрузки (скачать ссылку могу дать), но тебе нужно подтвердить.

Если хочешь — начинаю и заменяю `RENDER_URL` на твой URL, когда он будет готов.
