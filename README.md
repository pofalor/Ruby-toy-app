# Ruby Toy App

Учебное приложение на Ruby on Rails 8 — микроблог с пользователями и короткими постами (микропостами). Проект создан для знакомства с базовыми возможностями Rails: моделями, ассоциациями, валидациями и REST-ресурсами.

## Стек

- **Ruby** 3.4.6
- **Rails** ~> 8.0.2
- **SQLite** — база данных
- **Puma** — веб-сервер
- **Hotwire** (Turbo + Stimulus) и **Propshaft** — фронтенд
- **Solid Cache / Solid Queue / Solid Cable** — кэш, фоновые задачи и Action Cable поверх базы данных
- **Kamal** и **Thruster** — деплой в Docker-контейнере

## Модели

### User
| Поле  | Тип    |
|-------|--------|
| name  | string |
| email | string |

- `has_many :microposts`
- Валидации: `name` и `email` обязательны

### Micropost
| Поле    | Тип     |
|---------|---------|
| content | text    |
| user_id | integer |

- `belongs_to :user`
- Валидации: `content` обязателен, максимум 140 символов

## Маршруты

Стандартные REST-ресурсы:

- `/users` — CRUD для пользователей
- `/microposts` — CRUD для микропостов
- `/up` — health check (200, если приложение запускается без ошибок)

## Запуск

```bash
# Установить зависимости
bundle install

# Подготовить базу данных
bin/rails db:prepare

# Запустить сервер
bin/rails server
```

Приложение будет доступно на http://localhost:3000.

## Тесты

```bash
# Юнит- и интеграционные тесты
bin/rails test

# Системные тесты (требуется Chrome)
bin/rails test:system
```

## Линтеры и безопасность

```bash
# Стиль кода (RuboCop, конфигурация rails-omakase)
bin/rubocop

# Статический анализ безопасности
bin/brakeman

# Аудит JavaScript-зависимостей
bin/importmap audit
```

Эти же проверки выполняются в CI (GitHub Actions) на каждый push в `main` и pull request.

## Деплой

Проект содержит `Dockerfile` и настроен для деплоя через [Kamal](https://kamal-deploy.org):

```bash
bin/kamal setup   # первичная настройка сервера
bin/kamal deploy  # деплой
```
