# Mini-LMS — зеркало для деплоя на Vercel

Рабочий репозиторий команды: https://github.com/astr0kaiqqw/Mini-LMS. Здесь ничего не коммитить.

- `main` — копия `main` команды. Workflow `mirror.yml` в этой ветке подтягивает новые коммиты каждые 10 минут.
- Vercel деплоит `main` этого форка в продакшен.
- Обновить сразу: Actions → «Mirror main from astr0kaiqqw/Mini-LMS» → Run workflow.
- Если команда переписала историю `main` (force-push), workflow упадёт с ошибкой. Тогда на странице форка: Sync fork → Discard commits.
