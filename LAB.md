# LAB — день 3

Отчёт о выполнении домашнего задания дня 3 в рамках курса ["Интенсив по погружению в GIT"](https://slurm.io/git-intensive): построение реальной истории на ветке `main` с использованием Conventional Commits, разделение изменений через `git add -p` и публикация релиза через annotated тег `v0.1.0`.

## Содержание

- [LAB — день 3](#lab--день-3)
  - [Содержание](#содержание)
  - [Шаг 1. Initial commit](#шаг-1-initial-commit)
  - [Шаг 2. chore: .gitignore](#шаг-2-chore-gitignore)
  - [Шаг 3. feat(tasks): complete\_task](#шаг-3-feattasks-complete_task)
  - [Шаг 4. fix(tasks): валидация через add -p](#шаг-4-fixtasks-валидация-через-add--p)
  - [Шаг 5. feat(tasks): delete\_task](#шаг-5-feattasks-delete_task)
  - [Шаг 6. docs: расширенный README и LAB](#шаг-6-docs-расширенный-readme-и-lab)
  - [Релиз: тег v0.1.0](#релиз-тег-v010)
  - [Почему именно v0.1.0](#почему-именно-v010)
  - [Финальная история](#финальная-история)

## Шаг 1. Initial commit

Initial commit — добавлены стартовые файлы tasks.py и README.md

## Шаг 2. chore: .gitignore

chore — добавлен .gitignore для Python, покрывает __pycache__, *.pyc, .venv/

## Шаг 3. feat(tasks): complete_task

feat — добавлена функция complete_task, тип feat так как новая функциональность, scope tasks так как изменения в менеджере задач

## Шаг 4. fix(tasks): валидация через add -p

fix через add -p — два несвязанных изменения в tasks.py: валидация в add_task и новая функция delete_task. На первый hunk (валидация) ответили y, на второй (delete_task) — n

Скриншот интерактивной сессии `git add -p`: 

![git add -p](screenshots/03-add-p.png)

## Шаг 5. feat(tasks): delete_task

feat — оставшийся hunk с delete_task закоммитили обычным git add. Перед коммитом проверили git diff --staged

Скриншот `git diff --staged` перед коммитом:

![git diff --staged](screenshots/02-diff-staged.png)

## Шаг 6. docs: расширенный README и LAB

docs — добавлены оглавление, секции TODO/Установка/Использование и чек-лист в README.md. Создан LAB.md. Коммит сделан без -m через редактор с телом

## Релиз: тег v0.1.0

После шага 6 запушили `main`, поставили annotated тег и запушили его:

```bash
git push origin main
git tag -a v0.1.0      # многострочное сообщение через редактор
git push origin v0.1.0
```

Скриншот вывода `git show v0.1.0` (видно `tag` объект, автора, сообщение):

![git show v0.1.0](screenshots/04-show-tag.png)

Скриншот публикации тега (`git push origin v0.1.0` или страница Releases/Tags на GitHub):

![Тег запушен](screenshots/05-tag-pushed.png)

## Почему именно v0.1.0

v0.1.0 выбрана по SemVer: мажорная версия 0 означает что API нестабилен.
MINOR 1 - первый рабочий набор функций. PATCH 0 - багов не исправлялось.
Annotated тег, а не lightweight: GitHub показывает в Releases только annotated,
в annotated есть автор/дата/сообщение релиза.

## Финальная история

Скриншот ниже сделан **сразу после `git push origin v0.1.0`**, до того как был добавлен этот же `LAB.md` со скриншотами. На нём видно 6 коммитов; на последнем — `HEAD -> main, tag: v0.1.0` (тег и HEAD на одном коммите):

![git log на момент релиза v0.1.0](screenshots/01-git-log.png)

После того как я закоммитил актуализацию `LAB.md` со ссылками на скрины 1/4/5, в репозитории появился 7-й коммит. Теперь `HEAD -> main` указывает на него, а тег `v0.1.0` остался на 6-м коммите — на том же, где и был в момент релиза. Тег не двигается за веткой — это и есть его свойство, которое отличает его от ветки.

git rev-parse v0.1.0
git rev-parse HEAD
