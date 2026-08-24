# Электрик → промышленная автоматика — сайт программы

Статический сайт на [MkDocs](https://www.mkdocs.org/) + [Material](https://squidfunk.github.io/mkdocs-material/) с чек-листами по неделям, готов к бесплатному размещению на GitHub Pages.

## Локальный просмотр

```bash
pip install mkdocs-material
mkdocs serve
```

Открой http://127.0.0.1:8000 — сайт с live-reload при правке .md файлов.

## Публикация на GitHub Pages (бесплатно)

1. Создай новый **публичный** репозиторий на GitHub, например `plc-course`.
2. В этой папке:
   ```bash
   git init
   git add .
   git commit -m "Первая версия программы обучения"
   git branch -M main
   git remote add origin https://github.com/ТВОЙ_ЛОГИН/plc-course.git
   git push -u origin main
   ```
3. В настройках репозитория: **Settings → Pages → Source → Deploy from a branch → `gh-pages` / root**.
   (Ветка `gh-pages` создастся автоматически после первого прогона workflow ниже — просто подожди 1-2 минуты после пуша.)
4. Сайт появится по адресу `https://ТВОЙ_ЛОГИН.github.io/plc-course/`.

Файл `.github/workflows/deploy.yml` уже настроен — при каждом `git push` в `main` сайт будет автоматически пересобираться и публиковаться.

## Структура

```
docs/
  index.md         — главная, общий чек-лист и карта программы
  month-1.md ... month-6.md — план по месяцам и неделям
  ai-and-code.md    — как использовать ИИ и когда подключать Claude Code
mkdocs.yml          — конфигурация темы и навигации
```

Чтобы отмечать прогресс — просто меняй `- [ ]` на `- [x]` в нужном .md файле и делай commit + push.
