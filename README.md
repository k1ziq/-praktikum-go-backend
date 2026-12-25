# Tasks API

Домашнее задание: часть 2 «Рабочий пример целиком».

REST API на Go и PostgreSQL. SQL-запросы находятся в store.go, обработчики HTTP — в handlers.go, запуск и маршруты — в main.go.

## Запуск

Нужны Go 1.23 или новее и Docker с Docker Compose.

Открыть терминал в папке tasks-api:

```sh
go mod tidy
docker compose up -d
docker compose ps
go run .
```

Перед запуском сервера дождаться состояния healthy у базы данных. Команда go mod tidy скачивает зависимости и создаёт go.sum (его тоже нужно добавить в Git).

По умолчанию API работает на http://localhost:8080, а Adminer — на http://localhost:8081.
В Adminer выбрать PostgreSQL; сервер: db, пользователь: app, пароль: secret, база: app.

Переменные окружения DATABASE_URL и PORT можно задать при необходимости. .env.example — пример настроек, сам Go автоматически .env не загружает. Без переменных используются значения из main.go.

## Эндпоинты

| Метод | Путь | Результат |
| --- | --- | --- |
| GET | /health | 200 — сервер работает |
| GET | /tasks | 200 — список задач |
| GET | /tasks/{id} | 200 — задача; 404 — не найдена |
| POST | /tasks | 201 — новая задача; 400 — неверный JSON; 422 — пустое название |
| DELETE | /tasks/{id} | 204 — удалено; 404 — не найдена |

Некорректный числовой id возвращает 400. Метод SetDone имеется в слое хранилища согласно методичке, но PATCH-маршрут в части 2 не предусмотрен.

## Проверка (PowerShell)

```powershell
Invoke-RestMethod http://localhost:8080/health
Invoke-RestMethod http://localhost:8080/tasks
$task = Invoke-RestMethod http://localhost:8080/tasks -Method Post -ContentType 'application/json' -Body '{"title":"Test task"}'
Invoke-RestMethod "http://localhost:8080/tasks/$($task.id)"
Invoke-RestMethod "http://localhost:8080/tasks/$($task.id)" -Method Delete
Invoke-RestMethod http://localhost:8080/tasks
```

Остановить Go-сервер через Ctrl+C и выполнить docker compose down. Данные останутся в томе pgdata.

Это учебная локальная конфигурация (без авторизации, с демонстрационным паролем). Не следует открывать её напрямую в интернете.
