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

### Migrate markup with an agent {#transform-5-migration-skill}

The `diplodoc-transform-v5-migration` skill helps upgrade applications that use Transform. For a documentation project, you can ask the agent to update Markdown in a specific directory only. [Skill instructions](https://github.com/diplodoc-platform/skills/blob/master/skills/diplodoc-transform-v5-migration/SKILL.md)

Install the skill with `npx` and select your agent.

```bash
npx skills add diplodoc-platform/skills --skill diplodoc-transform-v5-migration
```

Give the agent this prompt. Replace `docs/` with the directory that holds your documentation.

```text
Use the diplodoc-transform-v5-migration skill.
Update Markdown in docs/. Replace legacy image dimensions and table cell
alignment. Keep code examples, Liquid templates, settings, and dependencies
as they are. List ambiguous cases with file paths. Build the documentation
and compare the affected pages before and after the changes.
```

To also switch cuts, notes, and tabs to colon directives, add that to your prompt after verifying that your editor and build support the new syntax. [Transform 5 application migration guide](https://github.com/diplodoc-platform/transform/blob/v5.0.0/docs/migrations/transform-5.md)
