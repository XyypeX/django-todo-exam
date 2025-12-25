# TODO-лист на Django

## Описание проекта
Простое веб-приложение TODO-лист на Django с полной CRUD-функциональностью. Позволяет пользователям создавать, просматривать, обновлять и удалять задачи.

## Установка и запуск

1. **Клонирование репозитория:**
git clone https://github.com/YOUR_USERNAME/django-todo-exam.git
cd django-todo-exam

2. **Установка зависимостей:**
pip install -r requirements.txt

3. **Настройка базы данных:**
python manage.py migrate

4. **Запуск сервера:**
python manage.py runserver

5. **Открытие в браузере:**
http://localhost:8000

## Функциональность
- Создание задач — форма для добавления новых задач
- Просмотр задач — список всех задач с деталями
- Редактирование задач — обновление существующих задач
- Удаление задач — подтверждение перед удалением
- Статус выполнения — отметка о завершении задачи

## Модель Task
title = models.CharField(max_length=200)        # заголовок задачи
description = models.TextField(blank=True)      # описание задачи  
created_at = models.DateTimeField(auto_now_add=True)  # дата создания
completed = models.BooleanField(default=False)  # статус выполнения

## Структура коммитов
- init — Инициализация проекта с Django
- django-setup — Настройка Django проекта и приложения
- models-migrations — Добавление моделей и использование миграций
- final — Финальный результат с полным CRUD

## Технологии
- Python 3.10
- Django 5.2.9
- SQLite
- Django ModelForms
- HTML шаблоны

## Автор
Проект выполнен в рамках экзаменационного задания.
