# Keitaro Wrapper

Веб-обёртка над рекламным трекером [Keitaro](https://keitaro.io): создание кампаний с двумя потоками и редактор офферов.

<p>
  <img src="https://img.shields.io/badge/status-completed-brightgreen?style=for-the-badge" alt="Status" />
  <img src="https://img.shields.io/github/actions/workflow/status/blinkopec/keitaro-wrapper/ci.yml?branch=master&style=for-the-badge&label=CI" alt="CI" />
  <img src="https://img.shields.io/github/issues/blinkopec/keitaro-wrapper?style=for-the-badge" alt="Open issues" />
  <img src="https://img.shields.io/github/last-commit/blinkopec/keitaro-wrapper?style=for-the-badge" alt="Last commit" />
</p>

<p>
  <img src="https://img.shields.io/badge/Python-3.11+-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/uv-DE5FE9?style=for-the-badge&logo=uv&logoColor=white" alt="uv" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker" />
  <img src="https://img.shields.io/badge/Ruff-D7FF64?style=for-the-badge&logo=ruff&logoColor=black" alt="Ruff" />
  <img src="https://img.shields.io/badge/Pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white" alt="Pytest" />
</p>

## Возможности

- **Создание кампаний** — название, гео-код страны и ID оффера; кампания создаётся сразу с двумя потоками
- **Редактор офферов** — просмотр потоков кампании, удаление офферов с автоматическим пересчётом долей до 100%
- **Веб-интерфейс** — две страницы на статике, без сборки и сборщиков
- **REST API** — документация Swagger и ReDoc
- **Тесты** — 61 тест на логику, HTTP-клиент и пересчёт долей

## Стек

| Слой | Технологии |
| --- | --- |
| Backend | Python 3.11+, FastAPI, httpx, pydantic-settings |
| Frontend | HTML, CSS, Vanilla JavaScript (статика внутри бэкенда) |
| Инфраструктура | Docker, Docker Compose, uv |
| Качество | ruff (E, W, F, I, B, UP, RUF, ANN), pytest, GitHub Actions |

## Архитектура

```
Клиент (браузер)
      │  HTML + fetch
      ▼
FastAPI  ──►  /api/v1/*  ──►  KeitaroClient  ──►  Keitaro Admin API
   │                              (httpx)
   └──►  /static  ──►  index.html, edit.html
```

Своего хранилища нет: источник данных — Keitaro. Бэкенд проксирует запросы и валидирует данные через Pydantic-схемы.

## Структура проекта

```
backend/
├── app/
│   ├── main.py                 точка входа, lifespan, обработка ошибок, монтирование статики
│   ├── config.py               настройки из .env
│   ├── api/
│   │   ├── main.py             сборка роутеров
│   │   └── routes/
│   │       ├── campaigns.py    создание и чтение кампаний
│   │       ├── offers.py       список офферов
│   │       ├── streams.py      управление офферами в потоке
│   │       └── health.py       health-check
│   ├── services/
│   │   ├── keitaro.py          асинхронный HTTP-клиент и исключения
│   │   ├── deps.py             FastAPI-зависимости
│   │   ├── schemas.py          Pydantic-схемы и билдеры потоков
│   │   ├── campaigns.py        создание кампании с двумя потоками
│   │   └── streams.py          пересчёт долей офферов
│   └── static/
│       ├── index.html          страница создания кампании
│       ├── edit.html           редактор кампании
│       ├── common.js           работа с API, тосты, утилиты
│       └── style.css           стили
├── tests/                      61 тест
├── Dockerfile
├── pyproject.toml
└── uv.lock
compose.yml                     запуск контейнера
compose.override.yml            hot-reload для разработки
docs/keitaro-api-notes.md       результаты разведки Keitaro API
```

## Запуск через Docker

### Подготовка

Скопируйте шаблон окружения и заполните ключ:

```bash
cp .env.example .env
```

В `.env` укажите `KEITARO_API_KEY` — ключ берётся в Keitaro: **Профиль → API ключи**.

### Запуск

```bash
docker compose up --build
```

Приложение доступно по адресу **http://localhost:8000**:

| Страница | Адрес |
| --- | --- |
| Создание кампании | http://localhost:8000/ |
| Редактор | http://localhost:8000/edit.html |
| Swagger | http://localhost:8000/docs |
| ReDoc | http://localhost:8000/redoc |

Команда `docker compose up` использует `compose.override.yml`: код монтируется внутрь контейнера, uvicorn перезапускается при изменениях.

### Остановка

```bash
docker compose down
```

## Запуск без Docker

Требуется [uv](https://docs.astral.sh/uv/) и Python 3.11+.

```bash
cd backend
uv sync
uv run fastapi run
```

Сервер стартует на http://localhost:8000. Для разработки с автоперезагрузкой:

```bash
uv run fastapi dev
```

## Разработка

### Тесты

```bash
cd backend
uv run pytest
```

Тесты не обращаются к настоящему Keitaro: HTTP-запросы замоканы через `respx`.

### Линтер и форматирование

```bash
cd backend
uv run ruff check .
uv run ruff format .
```

### Проверка типов

Все функции аннотированы, правило `ANN` включено в ruff.

## API

Базовая точка: `/api/v1`.

| Метод | Путь | Описание |
| --- | --- | --- |
| `GET` | `/health-check` | Проверка доступности |
| `GET` | `/campaigns/` | Список кампаний |
| `POST` | `/campaigns/` | Создать кампанию с двумя потоками |
| `GET` | `/campaigns/{campaign_id}` | Кампания с потоками и офферами |
| `GET` | `/offers/` | Список офферов |
| `POST` | `/campaigns/{campaign_id}/streams/{stream_id}/offers` | Добавить оффер в поток |
| `DELETE` | `/campaigns/{campaign_id}/streams/{stream_id}/offers/{offer_id}` | Удалить оффер из потока |

### Создание кампании

```bash
curl -X POST http://localhost:8000/api/v1/campaigns/ \
  -H "Content-Type: application/json" \
  -d '{"geo": "MX", "offer_id": 18813}'
```

Ответ:

```json
{
  "id": 216828,
  "name": "test_sinelnikov_campaign20261120125551",
  "alias": "test_sinelnikov_campaign20261120125551",
  "state": "active",
  "group_id": 10332,
  "domain_id": 1813,
  "traffic_source_id": 836,
  "domain": "https://kylovoa.com/"
}
```

Кампания создаётся с двумя потоками:

1. **Поток 1** (`position=1`, `schema=redirect`) — посетители из указанной страны перенаправляются на `https://google.com`
2. **Поток 2** (`position=2`, `schema=landings`) — все остальные отправляются на выбранный оффер

### Пересчёт долей офферов

При добавлении и удалении оффера доли пересчитываются так, чтобы сумма всегда была равна 100:

| Было | Действие | Стало |
| --- | --- | --- |
| `34 + 33 + 33` | удалить оффер с долей 33 | `50 + 50` |
| `50 + 50` | удалить оффер | `100` |
| `100` | добавить оффер | `50 + 50` |

## Переменные окружения

Файл `.env` в корне проекта.

| Переменная | Обязательна | Описание |
| --- | --- | --- |
| `PROJECT_NAME` | нет | Название приложения |
| `KEITARO_API_URL` | да | Адрес Keitaro, например `https://tlgk.host` |
| `KEITARO_API_KEY` | да | Ключ Admin API из Keitaro |
| `KEITARO_DEFAULT_DOMAIN_ID` | да | ID домена, к которому привязывается новая кампания |
| `KEITARO_DEFAULT_GROUP_ID` | да | ID группы кампаний |
| `KEITARO_DEFAULT_SOURCE_ID` | да | ID источника трафика |

Значения по умолчанию для последних трёх соответствуют тестовому инстансу.

## Нюансы реализации

- Добавление офферов доступно только в потоках со схемой `landings`. Потоки `redirect` отправляют трафик на URL — Keitaro не сохраняет в них офферы.
- Имя кампании формируется автоматически по шаблону `test_sinelnikov_campaign{YYYYMMDDHHMMSS}`. Количество в названии не подошло: Keitaro запрещает повторное использование имён удалённых кампаний, а архив через API недоступен.
- Изменение списка офферов выполняется через `PUT /streams/{id}`: отдельного эндпоинта для управления одним оффером в Keitaro нет.
- Статика отдаётся с заголовком `Cache-Control: no-store`, чтобы правки интерфейса применялись без очистки кэша браузера.

## План работ

| Этап | Задачи |
| --- | --- |
| [M1. Инфраструктура](https://github.com/blinkopec/keitaro-wrapper/milestone/1) | [![M1](https://img.shields.io/github/milestones/progress/blinkopec/keitaro-wrapper/1?style=flat-square&label=%20)](https://github.com/blinkopec/keitaro-wrapper/milestone/1) |
| [M2. Интеграция с Keitaro API](https://github.com/blinkopec/keitaro-wrapper/milestone/2) | [![M2](https://img.shields.io/github/milestones/progress/blinkopec/keitaro-wrapper/2?style=flat-square&label=%20)](https://github.com/blinkopec/keitaro-wrapper/milestone/2) |
| [M3. Создаватель кампаний](https://github.com/blinkopec/keitaro-wrapper/milestone/3) | [![M3](https://img.shields.io/github/milestones/progress/blinkopec/keitaro-wrapper/3?style=flat-square&label=%20)](https://github.com/blinkopec/keitaro-wrapper/milestone/3) |
| [M4. Редактор офферов](https://github.com/blinkopec/keitaro-wrapper/milestone/4) | [![M4](https://img.shields.io/github/milestones/progress/blinkopec/keitaro-wrapper/4?style=flat-square&label=%20)](https://github.com/blinkopec/keitaro-wrapper/milestone/4) |

Все задачи — в [GitHub Project](https://github.com/users/blinkopec/projects/3).

## Лицензия

См. [LICENSE](LICENSE).
