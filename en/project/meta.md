# Article metadata

Metadata stores article settings, SEO information, and author details in the source text. Some fields, such as the modification date, are displayed in the built article.

In md files, metadata is added in YAML format at the beginning of the file (this part of the file is called ##frontmatter##).

In yaml files with [Page constructor pages](./page-constructor.md) and [leading pages](./leading-page.md) — directly into the root object.

Example:

```yaml
---
title: Заголовок
description: Описание
---

# Заголовок статьи

Текст статьи ......
```

Supported parameters:

#|
|:{header-rows="1"}
|| Name | Description | Type and default value ||
|| `alternate` | Links to other language versions of the page.

Each link is specified in `<link rel="alternate" hreflang="..." href="..."/>`.

During the assembly stage, the array is automatically supplemented with matching links from other documentation languages.
 | `string[]`

— ||
|| `canonical` | Canonical link for page indexing.

Specified in `<link rel="canonical" href="..."/>`.

If not explicitly specified, the path to the page is automatically added during the assembly stage.
 | `string`

— ||
|| `copyright` | Indicates the owner of the page content.

Specified in `<meta name="copyright" content="..."/>`. | `string`

— ||
|| `description` {#description} | Meta description of the page.

Specified in `<meta name="description" content="..."/>` and in [##llms.txt##](../guides/llms.md). | `string`

— ||
|| `keywords` | List of page keywords for search engines.

Specified in `<meta name="keywords" content="key1,key2,..."/>`. | `string[]`

— ||
|| `noIndex` {#no-index} | Disables indexing for the current page and excludes it from `llms.txt` and `llms-full.txt`.

```yaml
---
noIndex: true
---
```

The `false` value does not cancel `true` set for the page or its section in [`toc.yaml`](./toc.md#no-index), or the global [`docs-viewer.no-index`](../settings.md#no-index) setting. | `boolean`

`false` ||
|| `interface` {#interface} | Section with interface display settings. Overrides the settings from the [same-named section of .yfm](../settings.md#interface) for the current page.

{% cut "Example with disabling the table of contents on the page" %}

```yaml
---
interface:
  toc: false
---
```

{% endcut %}

| `object`

— ||
|| `metadata` | List describing arbitrary meta fields of the article.

The list contains objects of the form:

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

based on which a set of tags is generated:

```html
<meta name="name 1" content="content 1"/>
<meta http-equiv="http-equiv 2" content="content 2">
<meta property="property 3" content="content 3">
```

Examples of fields and their possible values can be found in the article on [organizing content analytics](../guides/content-analytics.md#meta-information-example).

| `object[]`

— ||
|| `resources` | Section for managing page resources.

Overrides the ##resources## settings from the [resources section of .yfm](../settings.md#resources).

{% note warning %}

Only extending the list of values in [##csp##](../settings.md#resources-csp) is supported.

{% endnote %}

| `object`

— ||
|| `tags` | List of page tags. After the build, tags are displayed below the article and added to the HTML as separate `<meta property="article:tag" content="...">` elements.

If [search](./search.md) is configured for the project, each tag links to related articles. On the search page, you can select several tags; the results include articles that have at least one of them.

During processing, tags are converted to lowercase, surrounding whitespace is removed, and duplicate values are merged. A tag can contain up to 32 characters.

Tags that start with `_` are considered technical. They are not displayed below the article, added to the HTML as `article:tag`, or used in search.

{% cut "Example" %}

```yaml
---
title: Working with tables
tags:
  - Markdown
  - Tables
---
```

{% endcut %}

| `string[]`

— ||
|| `title` | Meta title of the page.

Specified in `<meta name="title" content="..."/>`. | `string`

— ||
|| `updatedAt` {#updated-at} | Article modification date set by the author.

```yaml
---
updatedAt: '2026-11-12'
---
```

Use a quoted date in `YYYY-MM-DD` format.

A valid manual date is displayed regardless of the `vcs` and `mtimes` settings. When it is set, the build does not calculate this article's date from repository history. If it is not set, the usual [repository date settings](../settings.md#vcs-mtimes) apply. The build warns about invalid dates and ignores them. | `string`

— ||

|#

> See also: [Ajv schema of article metadata](https://raw.githubusercontent.com/diplodoc-platform/ajv/refs/heads/master/src/json/frontmatter-schema.json)

## OpenGraph snippets {#opengraph}

OpenGraph metadata controls how a page looks when it is shared on social media and in search results: its title, description, preview image, type and canonical URL. Add it with the `metadata` parameter, using `property` for OpenGraph fields (not `name`).

Example:

```yaml
---
metadata:
  - property: og:title
    content: Working with tables
  - property: og:description
    content: How to create and format tables in Diplodoc.
  - property: og:image
    content: https://example.com/images/tables.png
  - property: og:type
    content: article
  - property: og:url
    content: https://example.com/docs/tables
---
```

This generates the following tags in the page head:

```html
<meta property="og:title" content="Working with tables"/>
<meta property="og:description" content="How to create and format tables in Diplodoc."/>
<meta property="og:image" content="https://example.com/images/tables.png"/>
<meta property="og:type" content="article"/>
<meta property="og:url" content="https://example.com/docs/tables"/>
```

For the Yandex Metrica use case, where the same OpenGraph markup feeds content analytics, see [Adding meta information](../guides/content-analytics.md#meta-information) in the guide on organizing content analytics.
