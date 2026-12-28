# Лабораторная: сквозной пайплайн — от коммита до деплоя

Репозиторий: https://github.com/kremneve895-cpu/pipeline-lab

## Что сделано (lesson1)

### Шаг 1. Локальный прогон
- `ruff check app` — без ошибок
- `pytest app/tests -v` — `3 passed`
- `GET /` → `{"service":"demo-app","version":"dev"}`
- `GET /health` → `{"status":"ok"}`

### Шаг 2. CI: lint + test
Workflow `.github/workflows/ci.yml`, джоба `lint-test` — зелёная.

### Шаг 3. Сборка Docker-образа в CI
Джоба `docker`: `docker build --build-arg APP_VERSION=${{ github.sha }}`.

### Шаг 4. Trivy: сканируем и чиним
- Первый прогон (`ci #1`, коммит `db7681c`) — упал на `Scan image with Trivy`.
  Базовый образ `python:3.8-slim`, найдены CRITICAL: libssl3, openssl, perl, zlib1g.
  CVE: CVE-2026-31789, CVE-2026-13221, CVE-2026-42496, CVE-2026-8376, CVE-2023-45853.
  Лог: `docs/trivy-failed.log`
- Починка: `FROM python:3.8-slim` → `FROM python:3.12-slim` (коммит `de18609`).
- Второй прогон (`ci #2`, коммит `de18609`) — зелёный.

### Шаг 5. Публикация образа в GHCR
- Пакет: https://github.com/kremneve895-cpu/pipeline-lab/pkgs/container/pipeline-lab
- Теги: `latest` и `de186098b11d51445da0849f36fbe60f13921f20`
- Видимость: Public

## Не завершено (в процессе)

### Шаг 6. Artifactory/JCR: remote + virtual
- JCR (`artifactory-jcr` + `postgres`) поднят, порты 8081/8082 проброшены, health = HEALTHY.
- Осталось: remote `docker-ghcr` (URL https://ghcr.io), virtual `docker` (Include: docker-ghcr),
  `docker pull localhost:8081/docker/kremneve895-cpu/pipeline-lab:latest`.
- Блокер: вход в UI `http://localhost:8082` (admin) — rate-limit после неудачных попыток пароля.

### Шаг 7. Деплой
- `templates/docker-compose.deploy.yml` подготовлен.
- Осталось после шага 6: `docker compose -f docker-compose.deploy.yml up -d`, `curl localhost:8080/health`.

## Не начато (lesson2)
task01…task08 — не выполнялись.
