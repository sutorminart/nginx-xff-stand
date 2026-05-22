# nginx X-Forwarded-For stand

Тестовый стенд для проверки работы заголовка `X-Forwarded-For` через цепочку nginx reverse proxy.

## Что внутри

В compose-файле поднимаются:

- `nginx1`
- `nginx2`
- `nginx3`
- простое HTTP-приложение

Приложение выводит заголовки запроса, в том числе `X-Forwarded-For`.

Идея стенда: запрос может прийти на любой nginx и дальше пройти либо сразу в приложение, либо через цепочку других nginx.

Примеры цепочек:

```text
client -> nginx1 -> app
client -> nginx2 -> app
client -> nginx3 -> app
client -> nginx1 -> nginx2 -> nginx3 -> app
client -> nginx2 -> nginx3 -> app
```

## Запуск

```bash
docker compose up -d --build
```
