# Портфолио Павлы Маслий — статический сайт

Готов к деплою на Vercel (static). Структура: index.html + 5 кейсов + styles.css + images/.

## Деплой через GitHub + Vercel

1. GitHub → New repository → имя `pavla-masliy-portfolio` → Public → Create (без README).
2. В терминале, из папки этого README:

   git init -b main
   git add .
   git commit -m "portfolio site"
   git remote add origin git@github.com:<ВАШ_ЛОГИН>/pavla-masliy-portfolio.git
   git push -u origin main

3. Vercel → Add New… → Project → Import Git Repository → выбрать репозиторий.
   Framework Preset: **Other** → Deploy.
4. Готовая ссылка появится на dashboard (вида `pavla-masliy-portfolio.vercel.app`).
   Переименовать адрес: Project Settings → General → Domains → Edit.

## Если правятся тексты/картинки
Правки делаются в `site_mockup/` и `assets/`, затем пересборка:
`python3 -I managment/tools/build_site.py` и `git add . && git commit -m … && git push`
— Vercel перевыпустит сайт автоматически.
