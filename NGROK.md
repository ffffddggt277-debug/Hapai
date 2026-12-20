# ngrok: настроить и запустить

Текущий публичный адрес сервера:

```text
https://similarly-resort-shock.ngrok-free.dev
```

Проверка: `https://similarly-resort-shock.ngrok-free.dev/health` → `{"ok":true,"game":"HAPAI","version":"2.0.0"}`.

Этот адрес уже записан в `apps/client/.env.local` (файл в `.gitignore`).

## Настроить

1. Скачать ngrok: https://ngrok.com/download
2. Взять токен в панели ngrok: https://dashboard.ngrok.com/get-started/your-authtoken
3. Привязать токен (один раз):

```bash
ngrok config add-authtoken ВАШ_ТОКЕН
```

4. Установить зависимости игры:

```bash
npm ci
```

## Запустить

Терминал 1 — сервер игры (порт 10000, окно не закрывать):

```bash
npm run dev:server
```

Терминал 2 — туннель:

```bash
ngrok http 10000
```

Терминал 3 — клиент:

```bash
npm run dev:client
```

Клиент откроется на `http://localhost:3000`.

## Ссылка

ngrok в терминале 2 печатает строку `Forwarding https://XXXX.ngrok-free.dev -> http://localhost:10000`.

Ссылка — часть после `Forwarding`, без `/` на конце. На бесплатном плане она не меняется.

Новая ссылка: записать её в `apps/client/.env.local` строкой

```text
NEXT_PUBLIC_SERVER_URL=https://XXXX.ngrok-free.dev
```

и заменить адрес в этом файле. Затем перезапустить клиент: `npm run dev:client`.

## Предупреждение ngrok

ngrok на бесплатном плане отвечает HTML-страницей на обычные HTTP-запросы из браузера. Заголовок `ngrok-skip-browser-warning: 1` отменяет эту страницу.

Соединение игры идёт по WebSocket, эту страницу оно не получает. Клиент пробует WebSocket первым: `apps/client/app/Game.tsx`, строка `io(SERVER, { transports: ['websocket', 'polling'] })`.

Если открыть `https://ваш-адрес.ngrok-free.dev/health` простым запросом из браузера, вернётся HTML-страница ngrok, а не JSON. Это ограничение ngrok, а не ошибка сервера.

## Адрес клиента на сервере

Клиент на этом же компьютере: `FRONTEND_URL` можно не задавать, `http://localhost:3000` разрешён по умолчанию.

Клиент на Vercel: перезапустить сервер с адресом сайта.

```bash
FRONTEND_URL=http://localhost:3000,https://ваш-сайт.vercel.app npm run dev:server
```

Windows PowerShell:

```powershell
$env:FRONTEND_URL="http://localhost:3000,https://ваш-сайт.vercel.app"; npm run dev:server
```

`FRONTEND_URL` — адрес клиента. `NEXT_PUBLIC_SERVER_URL` — адрес сервера ngrok.
