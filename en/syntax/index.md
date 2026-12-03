# Syntax

Diplodoc uses **Yandex Flavored Markdown (YFM)** syntax — a Markdown dialect with an additional set of tools for transforming Markdown into HTML and building documentation projects.

Features:

* Compatibility with the [CommonMark Spec](https://spec.commonmark.org/) standard.
* The ability to [connect](../plugins/external.md) third-party markdown-it plugins.
* Security: HTML is escaped by default.
* Dynamic validation.
* Building a documentation project.

The following are used for formatting:
* [basic markup](./base.md);
* [links](./links.md);
* [lists](./lists.md);
* [simple](./tables/gfm.md) and [multiline tables](./tables/multiline.md);
* [notes](./notes.md);
* [cuts, tabs, and radio buttons](./interactive-elements/index.md);
* [images and videos](./media.md);
* [code fragments](./code.md);
* [tooltips](./term.md);
* [variables](./vars.md).

In addition to the elements included in the package, you can connect [additional features](./additional.md) via markdown-it plugins.

## Deprecated syntax in Transform 5 {#transform-5-deprecations}

Legacy [image dimensions](media.md#migrate-image-dimensions) and [cell alignment](tables/multiline.md#cell-align-legacy) still work in Transform 5. When a build uses legacy syntax, the CLI shows a warning with the file path. [How to read and hide these warnings](../tools/docs/settings.md#deprecation-warnings).

Switching existing Cut, Notes, and Tabs markup to colon directives (`:::cut`, `:::note`, `:::tabs`) is optional. Before changing existing content, verify that your editor and other tools that process the source support the new syntax. [Examples in the migration guide](https://github.com/diplodoc-platform/transform/blob/v5.0.0/docs/migrations/transform-5.md#block-directives).
