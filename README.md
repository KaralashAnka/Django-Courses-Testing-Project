# Django Courses Testing Project

Проект для тестирования Django-приложения с курсами и студентами.

## Структура проекта

```
PythonProject6/
├── courses/                    # Основные настройки проекта
│   ├── __init__.py
│   ├── settings.py            # Настройки Django
│   ├── urls.py                # Главные URL-маршруты
│   ├── wsgi.py
│   └── asgi.py
├── students/                   # Приложение студентов и курсов
│   ├── __init__.py
│   ├── models.py              # Модели Student и Course
│   ├── serializers.py         # Сериализаторы DRF
│   ├── views.py               # ViewSets
│   ├── urls.py                # URL-маршруты приложения
│   ├── admin.py               # Настройки админки
│   └── apps.py
├── tests/                      # Тесты
│   ├── __init__.py
│   └── students/
│       ├── __init__.py
│       └── test_courses_api.py  # Тесты API курсов
├── manage.py                   # Управление Django
├── pytest.ini                  # Конфигурация pytest
└── requirements-dev.txt        # Зависимости

```

## Установка и запуск

### 1. Установите зависимости

```bash
pip install -r requirements-dev.txt
```

### 2. Примените миграции

```bash
python manage.py migrate
```

### 3. (Опционально) Создайте суперпользователя

```bash
python manage.py createsuperuser
```

### 4. Запустите тесты

```bash
pytest
```

или с более подробным выводом:

```bash
pytest -v
```

или для запуска конкретного теста:

```bash
pytest tests/students/test_courses_api.py::test_create_course_success
```

## Описание тестов

### Основные тест-кейсы:

1. **test_get_course_retrieve** - Получение одного курса по ID (retrieve)
2. **test_get_courses_list** - Получение списка всех курсов (list)
3. **test_filter_courses_by_id** - Фильтрация курсов по ID
4. **test_filter_courses_by_name** - Фильтрация курсов по названию
5. **test_create_course_success** - Успешное создание курса
6. **test_update_course_success** - Успешное обновление курса
7. **test_delete_course_success** - Успешное удаление курса

### Дополнительное задание:

8. **test_max_students_per_course** - Параметризованный тест для проверки ограничения на максимальное количество студентов (19, 20, 21)

## API Endpoints

- `GET /api/v1/courses/` - Список курсов
- `POST /api/v1/courses/` - Создание курса
- `GET /api/v1/courses/{id}/` - Получение курса
- `PUT /api/v1/courses/{id}/` - Полное обновление курса
- `PATCH /api/v1/courses/{id}/` - Частичное обновление курса
- `DELETE /api/v1/courses/{id}/` - Удаление курса

- `GET /api/v1/students/` - Список студентов
- `POST /api/v1/students/` - Создание студента
- `GET /api/v1/students/{id}/` - Получение студента
- `PUT /api/v1/students/{id}/` - Полное обновление студента
- `PATCH /api/v1/students/{id}/` - Частичное обновление студента
- `DELETE /api/v1/students/{id}/` - Удаление студента

## Фильтрация

Вы можете фильтровать курсы:
- По ID: `/api/v1/courses/?id=1`
- По названию: `/api/v1/courses/?name=Python`

## Запуск сервера разработки

```bash
python manage.py runserver
```

Сервер будет доступен по адресу: http://127.0.0.1:8000/

Для создания данных используйте DRF API:

Создать студента:

http://127.0.0.1:8000/api/v1/students/

Заполните форму внизу страницы

POST


Создать курс:

http://127.0.0.1:8000/api/v1/courses/

Введите название курса

POST


Привязать студентов к курсу:

http://127.0.0.1:8000/api/v1/courses/1/

Выберите метод PATCH

Введите: {"student_ids": [1, 2, 3]}

PATCH
## Администрирование

Админ-панель доступна по адресу: http://127.0.0.1:8000/admin/

## Используемые технологии

- Django 4.2+
- Django REST Framework 3.14+
- pytest 7.4+
- pytest-django 4.5+
- model-bakery 1.12+
- SQLite (для разработки)

## Примечания

- Все тесты используют декоратор `@pytest.mark.django_db`
- Для фабрик используется библиотека `model-bakery`
- Максимальное количество студентов на курсе: 20 (настраивается в `settings.MAX_STUDENTS_PER_COURSE`)

## ⚠️ Проблема с админкой Django

### Причина:
Баг несовместимости Django 4.2.27 с Python 3.14. Любые виджеты для ManyToMany полей вызывают ошибку:
```
'super' object has no attribute 'dicts' and no __dict__ for setting new attributes
```

