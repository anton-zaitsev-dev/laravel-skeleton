# Инструкция по инициализации Laravel проекта с Docker

Данная инструкция описывает структуру и процесс инициализации окружения для Laravel проекта.

## Структура проекта
- `docker/` — содержит все конфигурационные файлы Docker.
  - `php/Dockerfile` — образ PHP 8.4 с необходимыми расширениями.
  - `nginx/default.conf` — конфигурация Nginx для домена `resume-refactor.local`.
  - `docker-compose.yml` — описание всех сервисов.
- `application/` — исходный код Laravel приложения.
  - `Makefile` — команды для удобного управления проектом.

## Используемые технологии
- **PHP 8.4 FPM** (с расширениями pdo_pgsql, redis, zip, gd и др.)
- **Nginx** (alpine)
- **PostgreSQL 15**
- **Valkey** (современная альтернатива Redis)
- **Composer & Node.js 22**
- **Laravel 12**
- **Cron** (отдельный контейнер для планировщика задач)
- **Worker** (отдельный контейнер для обработки очередей)

## Как развернуть подобный проект

1. **Создание структуры:**
   ```bash
   mkdir -p docker/php docker/nginx application
   ```

2. **Настройка Docker:**
   Создайте `Dockerfile` в `docker/php/` и `default.conf` в `docker/nginx/`. Оформите `docker-compose.yml` в папке `docker/`.

3. **Запуск контейнеров:**
   ```bash
   cd docker && docker compose up -d --build
   ```

4. **Установка Laravel:**
   ```bash
   docker exec resume-app composer create-project laravel/laravel .
   ```

5. **Конфигурация .env:**
   В папке `application/.env` укажите параметры подключения:
   - `DB_HOST=db`, `DB_CONNECTION=pgsql`, `DB_DATABASE=resume_db`, `DB_USERNAME=resume_db`, `DB_PASSWORD=password`
   - `REDIS_HOST=valkey`
   - `APP_URL=http://resume-refactor.local`

6. **Настройка локального домена:**
   Добавьте в `/etc/hosts` (на хостовой машине):
   ```text
   127.0.0.1 resume-refactor.local
   ```

7. **Использование Makefile:**
   Для удобства используйте `make` команды из папки `application`.

## Основные команды (Makefile)
- `make up` — запуск всех контейнеров.
- `make down` — остановка и удаление контейнеров.
- `make shell` — доступ к терминалу контейнера `app`.
- `make migrate` — запуск миграций.
- `make install` — полная установка зависимостей (composer, npm).
- `make build` — пересборка контейнеров.
