# PostgreSQL в Docker (Serova)

Запуск:

```bash
docker compose up -d
```

Контейнер: `serova` (PostgreSQL 16, база `serova_db`, порт хоста `5433`).

Проверка:

```bash
docker ps
docker compose logs -f
```

Остановка:

```bash
docker compose down
```
