# Метаданные статьи

Метаданные хранят в исходном тексте настройки статьи, информацию для SEO и сведения об авторах. Некоторые поля, например дата изменения, отображаются в собранной статье.

В md-файлы метаданные добавляются в формате YAML в начало файла, добавляя в начале и в конце `---` (эта часть файла называется ##frontmatter##):

```yaml
---
title: Заголовок
description: Описание
---

# Заголовок статьи

Текст статьи ......
```

В yaml-файлы c [Page constructor страницами](./page-constructor.md) и [разводящими](./leading-page.md) — в поле `meta` корневого объекта. Пример разводящей страницы:

```yaml
---
# Метаданные разводящей в поле meta
meta:
  description: meta-описание статьи
  keywords:
    - ключевое слово 1
    - ключевое слово 2
# Далее - данные разводящей
title: Заголовок разводящей страницы
links:
- title: Пункт 1
  description: Описание пункта 1
---
```

Поддерживаемые параметры:

#|
|:{header-rows="1"}
|| Название | Описание | Тип и значение по умолчанию ||
|| `alternate` | Ссылки на другие языковые версии страницы.

Каждая ссылка прописывается в `<link rel="alternate" hreflang="..." href="..."/>`.

На этапе сборки массив автоматически дополняется совпадающими ссылками из других языков документации.
 | `string[]`

— ||
|| `canonical` | Каноническая ссылка для индексации страницы.

Прописывается в `<link rel="canonical" href="..."/>`.

Если явно не указана, то на этапе сборки автоматически прописывается путь до страницы.
 | `string`

— ||
|| `copyright` | Указание владельца контента страницы.

Прописывается в `<meta name="copyright" content="..."/>`. | `string`

— ||
|| `description` {#description} | Мета-описание страницы.

Прописывается в `<meta name="description" content="..."/>` и в [##llms.txt##](../guides/llms.md). | `string`

— ||
|| `keywords` | Список ключевых слов страницы для поисковых роботов.

Прописывается в `<meta name="keywords" content="key1,key2,..."/>`. | `string[]`

— ||
|| `interface` {#interface} | Секция с настройками отображения интерфейса. Переопределяет установленные в [одноимённой секции .yfm](../settings.md#interface) настройки для текущей страницы.

{% cut "Пример с отключением оглавления на странице" %}

```yaml
---
interface:
  toc: false
---
```

{% endcut %}

| `object`

— ||
|| `metadata` | Список с описанием произвольных метаполей статьи.

Список содержит объекты вида:

```yaml
metadata:
  - name: name 1
    content: content 1
  - http-equiv: http-equiv 2
    content: content 2
  - property: property 3
    content: content 3
...
```

на основе которых формируется набор тегов:

```html
<meta name="name 1" content="content 1"/>
<meta http-equiv="http-equiv 2" content="content 2">
<meta property="property 3" content="content 3">
```

Примеры полей и их возможных значений можно найти в статье об [организации контентной аналитики](../guides/content-analytics.md#meta-information-example).

| `object[]`

— ||
|| `noIndex` {#no-index} | Запрещает индексирование текущей страницы в поиске и исключает её из ##sitemap.xml##, ##llms.txt## и ##llms-full.txt##.

```yaml
---
noIndex: true
---
```

Значение `false` не отменяет `true`, установленное для страницы или её раздела в [`toc.yaml`](./toc.md#no-index), либо глобальный [`docs-viewer.no-index`](../settings.md#no-index). | `boolean`

`false` ||
|| `resources` | Секция для управления ресурсами страницы.

Переопределяет настройки ##resources##, установленные в [секции resources .yfm](../settings.md#resources).

{% note warning %}

Доступно только расширение списка значений [##csp##](../settings.md#resources-csp).

{% endnote %}

| `object`

— ||
|| `tags` {#tags} | Список тегов страницы. После сборки теги отображаются под текстом статьи и добавляются в HTML как отдельные элементы `<meta property="article:tag" content="...">`.

Если в проекте настроен [поиск](./search.md), по тегу можно перейти к связанным с ним статьям. На странице поиска можно выбрать несколько тегов: в результаты попадут статьи хотя бы с одним из них.

При обработке теги приводятся к нижнему регистру, пробелы по краям удаляются, а повторяющиеся значения объединяются. Максимальная длина тега — 32 символа.

Теги, начинающиеся с `_`, считаются техническими. Они не отображаются под статьёй, не добавляются в HTML как `article:tag` и не участвуют в поиске.

{% cut "Пример" %}

```yaml
---
title: Работа с таблицами
tags:
  - Markdown
  - Таблицы
---
```

{% endcut %}

| `string[]`

— ||
|| `title` | Мета-заголовок страницы.

Прописывается в `<meta name="title" content="..."/>`. | `string`

— ||
|| `updatedAt` {#updated-at} | Дата изменения статьи, заданная автором.

```yaml
---
updatedAt: '2026-11-12'
---
```

Укажите дату в кавычках в формате `YYYY-MM-DD`.

Валидная ручная дата отображается независимо от настроек `vcs` и `mtimes`. Если она указана, сборщик не вычисляет дату статьи по истории репозитория. Без ручной даты действуют обычные [настройки даты из репозитория](../settings.md#vcs-mtimes). Некорректную дату сборщик пропускает с предупреждением. | `string`

— ||

|#

> Смотри также: [Ajv схема метаданных статьи](https://raw.githubusercontent.com/diplodoc-platform/ajv/refs/heads/master/src/json/frontmatter-schema.json)

## Сниппеты OpenGraph {#opengraph}

Метаданные OpenGraph определяют, как страница выглядит при публикации в социальных сетях и в результатах поиска: её заголовок, описание, изображение для предпросмотра, тип и канонический URL. Они добавляются через параметр `metadata`, при этом для полей OpenGraph используется `property` (а не `name`).

Пример:

```yaml
---
metadata:
  - property: og:title
    content: Работа с таблицами
  - property: og:description
    content: Как создавать и форматировать таблицы в Diplodoc.
  - property: og:image
    content: https://example.com/images/tables.png
  - property: og:type
    content: article
  - property: og:url
    content: https://example.com/docs/tables
---
```

В результате в head страницы будут сгенерированы следующие теги:

```html
<meta property="og:title" content="Работа с таблицами"/>
<meta property="og:description" content="Как создавать и форматировать таблицы в Diplodoc."/>
<meta property="og:image" content="https://example.com/images/tables.png"/>
<meta property="og:type" content="article"/>
<meta property="og:url" content="https://example.com/docs/tables"/>
```

О сценарии использования для Яндекс.Метрики, где та же разметка OpenGraph используется для контентной аналитики, см. [Добавление метаинформации](../guides/content-analytics.md#meta-information) в руководстве по организации контентной аналитики.
