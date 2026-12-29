# Воркшоп по автоматизации тестирования

Учебный репозиторий с автотестами REST API TODO-приложения. Участники воркшопа добавляют тесты на Python, запускают их локально и через GitHub Actions, а результаты проверок можно посмотреть в Allure-отчёте.

**Технологии:** Python 3.12, `pytest`, `requests`, `Faker`, Allure, `flake8`, GitHub Actions.

## Приложение и API

- Веб-интерфейс приложения: [Sky TODO List](https://sky-todo-list.herokuapp.com/).
- API приложения: [TODO API](https://todo-app-sky.herokuapp.com/). Этот адрес используется тестами как `BASE_URL`.

Автотесты обращаются к API напрямую и не проверяют веб-интерфейс.

## Что проверяют тесты

| Сценарий | Что проверяется | Файл |
| --- | --- | --- |
| Получение списка задач | `GET` — статус ответа `200` и список в JSON | `test/get_tasks_test.py` |
| Создание задачи | `POST` — статус `200`, совпадение названия и наличие `id` | `test/add_task_test.py` |
| Редактирование задачи | `PATCH` — изменение названия; затем тест получает задачу и проверяет новое значение | `test/edit_task_test.py` |
| Удаление задачи | `DELETE` — статус ответа `200` | `test/delete_task_test.py` |

Тесты создания и редактирования используют случайные данные из `Faker`.

## Быстрый старт

```bash
git clone https://github.com/KateStudySky/skypro_workshop_at_143.2.git
cd skypro_workshop_at_143.2
pip install -r requirements.txt
```

Запустить тесты локально:

```bash
pytest -s -v
```

Проверить стиль тестов:

```bash
flake8 test/
```

## Как добавить тест на воркшопе

1. Создать ветку в формате `фамилия_ддмм`, например:

   ```bash
   git checkout -b ivanov_2305
   ```

2. Добавить один новый тестовый файл в папку `test/`, например `test/ivanov_completed_test.py`.
3. Проверить стиль и запустить тесты командами выше.
4. Закоммитить и отправить файл в свою ветку:

   ```bash
   git add test/ivanov_completed_test.py
   git commit -m "Add test for task"
   git push -u origin ivanov_2305
   ```

5. Открыть вкладку [Actions](https://github.com/KateStudySky/skypro_workshop_at_143.2/actions), дождаться проверок и создать pull request в `main`. В описании PR приложить ссылку на запуск Actions для своей ветки.

## Правила работы

- Не изменять `.github/`, `pytest.ini`, `requirements.txt` и чужие тесты.
- Один участник — один новый файл с тестом.
- Изменения в `main` вносятся через pull request.
- Перед слиянием проверки должны пройти успешно. Чтобы GitHub технически запрещал слияние при упавших проверках, для `main` должны быть настроены обязательные проверки (required status checks).

## CI: GitHub Actions

В репозитории настроены два workflow: **Lint** и **Tests**. Они запускаются на GitHub Actions в Ubuntu с Python 3.12.

| Событие | Что запускается |
| --- | --- |
| Push в любую ветку | **Lint** — устанавливает `flake8` и проверяет `test/` |
| Pull request в `main` | **Lint** и **Tests** — проверяются стиль кода и прохождение автотестов |
| Push в `main` после слияния PR | **Tests** — тесты запускаются повторно; если они прошли, отчёт публикуется на GitHub Pages |
| Ручной запуск | Оба workflow доступны через **Actions → нужный workflow → Run workflow** |

### Этапы workflow Tests

1. Устанавливает зависимости из `requirements.txt`.
2. Запускает `pytest`. Пути и шаблоны поиска тестов настроены в `pytest.ini`; результаты Allure сохраняются в `allure-files`.
3. Формирует HTML-отчёт: `allure generate allure-files -o allure-report --clean`.
4. Загружает папку `allure-report` как артефакт запуска Actions. Артефакт хранится 7 дней; отчёт формируется и для анализа неуспешного прогона.
5. При успешном запуске на `main` публикует HTML-отчёт в ветку `gh-pages`, откуда его раздаёт GitHub Pages. Если тесты падают, артефакт запуска можно скачать, но опубликованный отчёт не обновляется.

**Последний опубликованный Allure-отчёт:** [открыть на GitHub Pages](https://katestudysky.github.io/skypro_workshop_at_143.2/).

Артефакт отдельного запуска: **Actions → Tests → нужный запуск → Artifacts → `allure-report`**.

## Полезные ссылки

- [pytest](https://docs.pytest.org/)
- [requests](https://requests.readthedocs.io/)
- [Faker](https://faker.readthedocs.io/)
- [Allure pytest](https://docs.qameta.io/allure-report/frameworks/python/pytest/)
- [flake8](https://flake8.pycqa.org/en/latest/)
- [Как создать pull request](https://docs.github.com/en/pull-requests)
- [GitHub Actions](https://docs.github.com/en/actions)
- [Защита веток](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches)
