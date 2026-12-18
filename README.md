# Учебный планер — автодеплой через GitHub Actions

[![Deploy static site](https://github.com/victarlu/site-cicd/actions/workflows/deploy.yml/badge.svg)](https://github.com/victarlu/site-cicd/actions/workflows/deploy.yml)

Статический сайт (`index.html`, `style.css`), который автоматически проверяется и публикуется на GitHub Pages при каждом push в ветку `main`.

Сайт: https://victarlu.github.io/site-cicd/

## Как работает конвейер

1. `validate` — проверка разметки `index.html` (html-validate). Ошибка в HTML останавливает деплой.
2. `deploy` — публикация сайта на GitHub Pages (`actions/deploy-pages`).
