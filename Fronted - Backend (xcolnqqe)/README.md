# Prizmarin Client

Локальная копия landing-дизайна Prizmarin Client с анимацией частиц и простым backend без внешних зависимостей.

## Запуск

```powershell
node server.mjs
```

Откройте `http://localhost:3000`.

## API

- `GET /api/v1/health`
- `GET /api/v1/web/store/products`
- `POST /api/v1/auth/login` с `{"username":"demo","password":"demo"}`
- `POST /api/v1/orders` с `{"productId":"plus","contact":"demo@prizmarin.local"}`
- `GET /api/v1/orders`
