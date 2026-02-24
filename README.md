# Foodgram — продуктовый помощник

Foodgram — это сервис, где пользователи публикуют рецепты, подписываются на авторов, добавляют рецепты в избранное и формируют список покупок для выбранных блюд.

## Основной функционал

- Регистрация и аутентификация пользователей.
- Публикация, редактирование и удаление собственных рецептов.
- Просмотр рецептов других пользователей.
- Подписка на авторов и лента рецептов избранных авторов.
- Добавление рецептов в «Избранное».
- Формирование и скачивание сводного списка продуктов для выбранных рецептов перед походом в магазин.

## Технологии

### Backend

- Python, Django, Django REST Framework.
- PostgreSQL.
- Gunicorn.
- Nginx.
- Docker и docker-compose.
- GitHub Actions для CI/CD.

### Frontend

- React (готовый frontend в папке `frontend`).
- JavaScript, HTML, CSS.

## Развёртывание в Docker

### Шаблон `.env` для backend

Создайте файл `.env` в директории `infra` (или рядом с `docker-compose.yml`) со значениями переменных окружения:

```env
DB_ENGINE=django.db.backends.postgresql
DB_NAME=postgres
POSTGRES_USER=postgres
POSTGRES_PASSWORD=postgres
DB_HOST=db
DB_PORT=5432
```

### Команды для запуска приложения

1. Клонировать репозиторий:

```bash
git clone git@github.com:ssavboy/foodgram-project-react.git
cd foodgram-project-react
```

2. Перейти в директорию `infra`:

```bash
cd infra
```

3. Запустить docker-compose:

```bash
docker-compose up -d
```

4. Создать и выполнить миграции (внутри контейнера backend):

```bash
docker-compose exec backend python manage.py makemigrations users recipes
docker-compose exec backend python manage.py migrate
```

5. Опционально подгрузить ингредиенты и теги:

```bash
docker-compose exec backend python manage.py load_data
```

6. Собрать статику:

```bash
docker-compose exec backend python manage.py collectstatic --no-input
```

После этого сайт будет доступен по адресу:

```text
http://localhost/
```

## Структура репозитория

```text
foodgram-project-react/
├── backend/        # Django backend (API, модели, админка, команды)
├── frontend/       # React frontend
├── infra/          # docker-compose, конфигурация контейнеров
├── docs/           # документация
├── data/           # вспомогательные данные (ингредиенты и т.п.)
├── requirements.txt
├── setup.cfg
└── README.md
```

## Пример использования

- Зарегистрируйтесь и войдите в систему.
- Создайте рецепт, указав ингредиенты, теги и описание.
- Добавьте рецепты в избранное и корзину покупок.
- Сформируйте и скачайте список продуктов для выбранных рецептов.
