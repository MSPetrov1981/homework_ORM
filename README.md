Django Todo Application
Простое веб-приложение для управления задачами, созданное на Django. Этот проект демонстрирует основные концепции работы с Django ORM, включая создание моделей, миграции и CRUD-операции.

 Функциональности
Создание, просмотр, редактирование и удаление задач
Отметка задач как выполненных
Хранение описания задач и времени создания
Административный интерфейс для управления задачами

 Технологии
Python 3.x
Django 4.x
SQLite (база данных по умолчанию)
Django ORM

 Установка и запуск
Предварительные требования
Убедитесь, что на вашем компьютере установлен Python 3.x и pip.

1: Клонирование репозитория :
git clone <URL-репозитория>
cd django-todo-app

2: Создание виртуального окружения
python -m venv venv
venv\Scripts\activate     # Для Windows

3: Установка зависимостей
pip install django

4: Настройка базы данных
# Создание миграций
python manage.py makemigrations
# Применение миграций
python manage.py migrate

4: Запуск сервера
python manage.py runserver
Приложение будет доступно по адресу: http://127.0.0.1:8000/
 
 
 Структура проекта
 django-todo-app/
├── django/                 # Главная конфигурация проекта
│   ├── __init__.py
│   ├── settings.py         # Настройки проекта
│   ├── urls.py            # Главные URL-маршруты
│   └── wsgi.py
├── todo/                   # Приложение для управления задачами
│   ├── migrations/         # Файлы миграций базы данных
│   ├── __init__.py
│   ├── admin.py           # Регистрация моделей в админке
│   ├── apps.py
│   ├── models.py          # Модель Task
│   ├── tests.py
│   ├── urls.py            # URL-маршруты приложения
│   └── views.py           # Представления приложения
├── db.sqlite3             # База данных SQLite
└── manage.py              # Утилита управления Django

Модель данных
Модель Task

Поле	          Тип	                    Описание
title	       CharField	         Заголовок задачи (макс. 200 символов)
description	   TextField	         Подробное описание задачи
completed	   BooleanField	         Статус выполнения (по умолчанию False)
created_at	   DateTimeField	     Дата и время создания (автоматически)

Работа с ORM:
Создание задач:
from todo.models import Task

# Создание новой задачи
task = Task.objects.create(
    title="Изучить Django ORM",
    description="Освоить основные операции с моделями"
)
Чтение задач:
# Получить все задачи
all_tasks = Task.objects.all()

# Получить выполненные задачи
completed_tasks = Task.objects.filter(completed=True)

# Получить задачу по ID
task = Task.objects.get(id=1)

Обновление задач:
# Отметить задачу как выполненную
task = Task.objects.get(id=1)
task.completed = True
task.save()

Удаление задач:
# Удалить задачу
task = Task.objects.get(id=1)
task.delete()

Работа с Django Shell:
python manage.py shell

Пример использования в shell:
from todo.models import Task

# Создание тестовых данных
Task.objects.create(title="Тестовая задача 1", description="Описание 1")
Task.objects.create(title="Тестовая задача 2", description="Описание 2")

# Проверка создания
print(Task.objects.count())  # Должно вернуть 2

 Что демонстрирует этот проект
Создание проекта Django - настройка базовой структуры
Создание приложений - модульная архитектура Django
Работа с моделями - определение структуры данных
Миграции базы данных - управление изменениями схемы БД
Django ORM - объектно-реляционное отображение
CRUD-операции - создание, чтение, обновление, удаление
Административный интерфейс - встроенная панель управления