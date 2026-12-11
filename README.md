# Experiment template / Шаблон эксперимента

Template repository for experiments with [GitHub Delivery Engine](https://github.com/sa-teach/github-delivery-engine).
Each experiment run gets its own repository created from this template.

Шаблон для экспериментов с [GitHub Delivery Engine](https://github.com/sa-teach/github-delivery-engine).
Каждый прогон эксперимента — отдельный репозиторий, созданный из этого шаблона.

## Как устроен CI

- Обязательная проверка одна: `ci` (`.github/workflows/ci.yml`).
- Длительность «сборки» — переменная `CI_SLEEP_SECONDS`
  (Settings → Secrets and variables → Actions → Variables), по умолчанию 20 с.
- Красный CI: любой файл в `work/`, содержащий строку `CI-FAIL`.
- Каждая задача пишет в свой файл `work/<id>.txt`, поэтому задачи не мешают друг другу.
- Правила ветки для импорта: `.lab/ruleset.json`.

## Журнал эксперимента

Заполняется в репозитории каждого прогона. Гипотеза записывается до запуска.

| Поле | Значение |
|---|---|
| Сценарий | |
| Запуск (дата, время, часовой пояс) | |
| Версия движка (коммит) | |
| Задач / доля красного CI / доля конфликтов | |
| Правила ветки (strict, merge queue) | |
| `CI_SLEEP_SECONDS` | |

### Гипотеза (до запуска)

### Что произошло

### Что удивило
