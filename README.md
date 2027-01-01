# Kittygram — сервис для публикации фотографий котиков

## Бейдж со статусом последнего прогона
[![Kittygram workflow](https://github.com/AADrachuk/kittygram_final/actions/workflows/main.yml/badge.svg)](https://github.com/AADrachuk/kittygram_final/actions/workflows/main.yml)

## Описание проекта
Каждый пользователь может зарегистрировать страницу со своим профилем и публиковать карточки своих котиков с указанием имени, фотографии, категории цвета и отличительных особенностей (достижений).

Проект доступен по адресу: https://mytesthost2.hopto.org/

## Функциональность
- регистрация и авторизация пользователей через токен;
- создание, редактирование и удаление карточек котов;
- просмотр карточки любого кота с фотографиями и отличительными особенностями;
- добавление карточек в избранное;
- панель администратора для управления содеражнием сервиса.

## Стек использованных технологий
- Бэкенд: Python 3.10.12, Django 4.2, Django REST Framework 5.1.1, PostgreSQL;
- Фронтенд: React;
- Серверная часть: Docker, docker compose, gunicorn, Nginx;
- CI/CD: GitHub Actions, тесты запускаются на каждый пуш, автоматический деплой на сервер при пуше в main, уведомление об успешном деплое в Телеграм.

## Как развернуть проект
`docker compose -f docker-compose.production.yml up -d`
`docker compose -f docker-compose.production.yml exec backend python manage.py migrate`
`docker compose -f docker-compose.production.yml exec backend python manage.py collectstatic --no-input`

## Как заполнить env
```
SECRET_KEY=секретный Django (генерируется get_random_secret_key() из django.core.management.utils)
DEBUG=False
ALLOWED_HOSTS=localhost,127.0.0.1,mytesthost2.hopto.org

POSTGRES_USER=django_user
POSTGRES_PASSWORD=пароль
POSTGRES_DB=django
DB_HOST=db
DB_PORT=5432
```

## Автор 
[AADrachuk](https://github.com/AADrachuk)
