# MONETRA — сайт бота для учёта финансов в Telegram

Лендинг с SEO-оптимизацией под органический трафик (запросы вроде «учёт финансов», «бот для учёта доходов и расходов»).

## Что сделано для SEO

- **Мета-теги:** title, description (155–160 символов), keywords, canonical, Open Graph, Twitter Card
- **Семантика:** один H1, иерархия H2/H3, секции с `aria-labelledby`, навигация с `aria-label`
- **Schema.org:** разметка типа `SoftwareApplication` для бота (категория, описание, фичи, цена 0)
- **Ключевые фразы** из ТЗ равномерно в заголовках и тексте
- **robots.txt** и **sitemap.xml** для индексации

## Запуск локально

```bash
# Python
python -m http.server 8000

# Или открой index.html в браузере (без сервера тоже работает)
```

Откройте http://localhost:8000

## Деплой на GitHub Pages

1. **Создайте репозиторий** на GitHub (например, `MonetraSite` или `monetra`).

2. **Инициализируйте Git и запушьте код** (если ещё не сделано):

   ```bash
   git init
   git add index.html styles.css robots.txt sitemap.xml README.md .gitignore
   git commit -m "MONETRA landing"
   git branch -M main
   git remote add origin https://github.com/ВАШ_USERNAME/ИМЯ_РЕПО.git
   git push -u origin main
   ```

3. **Включите GitHub Pages:** в репозитории откройте **Settings → Pages**. В блоке **Source** выберите **Deploy from a branch**, ветку **main**, папку **/ (root)**. Сохраните.

4. Через 1–2 минуты сайт будет доступен по адресу:
   - `https://ВАШ_USERNAME.github.io/ИМЯ_РЕПО/`

5. **Важно:** по умолчанию GitHub Pages отдаёт сайт из подпапки (`/ИМЯ_РЕПО/`). Чтобы ссылки и стили работали, в `index.html` лучше задать базовый путь. Если репозиторий называется `MonetraSite`, добавьте в `<head>`:
   ```html
   <base href="https://ВАШ_USERNAME.github.io/ИМЯ_РЕПО/">
   ```
   Либо создайте репозиторий с именем **`ВАШ_USERNAME.github.io`** — тогда сайт откроется по `https://ВАШ_USERNAME.github.io/` без подпапки и ничего менять не нужно.

После деплоя обновите **canonical**, **og:url** в `index.html` и **Sitemap** в `sitemap.xml` и `robots.txt` на итоговый URL сайта.

## Перед публикацией

1. **Домен:** замените `https://monetra.app/` в `index.html` (canonical, og:url), в `sitemap.xml` и `robots.txt` на ваш реальный домен.
2. **Ссылка на бота:** в `index.html` стоит `https://t.me/MonetraBot` — замените на ссылку вашего бота.
3. **Картинка для соцсетей:** положите `og-image.png` (рекомендуемый размер 1200×630) в корень сайта или обновите `og:image` в `index.html`.

## Структура

- `index.html` — единственная страница лендинга (Hero, Что решает, Как работает, Преимущества, Для кого, Поддержка, CTA)
- `styles.css` — стили
- `robots.txt`, `sitemap.xml` — для поисковиков

Поддержка в ТЗ: ссылка на `t.me/smartfin_support` уже проставлена.
