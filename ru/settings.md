# Настройки YFM-проекта

Настройки проекта указываются в yaml-файле `.yfm` в корне документа. При сборке можно указать путь до другого файла с помощью [ключа запуска `--config`](tools/docs/settings.md#config).

Некоторые параметры можно задать или переопределить через [ключи запуска сборки](./tools/docs/settings.md).

{% cut "Пример файла .yfm" %}{#yfm}

```yaml wrap
# Корневая секция параметров
allowHtml: false

# Настройки интерфейса документации
interface:
  favicon-src: https://raw.githubusercontent.com/yandex-cloud/yfm-documentation/master/_images/logo_blue_32x32.png

# Секция параметров вьюера (docs-viewer)
docs-viewer:
  # Настройки логотипа
  logo-options:
    url: https://diplodoc.com/docs/{lang}/
    src: https://storage.yandexcloud.net/docs-external/yfm-documentation/_images/logo.svg
    src-dark: https://storage.yandexcloud.net/docs-external/yfm-documentation/_images/logo.svg
    src-mobile: https://storage.yandexcloud.net/docs-external/yfm-documentation/_images/logo.svg
    src-mobile-dark: https://storage.yandexcloud.net/docs-external/yfm-documentation/_images/logo.svg
    src-preview: https://storage.yandexcloud.net/docs-external/yfm-documentation/_images/share-logo-dark.svg
    # Если логотипа нет, то вместо него можно задать текст
    title: Yandex Flavored Markdown

```

{% endcut %}

## Общие настройки в отдельном файле {#yaml-include}

В `.yfm` можно использовать YAML-тег Diplodoc `!include`. При сборке CLI подставляет на место тега значение из файла. Обычный YAML-парсер без поддержки этого тега не выполнит подстановку. Например, вынесите [настройки локального поиска](project/lunr.md) в отдельный файл.

`.yfm`

```yaml
search: !include ./shared/search.yaml
```

`shared/search.yaml`

```yaml
provider: local
tolerance: 2
```

Файл задаёт значение поля `search`, поэтому повторять в нём ключ `search` не нужно. Во фрагменте можно указать объект, список, скалярное значение или ещё один `!include`. После всех подстановок в корне конфигурации должен получиться объект.

Каждый путь отсчитывается от файла, в котором указан тег. Все фрагменты должны находиться внутри каталога с конфигурацией проекта. Абсолютный путь, отсутствующий файл или циклическая ссылка приведут к ошибке сборки.

Также можно [подключать YAML-фрагменты в оглавлении](project/toc-includes.md#yaml-include).

## Корневая секция .yfm {#root-settings}

#|
|:{header-rows="1"}
|| Параметр | Описание | Тип и значение по умолчанию ||
|| `allow` {#allow} | Ограничивает поиск `toc.yaml` и `presets.yaml` указанными путями. Пустой список не ограничивает поиск.

Укажите пути или glob-шаблоны относительно корня проекта.

```yaml
allow:
  - ru/
```

| `string[]`

`[]` ||
|| `allowCustomResources` {#allow-custom-resources} | Разрешить загрузки пользовательских ресурсов в статически сгенерированные страницы. | `boolean`

`false` ||
|| `allowHtml` | Разрешить [использование html-элементов](syntax/base.md#html) в разметке. | `boolean`

`false` ||
|| `applyPresets` | Применять ли пресеты переменных.
[Подробнее о пресетах](project/presets.md). | `boolean`

`false` ||
|| `authors` {#vcs-authors} | Включить отображение автора статьи.

Пример:

```yaml
authors:
  enabled: true
  ignore:
    - robot-*
    - noreply@company.com
```

Параметры:
- `enabled` — `boolean` — включить отображение автора статьи,
- `ignore` — `string[]` — игнорировать авторов по паттернам, перечисленным в списке.

Значение `authors: true` аналогично `authors: enabled: true`.

Работает при **включенном** параметре [##vcs##](#vcs). | `boolean` \| `object`

`false`

||
|| `baseHref` {#base-href}

|

Задать корневой путь, по которому документация будет окрываться на сайте.

Пример:

```yaml
baseHref: 'https://diplodoc.com/docs/'
```

Значение этого параметра:
- добавляется в тег `<base href="...">`;
- используется для построения абсолютных ссылок в метатегах `hreflang`;
- используется для построения абсолютных ссылок на страницы при генерации [sitemap.xml](#sitemap), [llms.txt](#llms);
- используется для построения абсолютных ссылок в [markdown-компаньонах](#ai-md-companions) страниц.

**Важно:** для построения абсолютной ссылки к значению ##baseHref## всегда справа добавляется символ `/`.

| `string`

— ||
|| `breaks` | [Переносить строки](syntax/base.md#breaks) по символу перевода каретки. | `boolean`

`true` ||
|| `contributors` {#vcs-contributors} | Включить отображение контрибьюторов в статье.

Пример:

```yaml
contributors:
  enabled: true
  ignore:
    - robot-*
    - noreply@company.com
```

Параметры:
- `enabled` — `boolean` — включить отображение контрибьюторов в статье,
- `ignore` — `string[]` — игнорировать контрибьюторов по паттернам, перечисленным в списке.

Значение `contributors: true` аналогично `contributors: enabled: true`.

Работает при **включенном** параметре [##vcs##](#vcs).

| `boolean` \| `object`

`false`

||
|| `disableCsp` {#disable-csp} | Отключить добавление мета-тега [Content-Security-Policy](./guides/csp.md#disable-csp) в сгенерированные HTML-страницы.

Используйте, когда CSP управляется внешним образом (например, через HTTP-заголовки сервера).| `boolean`

`false` ||
|| `extensions` {#extensions} | Список [расширений Diplodoc](extensions/index.md), используемых для сборки проекта.

Объекты в списке должны содержать параметр `name` с названием расширения, а также параметры работы, уникальные для каждого расширения.

```yaml
extensions:
  - name: my-extension
    option1: true
    option2: true
    ...
```

Строками в списке можно в упрощенном формате задавать названия расширений:

```yaml
extensions:
  - algolia
  - some-author/my-extension
  - /my-local-extension
```

| `(string\|object)[]`

— ||
|| `feedback` | Настройки [отправки обратной связи](#feedback) в статически сгенерированной документации. | `object`

Не задан ||
|| `ignore` {#ignore} | Исключает указанные пути из поиска `toc.yaml` и `presets.yaml`. Имеет приоритет над [`allow`](#allow).

Укажите пути или glob-шаблоны относительно корня проекта.

```yaml
ignore:
  - ru/drafts/
```

| `string[]`

`[]` ||
|| `langs` | Массив языков, участвующих в сборке. | —

— ||
|| `linkify` | Преобразовывать ссылкоподобные строки в ссылки.

Примеры строк:
- _https://diplodoc.com/ru_
- _diplodoc.com/ru_
| `boolean`

`false` ||
|| `lint` | Подключить [файл линтера](./project/lint.md). | `boolean`

`false` ||
|| `llms` {#llms} |

Настройки генерации [файлов llms.txt и llms-full.txt](./guides/llms.md) для проекта:

```yaml wrap
llms:
  enabled: true
  description: описание проекта
  details: Дополнительные сведения в формате Markdown.
  llmsFullMaxSize: 8M
  url: https://example.com/llms.txt
```

Параметры:
- `description` – `string` — краткое описание проекта в начале ##llms.txt##;
- `details` — `string` — дополнительные Markdown-абзацы и списки после описания, перед разделами со ссылками в ##llms.txt##. В ##llms-full.txt## не добавляются;
- `enabled` — `boolean` — включить генерацию файлов;
- `llmsFullMaxSize` — `number`\|`string` — максимальный размер файла ##llms-full.txt##, принимает числа и строки вида ##1024##, ##512K##, ##8M##;
- `url` – `string` — ссылка на внешний файл ##llms.txt##, которая будет прописываться в статьях документации.

Поля `description`, `details` и `url` можно независимо [переопределить в корне `toc.yaml`](./guides/llms.md#toc-metadata). Отсутствующее поле использует значение из `.yfm`, а пустая строка отменяет его. Поля `enabled` и `llmsFullMaxSize` остаются настройками проекта.

| `object`

— ||
|| `mtimes` {#vcs-mtimes} | Включить отображение даты изменения статьи, которая берётся из данных VCS.

Работает при включенном параметре [##vcs##](#vcs).

Если у статьи задана валидная [ручная дата `updatedAt`](./project/meta.md#updated-at), она отображается независимо от `vcs` и `mtimes`. Сборщик не вычисляет дату этой статьи по истории репозитория.

Также, дата изменения автоматически добавляется в метаданные страницы ##last-modified## и ##article:modified_time##.

При использовании расширения `arcadia-vcs` лимит на запросы истории по умолчанию составляет 30 секунд.
Чтобы задать другой лимит для проекта, укажите положительное целое число `timeoutSeconds` в его `.yfm`.

```yaml
mtimes:
  enabled: true
  timeoutSeconds: 90
```

Лимит общий для запросов дат, включая дополнительные каталоги из `vcs.scopes` и повторные попытки.
По истечении лимита сборка продолжается и пропускает даты, которые не удалось подтвердить.
`mtimes: true` использует лимит по умолчанию, а `mtimes: false` отключает расчёт дат.

| `boolean` или `object`

`false` ||
|| `outputFormat` | Формат файлов итоговой сборки: `html` или `md`. | `string`

`html` ||
|| `removeHiddenTocItems` | Убрать из сборки все файлы, отмеченные в `toc.yaml` атрибутом `hidden: true`. | `boolean`

`false` ||
|| `sanitizeHtml` | Включает очистку HTML-разметки от потенциально опасных элементов в `.md`-файлах с помощью HTML-санитайзера. Определяет разрешенные и запрещенные теги, атрибуты, стили и другие элементы при очистке HTML-контента. | `boolean`

`true` ||
||
`singlePage`
|
Собирать [одностраничную сборку](tools/docs/singlepage.md). Будет создан файл `single-page.html`, который объединит содержимое всех файлов проекта. 

{% include [single-page-ex](./_includes/settings-single-page-ex.md) %}
|
`boolean`

`false`
||
||

`sitemap` {#sitemap}
|

Генерировать файл `sitemap.xml` для документации со списком всех индексируемых в поиске страниц. Требует значения [##baseHref##](#base-href) в файле конфигурации или параметрах запуска для построения абсолютных ссылок.

|
`boolean`

`false` ||
|| `staticContent` | Собирать html-контент статьи как часть вёрстки. По умолчанию, он находится в js-объекте и вставляется в страницу на этапе отрисовки в браузере. | `boolean`

`false` ||
|| `strict` | Строгий режим сборки. Предупреждения YFM приводят к ошибке сборки. Предупреждения об устаревании Transform на результат строгой сборки не влияют.

С полным списком правил YFM можно ознакомиться [здесь](./project/lint.md).
| `boolean`

`false` ||
|| `deprecationWarnings` {#deprecation-warnings} | Выводить предупреждения об устаревших возможностях Transform. Задайте `false`, чтобы скрыть их. См. [параметр CLI](tools/docs/settings.md#deprecation-warnings). | `boolean`

`true` ||
|| `supportGithubAnchors` | Генерировать дополнительные [якоря](syntax/base.md#headers), совместимые с GitHub. | `boolean`

`false` ||
|| `theme` | Настройка для базового цвета в темизаторе. Переопределяет base-brand в основной секции конфигурационного файла theme.yaml. [Подробнее о темизаторе](style/theme.md). | По умолчанию базовый цвет не меняется.

||
|| `varsPreset` | Имя пресета переменных, который необходимо использовать при сборке. | `string`

— ||
|| `vcs` {#vcs} | Настройка подключения к vcs системе. Её включение позволяет использовать функциональности [##mtimes##](#vcs-mtimes), [##authors##](#vcs-authors) и [##contributors##](#vcs-contributors).

Требует [подключения встроенного расширения](#extensions) `github-vcs`.

| `boolean` \| `object`

`false` ||
|#

## Секция `ai` {#ai}

#|
|:{header-rows="1"}
|| Название | Описание | Тип и значение по умолчанию ||
||
`mdCompanions` {#ai-md-companions}
|

Включить добавление markdown-версий (markdown-компаньонов) страниц в итоговую сборку документации:
- внутренние ссылки в markdown-компаньонах трансформируются в абсолютные с помощью параметра [##baseHref##](#base-href);
- ссылки в файлах [##llms.txt##](./guides/llms.md) начинают вести на markdown-версии статей вместо html-версий;
- в интерфейс добавляются действия **Скопировать как Markdown** и **Открыть Markdown**.

| `boolean`

`false`
||
||
`openapiCompanions` {#ai-openapi-companions} |

Включить добавление json-схем OpenAPI-спецификаций в виде файлов `*.openapi.json` в итоговую сборку документации со ссылкой в [##llms.txt##](./guides/llms.md).

|
`boolean`

`false`
||
|#

## Секция `analytics` {#analytics}

#|
|:{header-rows="1"}
|| Название | Описание | Тип и значение по умолчанию ||
|| `gtm` | Настройки аналитики Google Tag Manager.

Параметры:
- `id` — `string` — идентификатор Google Tag Manager в формате GTM,
- `mode` — `string` — тип уведомления перед отправкой событий `base` (по умолчанию) или `notification`.

| `object`

— ||
|| `metrika` {#analytics-metrika} |

Подключение счётчиков [Яндекс Метрики](https://metrika.yandex.ru/).

Каждый элемент списка — объект с обязательным полем `id` (номер счётчика) и опциональным полем `params` для передачи [параметров инициализации счётчика](https://yandex.ru/support/metrica/ru/code/counter-initialize#parametry-inicializacii-schetchika).

Минимальная конфигурация:
```yaml
analytics:
  metrika:
    - id: 123456
```

{% cut "Пример с несколькими счётчиками" %}

```yaml
analytics:
  metrika:
    - id: 123456
      params:
        clickmap: true
    - id: 456789
      params:
        clickmap: true
        webvisor: true
```

{% endcut %}

В подключенные счётчики из интерфейса документации [отправляются цели](./project/analytics/ym.md).

| `object[]`

—
||
|#

## Секция `content` {#content}

Управление обработкой и проверками контента статей.

#|
|:{header-rows="1"}
|| Название | Описание | Тип и значение по умолчанию ||
|| `maxAssetSize` | Максимально допустимый размер ассета в проекте. В случае превышения сборка завершится с ошибкой.

Принимает числа и строки: ##1024##, ##512K##, ##8M##.
 
Если указать ##0##, то проверка размера ассетов выполняться не будет. |  `number` \| `string`

`64M` ||
|| `maxHtmlSize` | Максимально допустимый размер html-контента статьи после сборки. В случае превышения сборка завершится с ошибкой.

Принимает числа и строки: ##1024##, ##512K##, ##8M##.
 
Максимальное значение — ##96M##. |  `number` \| `string`

`42M` ||
|| `maxInlineSvgSize` | Максимально допустимый размер svg-изображения, при котором оно [инлайнится в контент статьи](./syntax/media.md#img-inline) автоматически. В случае превышения размера svg-изображение вставляется через тег ##\<img\>##.

Принимает числа и строки: ##1024##, ##512K##, ##2M##.
 
Если указать ##0##, то svg-изображения не будут инлайниться при сборке.

Максимальное значение — ##16M##. |  `number` \| `string`

`2M` ||
|| `maxOpenapiIncludeSize` {#max-openapi-include-size} | Максимально допустимый размер json-схемы в тексте оглавления собранной [OpenAPI-спецификации](./guides/openapi.md#leadingpage). В случае превышения размера, json-схема не добавляется на страницу напрямую, а вставляется ссылкой для загрузки (режим `link`).

Принимает числа и строки вида: ##1024##, ##512K##, ##2M##.
 
Если указать ##0##, режим вставки json-схем `inline` всегда заменяется на `link`. |  `number` \| `string`

`100K` ||
|| `multilineTermDefinitions` |

Могут ли всплывающие подсказки содержать контент с множественными переносами строк:

* ##true## — подсказки могут содержать контент с множественными переносами строк.

* ##false## — подсказки могут содержать только одиночные переносы строк, все определения терминов должны располагаться в конце файла (при нарушении этого условия сборка завершится с [ошибкой `YFM009`](./project/lint.md)).

|  `boolean`

`true` ||
|#

## Секция `feedback` {#feedback}

Задаёт адрес для отправки обратной связи в статически сгенерированной HTML-документации. Добавьте секцию в корень файла `.yfm`:

```yaml
feedback:
  url: https://api.example.com/feedback
```

#|
|:{header-rows="1"}
|| Название | Описание | Тип и значение по умолчанию ||
|| `url` | URL обработчика обратной связи. | `string`

Не задан ||
|#

Обработчик должен принимать POST-запросы с `Content-Type: application/json`. Вместе с отзывом передаются путь страницы (`page`) и время отправки в формате ISO 8601 (`timestamp`). Для адреса на другом домене настройте CORS на стороне обработчика.

Без `feedback.url` форма обратной связи в статике не отображается. Чтобы скрыть её при заданном URL, установите `interface.feedback: false` в `.yfm` или в [метаданных отдельной страницы](./project/meta.md#interface).

## Секция `interface` {#interface}

Настройки отображения интерфейса. Все настройки из секции можно переопределять для отдельных статей, указывая их значения в [метаданных страниц](./project/meta.md#interface).

#|
|:{header-rows="1"}
|| Название | Описание | Тип и значение по умолчанию ||
|| `favicon-src` | Иконка во вкладке браузера.
Можно использовать любую ссылку на изображение, подходящее под стандартные требования к фавиконкам. | `string`

— ||
|| `feedback` | Управляет отображением формы обратной связи. Значение `false` скрывает форму в боковом меню и в конце страницы. В статике для отображения формы также требуется [##feedback.url##](#feedback). | `boolean`

`true` ||
|| `gallery` {#gallery} | Открывать [изображения и видео в галерее](./syntax/media.md#gallery). По умолчанию включено. | `boolean`

`true`
||
||
`markdownActions`
|
Задать отображение [действий](#ai-md-companions) **Скопировать как Markdown** и **Открыть Markdown**: отдельными кнопками (`visible`), в выпадающем меню (`dropdown`) или скрыто (`none`).

| `string`

`dropdown`
||
||
`search`
|
Скрывает поиск. Если не указан, поиск считается включенным.
|
`boolean`

`true`
||
|| `toc` | Скрывает оглавление (Table of contents, ToC). Если не указан, ToC считается включенным. | `boolean`

`true`
||
|| `toc-header` {#toc-header} | Скрывает заголовок в ToC. Если не указан, заголовок считается включенным. | `boolean`

`true`
||
|#

## Секция `pdf` {#pdf}

Настройки [генерации PDF-версии документации](guides/generate-pdf.md) и кнопки скачивания.

Поля `enabled`, `hiddenPolicy` и `showAbsoluteUrls` управляют генерацией. Поля `icon`, `position`, `size` и `pdfFileUrl` настраивают кнопку скачивания. В статической HTML-сборке ссылка появляется при заданном `pdfFileUrl`. Включения `enabled` для этого недостаточно.

#|
|:{header-rows="1"}
|| Название | Описание | Тип и значение по умолчанию ||
|| `enabled` | Включает подготовку данных для генератора `@diplodoc/pdf-generator`. Для отображения ссылки на скачивание требуется настройка кнопки, описанная ниже. | `boolean`

`false` ||
|| `hiddenPolicy` | При значении `true` исключает из PDF страницы, скрытые параметром `hidden` в `toc.yaml`, и их дочерние страницы. При `false` включает их в PDF. | `boolean`

`true` ||
|| `showAbsoluteUrls` {#pdf-show-absolute-urls} | Добавляет абсолютные HTTP(S)-адреса в скобках после текста ссылок в PDF. Если текст ссылки уже совпадает с адресом, адрес не дублируется. Подробнее: [Адреса ссылок в PDF](guides/generate-pdf.md#absolute-urls). | `boolean`

`false` ||
|| `icon` | Иконка кнопки скачивания: SVG-разметка, абсолютный URL изображения или путь от корня проекта, начинающийся с `_assets/`, например `_assets/pdf-icon.svg`. | `string`

Стандартная иконка PDF ||
|| `position` | Расположение кнопки скачивания: `toc` — под оглавлением, `header` — в шапке документации. | `string`

`toc` ||
|| `size` | Размер кнопки скачивания. Если не задан, наследуется от панели управления. Перед использованием см. ограничение ниже. | `string`

Не задан ||
|| `pdfFileUrl` | URL или путь к готовому PDF-файлу для кнопки скачивания в статической HTML-сборке. Сам файл нужно сгенерировать и опубликовать отдельно. Во Viewer адрес PDF вычисляется автоматически. | `string`

Не задан ||
|#

{% note info %}

Для `size` пока есть ограничение: схема `.yfm` допускает `S`, `M`, `L`, а интерфейс использует `m`, `l`, `xl`. До согласования этих значений оставляйте параметр незаданным: кнопка унаследует размер панели управления.

{% endnote %}

Пример `.yfm` для статической HTML-сборки с кнопкой в шапке:

```yaml
pdf:
  enabled: true
  hiddenPolicy: true
  showAbsoluteUrls: true
  icon: _assets/pdf-icon.svg
  position: header
  pdfFileUrl: ./single-page.pdf
```

Поместите изображение иконки в `_assets/pdf-icon.svg` и опубликуйте PDF по адресу, указанному в `pdfFileUrl`.

[Титульные и закрывающие страницы](guides/generate-pdf.md#start-pages) задаются отдельно в `toc.yaml`: `pdf.startPages` и `pdf.endPages`.

## Секция `resources` {#resources}

Управление подключаемыми к проекту ресурсами.

#|
|:{header-rows="1"}
|| Название | Описание | Тип и значение по умолчанию ||

|| `csp` {#resources-csp} | Управление [Content Security Policy](./guides/csp.md) (CSP).

{% cut "Пример структуры" %}

```yaml
resources:
  csp:
    - "script-src":
        - "self"
        - "domain1.com"
        - "domain2.com"
        "*.domain3.com"
    - "style-src":
    	- "self"
```
Данная конфигурация преобразуется в HTML-тег вида:

```html
<meta http-equiv="content-security-policy" content="script-src 'self' domain1.com domain2.com *.domain3.com; style-src 'self'">
```

Ключи объекта соответствуют поддерживаемым директивам CSP. Система не проверяет корректность указанных значений — они берутся из `.yfm`-файла и автоматически включаются в мета-тег.

{% endcut %}

| `object`

— ||
|| `script` | Список подключаемых ко всем страницам проекта javascript-файлов.

```yaml
resources:
  script:
    - _assets/scripts/custom.js
    - _assets/scripts/some.js
```

Для подключения скриптов должен быть установлен параметр ##[allowCustomResources](#allow-custom-resources): true##.

| `string[]`

— ||
|| `style` | Список подключаемых ко всем страницам проекта css-файлов.

```yaml
resources:
  style:
    - _assets/style/custom.css
    - _assets/style/my.css
```

Для подключения стилей должен быть установлен параметр ##[allowCustomResources](#allow-custom-resources): true##.

| `string[]`

— ||
|#

## Секция `template` {#template}

Управление поддерживаемыми конструкциями [синтаксиса шаблонов](./syntax/vars.md).

#|
|:{header-rows="1"}
|| Параметр | Описание | Тип и значение по умолчанию ||
|| `enabled` | Включает обработку синтаксиса шаблонов в документации. Если не указан, шаблонизация считается включенной. | `boolean`

`true` ||
|| `scopes` | > | > ||
|| `scopes.code` | Включает обработку синтаксиса [условных операторов](syntax/vars#conditions) в блоках кода. | `boolean`

`false` ||
|| `scopes.text` | Включает обработку синтаксиса [условных операторов](syntax/vars#conditions) в тексте документа. | `boolean`

`true` ||
|| `features` | > | > ||
|| `features.cicles` | Включает обработку синтаксиса [циклов](syntax/vars#cycles). | `boolean`

`true` ||
|| `features.conditions` | Включает обработку синтаксиса [условных операторов](syntax/vars#conditions). | `boolean`

`true` ||
|| `features.substitutions` | Включает обработку синтаксиса [переменных](syntax/vars#subtitudes). | `boolean`

`true` ||
|#

## Секция `search` {#search}

Чтобы добавить поиск в документацию, явно пропишите секцию `search` в файле `.yfm`.  
Diplodoc поддерживает в режиме статической сборки документации три типа интеграции поиска:

* [локальный поиск на клиенте (на базе Lunr.js)](./project/lunr.md);
* [облачный поиск на базе платформы Algolia](./project/algolia.md);
* [внешний HTTP-поиск](./project/external-search.md).

По умолчанию поиск **отключен**, для его появления настройте секцию `search`.

### Общие параметры {#search-common}

#|
|:{header-rows="1"}
|| Название | Описание | Тип и значение по умолчанию ||
|| `hiddenPolicy` {#search-hidden-policy} | При значении ##true## страницы, скрытые параметром [`hidden`](project/toc.md#hidden) в `toc.yaml`, получают [`noIndex: true`](project/toc.md#no-index) и не попадают в поисковые индексы: локальный, Algolia и внешние поисковые роботы. Вместе со скрытым разделом из поиска исключаются все вложенные страницы.

Явное значение ##noIndex## у страницы или раздела сильнее политики: `noIndex: false` оставляет скрытую страницу в поиске, `noIndex: true` исключает её независимо от настройки.

Параметр работает и при отключённом поиске, и при сборке в `md`: запрет записывается в метаданные страницы. | `boolean`

`false` ||
|| `provider` | Выбор поисковой системы.
Варианты:

* `local` — локальный поиск (Lunr.js);
* `algolia` - облачный поиск на базе Algolia;
* `external` - пользовательская HTTP-ручка. | `string`

— (поиск не подключен) ||
|#

### Внешний HTTP-поиск (`provider: external`) {#search-external}

```yaml
search:
  provider: external
  endpoint: /api/docs/search
  options:
    version: v1
```

`endpoint` обязателен для включенного внешнего поиска. Поддерживаются HTTP(S)-адрес, путь от корня домена и путь относительно корня документации. `options` содержит дополнительные публичные query-параметры со строковыми, числовыми или логическими значениями. Настройки попадают в собранные страницы; учетные данные поискового движка должны оставаться на вашем сервере.

Эквивалентные CLI-параметры: `--search-provider external --search-endpoint /api/docs/search --search-options '{"version":"v1"}'`. Значения CLI имеют приоритет над соответствующими значениями `.yfm`. Чтобы отключить поиск для сборки, передайте `--no-search`.

Поля запросов и ответов описаны в [HTTP-контракте](./project/external-search.md). Сборщик не создает и не загружает внешний индекс.

### Параметры для локального поиска (`provider: local`) {#search-local}

Чтобы читатели могли [фильтровать выдачу по руководствам](./project/lunr.md#search-group), укажите `searchGroup` у пунктов в `toc.yaml`.

#|
|:{header-rows="1"}
|| Название | Описание | Тип и значение по умолчанию ||
|| `tolerance`  | Глубина расширения совпадений:

* 0 — только полное совпадение слова;
* 1 — совпадение по префиксу (`word*`);
* 2 — совпадение по любой подстроке слова (`*word*`). | `number`

`2` ||
|| `confidence` | Режим ранжирования результатов:

* `phrased` — выше ранжируются результаты по длине найденной фразы;
* `sparsed` — выше ранжируются результаты по количеству найденных слов. | `string`

`phrased` ||
|#

{% cut "Пример настройки локального поиска" %}

```yaml
search:
  provider: local
  tolerance: 2
  confidence: phrased
```

{% endcut %}

### Параметры для поиска через Algolia (`provider: algolia`) {#search-algolia}

#|
|:{header-rows="1"}
|| Название | Описание | Тип и значение по умолчанию ||
|| `appId` | Algolia App ID.
Обязательный параметр для облачного поиска. | `string`

— ||
|| `apiKey` | **Секретный** Admin API Key для индексации.
Рекомендуется передавать через переменные среды или CLI. | `string`

— ||
|| `indexName` | Имя индекса в Algolia. | `string`

`docs` ||
|| `index` | Если `true`, индекс будет автоматически загружаться в Algolia после сборки.
Если `false`, только создается локальный индекс. | `boolean`

`false` ||
|| `searchApiKey`  | Search API Key.
Клиентский ключ для поиска на фронте. Без него облачный поиск не работает на клиенте. | `string`

`search-api-key` ||
|| `api` | Путь к js-API поиска на клиенте. | `string`

`_search/api.js` ||
|| `indexSettings` | [Настройки индекса Algolia](https://www.algolia.com/doc/api-reference/settings-api-parameters/). | `object`

— ||
|| `querySettings` | [Настройки параметров поиска Algolia](https://www.algolia.com/doc/api-reference/api-parameters/). | `object`

— ||
|#

{% cut "Пример настройки поиска через Algolia" %}

```yaml
search:
  provider: algolia
  appId: <ВАШ_APP_ID>
  indexName: docs
  index: true
  searchApiKey: <ВАШ_SEARCH_API_KEY>
  indexSettings:
    searchableAttributes:
      - title
      - content
      - headings
  querySettings:
    hitsPerPage: 10
    attributesToRetrieve:
      - title
      - content
      - url
```

{% endcut %}

{% note info %}

* Для активации поиска **обязательно** добавьте секцию `search` и укажите `provider`.
* Для больших проектов рекомендуется облачный поиск Algolia.
* Не публикуйте `apiKey` от Algolia в публичных репозиториях или продакшн-конфигурациях — используйте переменные среды либо CLI-параметры.

{% endnote %}

## Секция `docs-viewer` {#docs-viewer}

#|
|:{header-rows="1"}
|| Название | Описание | Тип и значение по умолчанию ||
|| `lang` | Язык по умолчанию для локализации.
Для [следующих языков](https://github.com/diplodoc-platform/client/blob/34a5139620874627cfdebe9be74902cf9d3961b1/src/constants.ts#L15) контент будет отображаться в формате RTL (right-to-left). | `string`

`ru` ||
|| `langs` | Массив языков, отображаемых в интерфейсе документации. Язык по умолчанию при открытии страницы — первый элемент в массиве.

{% cut "Пример структуры проекта с несколькими языками" %}

```
input-folder
|-- .yfm
|-- ru
    |-- toc.yaml
    |-- index.md
|-- en
    |-- toc.yaml
    |-- index.md
```

{% endcut %}

{% include [supported-languages](./_includes/supported-languages.md) %}

{% note warning %}

Языки, не включенные в список, отображаться не будут.

Если структура проекта содержит языковые папки, то указывать параметр обязательно, даже если в проекте используется только один язык.

{% endnote %} 

| `string[]`

— ||
|| `logo-options` |
Настройки логотипа:

* `src` — ссылка на изображение для светлой темы;

* `src-dark` — ссылка на изображение для темной темы;

* `src-mobile` — ссылка на изображение для светлой темы на мобильных;

* `src-mobile-dark` — ссылка на изображение для темной темы на мобильных;

* `src-preview` — логотип для превью ссылки при шеринге на внешних ресурсах, применяется стандарт [OpenGraph](https://ogp.me/);

* `url` — ссылка, на которую перенаправляет при нажатии на логотип. Можно задать шаблон ссылки с параметром `{lang}`, чтобы он заменился на текущий язык документации при переходе. Например, ссылка `https://diplodoc.com/docs/{lang}/` при переходе из документации на русском языке будет вести на `https://diplodoc.com/docs/ru/`;

* `title` — текст, который показывается вместо логотипа, если он не задан. 

Если логотип для темной темы не указан, используется изображение для светлой темы.

Для указанных выше параметров можно настроить определенные логотипы для разных языков документации.

{% cut "Примеры" %}

Один логотип для всех языков:

```text
src: logo
```
Отличающиеся логотипы для разных языков:

```text
src:
  ru: logo1
  en: logo2
  default: logo3
```

В этом примере при переходах по ссылкам с указанием языкового каталога будут отображаться `logo1` и `logo2` для языков `ru` и `en` соответственно. Если языковой каталог не указан, отобразится logo3.

Примеры ссылок и отображаемых логотипов:

- https://diplodoc.com/docs/ru — `logo1`
- https://diplodoc.com/docs/en — `logo2`
- https://diplodoc.com/docs — `logo3`

{% endcut %}

| —

— ||
|| `no-index` {#no-index} | Глобальный запрет на индексирование всей документации внешними роботами.

```yaml
docs-viewer:
  no-index: true
```

Рекомендуется использовать до публичных запусков, чтобы документ не отображался в поисковиках. Настройки [`noIndex`](project/toc.md#no-index) отдельных страниц и разделов не могут отменить глобальный запрет значением `false`. |  `boolean`

`false` ||
|| `project-name` | Формирует URL-адрес проекта. Требования:

- только нижний регистр;
- только латиница, цифры, дефис и нижнее подчеркивание;
- максимальная длина — 63 символа.

{% note warning %}

Есть три зарезервированных имени, которые нельзя указывать в качестве значения `project-name`:

* `build`;
* `docs-assets`;
* `api`.

{% endnote %}
| `string`

— ||
|| `themes` | Выбор темы оформления: светлая или темная. По умолчанию доступны обе. Можно отключить одну из них, указав используемую по умолчанию, например:

```yaml
themes: ['dark']
```

{% note warning %}

Параметр поддерживается **только в серверной версии**.

{% endnote %}

| `string[]`
`['light', 'dark']` ||
|#

> [Ajv схема файлов конфигурации Diplodoc](https://raw.githubusercontent.com/diplodoc-platform/ajv/refs/heads/master/src/json/yfm-schema.json)
