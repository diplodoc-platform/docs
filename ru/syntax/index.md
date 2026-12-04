# Синтаксис

Diplodoc использует синтаксис **Yandex Flavored Markdown (YFM)** — диалект Markdown с дополнительным набором инструментов для трансформации Markdown в HTML и сборки документационных проектов.

Особенности:

* Совместимость со стандартом [CommonMark Spec](https://spec.commonmark.org/).
* Возможность [подключения](../plugins/external.md) сторонних плагинов markdown-it.
* Безопасность: HTML экранируется по умолчанию.
* Динамическая валидация.
* Сборка документационного проекта.

Для оформления используется:
* [базовая разметка](./base.md);
* [ссылки](./links.md);
* [списки](./lists.md);
* [простые](./tables/gfm.md) и [многострочные таблицы](./tables/multiline.md);
* [заметки](./notes.md);
* [каты, табы и радиобаттоны](./interactive-elements/index.md);
* [изображения и видео](./media.md);
* [фрагменты кода](./code.md);
* [всплывающие подсказки](./term.md);
* [переменные](./vars.md).

Кроме элементов, включенных в пакет, доступно подключение [дополнительных возможностей](./additional.md) через плагины markdown-it.

## Устаревший синтаксис в Transform 5 {#transform-5-deprecations}

В Transform 5 продолжают работать прежняя запись [размеров изображений](media.md#migrate-image-dimensions) и прежнее [выравнивание в ячейках таблиц](tables/multiline.md#cell-align-legacy). Если сборка использует этот синтаксис, CLI выводит предупреждение с путём к файлу. [Как найти и отключить эти предупреждения](../tools/docs/settings.md#deprecation-warnings).

Переход с прежней разметки Cut, Notes и Tabs на блоки с двоеточиями (`:::cut`, `:::note`, `:::tabs`) необязателен. Перед заменой проверьте поддержку новой формы в редакторе и других инструментах, которые обрабатывают исходники. [Примеры в гайде по миграции](https://github.com/diplodoc-platform/transform/blob/v5.0.0/docs/migrations/transform-5-ru.md#необязательный-переход-на-директивы).

### Миграция разметки с помощью агента {#transform-5-migration-skill}

Скилл `diplodoc-transform-v5-migration` помогает обновлять приложения, которые используют Transform. Для проекта документации можно поручить агенту только обновление Markdown в выбранной папке. [Скилл и исходный текст инструкции](https://github.com/diplodoc-platform/skills/blob/master/skills/diplodoc-transform-v5-migration/SKILL.md)

Установите скилл через `npx` и выберите своего агента.

```bash
npx skills add diplodoc-platform/skills --skill diplodoc-transform-v5-migration
```

Передайте агенту этот запрос. Вместо `docs/` укажите каталог со своей документацией.

```text
Используй скилл diplodoc-transform-v5-migration.
Обнови Markdown в docs/. Замени устаревшие размеры изображений и
выравнивание ячеек. Оставь примеры кода, шаблоны Liquid, настройки
и зависимости без изменений. Неоднозначные места перечисли с путями
к файлам. Собери документацию и сравни изменённые страницы до и после.
```

Если хотите также перевести каты, заметки и табы на директивы, добавьте это в запрос после проверки поддержки нового синтаксиса в редакторе и сборке. [Гайд миграции приложений на Transform 5](https://github.com/diplodoc-platform/transform/blob/v5.0.0/docs/migrations/transform-5-ru.md)
