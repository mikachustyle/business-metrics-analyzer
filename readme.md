# Business Metrics Analyzer

Учебный проект по дисциплине «Проектирование и разработка бизнесориентированного программного обеспечения».

## Бизнес-задача

Расчёт и визуализация ключевых показателей эффективности (KPI)
предприятия.

## Стек

* Python 3.10+
* pandas
* matplotlib

## Запуск

python -m venv .venv
source .venv/bin/activate # или .venv\\Scripts\\activate для
Windows
pip install -r requirements.txt
python main.py

## Пример бизнес-задачи

Компания хранит ежемесячные данные о выручке по подразделениям.
Приложение помогает быстро увидеть среднюю выручку и рассчитать
рентабельность отдельных направлений бизнеса без ручных расчётов в Excel.

## Планируемые метрики

* Средняя выручка за период
* Рентабельность по направлениям
* Динамика выручки месяц к месяцу

Автор
Студент группы Б1123-38.03.05ба(1), ФИО Логинов Михаил.






## ПЗ № 5 — база данных

Автор: Михаил Логинов. [Схема и ER-диаграмма](docs/database/schema.md), [протокол 22 тестов](docs/database/test_results.txt), [результаты запросов](docs/database/query_results.json), [презентация с заметками](docs/database/pz05_presentation.pptx), [полный текст выступления](docs/database/speaker_notes.md), [контрольные вопросы](docs/database/control_questions.md).

Python 3.10+, SQLite 3.35+. Из корня проекта, в отдельном окружении:

```console
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install -r requirements-db.lock.txt
python -m alembic upgrade head
python scripts/seed_data.py
python scripts/demo_queries.py
python -m pytest -v
```

В VS Code откройте корневую папку и выберите Python из .venv. Пакеты requirements-db.lock.txt относятся к БД; старые зависимости консольного main.py сохранены в requirements.txt. Для запуска прежнего main.py также установите его зависимости.

Для повторного наполнения: `python scripts/reset_db.py --yes`, затем seed_data.py. Очистка удаляет учебные записи, сохраняя схему и ревизию. Полный `alembic downgrade base` удаляет таблицы и данные. Файлы БД и .env исключены из Git. PostgreSQL задаётся DATABASE_URL и требует отдельного драйвера; фактическая проверка выполнена на SQLite.

## ПЗ № 6 — бизнес-логика, вариант Б

[Инструкция запуска и материалы](docs/services/README.md). Реализованы CRUD Sale/Product/KpiMetric и менеджера, Repository, Unit of Work, валидация, расчёт KPI, импорт без дублей, клиент курсов валют и FastAPI BackgroundTasks со статусами.

Быстрый запуск подготовленного окружения: `start_api.cmd`. Swagger: http://127.0.0.1:8000/docs. Для нового окружения установите `requirements-business.lock.txt`; этот файл содержит проверенные версии API и тестов без старых графических зависимостей main.py.

[Презентация с заметками](docs/services/pz06_presentation.pptx), [протокол pytest с покрытием](docs/services/test_results.txt), [реальные HTTP-проверки](docs/services/api_demo_results.json), [сравнение async](docs/services/async_vs_sync.md), [контрольные вопросы](docs/services/control_questions.md).
