# Task Manager

> Минимальный CLI-менеджер задач. Учебный проект курса Git Bootcamp, День 3.

## Оглавление

- [О проекте](#о-проекте)
- [Установка](#установка)
- [Использование](#использование)
- [TODO](#todo)

## О проекте

Учебный менеджер задач на Python для отработки навыков Git:
Conventional Commits, git add -p, теги и SemVer.

<details>
<summary>Подробнее о стеке</summary>

- **Python 3** — основной язык
- **Git** — контроль версий
- Документация: [Keep a Changelog](https://keepachangelog.com)

</details>

## Установка

```bash
git clone git@github.com:aud1tore4/git-bootcamp-day-3.git
cd git-bootcamp-day-3
python3 tasks.py
```

### Требования

- Python 3.8+
- Git 2.x

## Использование

```python
from tasks import add_task, list_tasks, complete_task, delete_task

add_task("Изучить Git")
list_tasks()
complete_task(1)
delete_task(1)
```

## TODO

- [x] Добавление задач с валидацией
- [x] Просмотр списка задач
- [x] Завершение задачи по индексу
- [x] Удаление задачи по индексу
- [ ] Сохранение задач в файл
- [ ] Веб-интерфейс
