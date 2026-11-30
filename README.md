# Портфолио Павлы Маслий — статический сайт

Готов к деплою на Vercel (static). Структура: index.html + 5 кейсов + styles.css + images/.
Репозиторий уже инициализирован (ветка `main`, история есть) — ниже только публикация.

## Деплой через GitHub + Vercel

1. GitHub → New repository → имя `pavla-masliy-portfolio` → Public → Create (без README).
2. GitHub → Settings → Developer settings → Personal access tokens → **Fine-grained tokens** → Generate new token:
   Repository access → Only select repositories → `pavla-masliy-portfolio`;
   Permissions → Contents → **Read and write** → Generate. Токен показывается один раз — скопировать.
3. В терминале, из папки этого README (замените `<ЛОГИН>` на имя аккаунта GitHub):

   git remote add origin https://github.com/<ЛОГИН>/pavla-masliy-portfolio.git
   git push -u origin main

   При первом пуше GitHub спросит имя пользователя и пароль — в поле пароля вставить токен из шага 2.
   macOS сохранит его в Связке ключей, повторно вводить не нужно.
4. Vercel → Add New… → Project → Import Git Repository → выбрать репозиторий.
   Framework Preset: **Other** → Deploy.
5. Готовая ссылка появится на dashboard (вида `pavla-masliy-portfolio.vercel.app`).
   Переименовать адрес: Project Settings → General → Domains → Edit.
6. Пришлите финальный адрес ассистенту (ZCode): он подставит его в `SITE_URL` внутри
   `managment/tools/build_site.py` (сейчас там заглушка — она уходит в OG-теги и canonical) и пересоберёт сайт.

## Если правятся тексты/картинки
Правки делаются в `site_mockup/` и `assets/`, затем пересборка. Pillow лежит в отдельном окружении
вне проекта (`~/.venvs/portfolio`), поэтому команда такая:

`~/.venvs/portfolio/bin/python3 -I /Users/pavla/ZCode/portfolio-work/managment/tools/build_site.py`

далее `git add . && git commit -m … && git push` — Vercel перевыпустит сайт автоматически.
