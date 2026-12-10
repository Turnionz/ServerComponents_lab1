# Серверний застосунок із Healthcheck API (Лабораторна робота №1)
Виконав: Зайев Антон ІО-46

Вебсервіс на базі **Python (Flask + Gunicorn)** із системними ендпоінтами перевірки стану (`Liveness` та `Readiness`), мультистадійною контейнеризацією Docker та автоматичним CI-пайплайном у GitHub Actions.

## Структура проєкту

- `views.py` — основний модуль застосунку з ендпоінтами `/healthz/live` та `/healthz/ready`.
- `requirements.txt` — зафіксовані залежності проєкту.
- `Dockerfile` — мультистадійна збірка мінімального Docker-образу на базі `python:3.11-slim`.
- `docker-compose.yaml` — конфігурація для локального запуску контейнера.
- `.github/workflows/ci.yml` — CI-пайплайн для статичного аналізу коду (`ruff`/`flake8`) та валідації Docker-збірки.

## Вимоги для запуску

- [Docker](https://docs.docker.com/get-docker/) (версія 20.10+)
- [Docker Compose](https://docs.docker.com/compose/) (плагін `docker compose`)

## Локальний запуск через Docker Compose

1. Клонуйте репозиторій та перейдіть у директорію проєкту:
   ```bash
   git clone <URL_ВАШОГО_РЕПОЗИТОРІЮ>
   cd <НАЗВА_ПАПКИ_ПРОЄКТУ>
   ```

2. Зберіть образ та запустіть контейнер у фоновому режимі:
   ```bash
   docker compose up -d --build
   ```

3. Перевірте статус запущеного контейнера:
   ```bash
   docker compose ps
   ```

4. Для зупинки та видалення контейнера виконайте:
   ```bash
   docker compose down
   ```

## Перевірка ендпоінтів (Healthcheck API)

Після запуску сервіс доступний на порту `8080`.

### 1. Liveness Probe (`GET /healthz/live`)
Перевіряє життєздатність процесу застосунку:
```bash
curl -i http://localhost:8080/healthz/live
```
Очікувана відповідь (`200 OK`):
```json
{
  "status": "alive",
  "timestamp": "2026-12-10T14:00:00.000000+00:00"
}
```

### 2. Readiness Probe (`GET /healthz/ready`)
Перевіряє готовність сервісу приймати трафік:
```bash
curl -i http://localhost:8080/healthz/ready
```
Очікувана відповідь (`200 OK`):
```json
{
  "database": "not_connected_yet",
  "status": "ready",
  "timestamp": "2026-12-10T14:00:00.000000+00:00"
}
```
