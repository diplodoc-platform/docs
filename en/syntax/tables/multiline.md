# Multiline tables

Tables that support not only simple content inside cells, such as [inline formatting](../base.md#line), [links](../links.md), etc., but also complex content, for example, [lists](../lists.md), [code blocks](../code.md), and even other tables.

Multiline tables support [cell merging](#span).

## Syntax {#syntax}

* the table starts with `#|` and ends with `|#`;
* rows start and end with `||`;
* cells are separated by the `|` character.

{% note tip "Table headers" %}

To mark header rows, use the table attribute `header-rows`. For more details, see the section [Header rows](#header-rows).

{% endnote %}

```markdown
#|
|:{header-rows="1"}
|| Header1 | Header2 ||
|| Text | Text ||
|#
```

**Result:**

#|
|:{header-rows="1"}
|| Header1 | Header2 ||
|| Text | Text ||
|#

## Multiline text {#multirow}

You can place any multiline text in a table cell. For example, lists. 

```markdown
#|
||Text
on two lines
|
- Text 1
- Text 2
- Text 3
- Text 4||
|#
```

**Result:**

#|
||Text
on two lines
|
- Text 1
- Text 2
- Text 3
- Text 4||
|#

Or even another table:

```markdown
#|
|| 1
|

Text above the nested table

#|
|| 5
| 6||
|| 7
| 8||
|#

Text below the nested table||
|| 3
| 4||
|#
```

**Result**

#|
|| 1
|

Text above the nested table

#|
|| 5
| 6||
|| 7
| 8||
|#

Text below the nested table||
|| 3
| 4||
|#

## Table attributes {#attributes}

You can set attributes for a table at three levels: for the entire table, for an individual row, and for an individual cell.

| Level  | Syntax       | Where it is located                                                                |
| -------- | --------------- | -------------------------------------------------------------------------------- |
| Table  | `\|:{ ... }`    | On a separate line between `#\|` and the first row `\|\|`                          |
| Line   | `\|\|:{ ... }`  | On the same line as `\|\|`, immediately after it                                  |
| Cell   | `::{ ... }`     | At the beginning of the cell content, immediately after `\|` (or after `\|\|:{ ... }` for the first cell of a row) |

Attributes for the entire table are set on a separate line between `#|` and the first row `||`:

```markdown
#|
|:{class="example"}
|| Header1 | Header2 ||
|| Text | Text ||
|#
```

Row attributes are set immediately after the opening `||`:

```markdown
#|
||:{class="example"} Header1 | Header2 ||
|| Text | Text ||
|#
```

Cell attributes are set at the beginning of its content. For the first cell of a row, immediately after `||` (or after the row attributes, if any), and for the rest, immediately after `|`:

```markdown
#|
||::{align="center"} Header1 | Header2 ||
|| Text |::{align="top-right"} Text ||
|#
```

{% note tip "Formatting rules" %}

- Each attribute block must be on the same line as its delimiter: a line break between `||` / `|` and the attribute block disables their recognition, and the text becomes part of the cell content.
- Spaces are not allowed between `||` and `:{` (row attributes).
- Spaces are not allowed between `|` and `::{` (cell attributes, except for the first cell of a row).
- After `||:{...}` before `::{...}` of the first cell on the same line, spaces and tabs are allowed.
- A line with table attributes (`|:{ ... }`) can occur multiple times between `#|` and the first line `||`; when keys match, later values override earlier ones.

{% endnote %}

## Header rows {#header-rows}

To mark the first N rows of a table as header rows, use the table attribute `header-rows="N"`. Header rows are rendered as `<th scope="col">` instead of `<td>`.

The value of `N` must be a positive integer.

```markdown
#|
|:{header-rows="1"}
|| Header1 | Header2 | Header3 ||
|| Text | Text | Text ||
|| Text | Text | Text ||
|#
```

**Result**

#|
|:{header-rows="1"}
|| Header1 | Header2 | Header3 ||
|| Text | Text | Text ||
|| Text | Text | Text ||
|#

## Custom cell sizes {#size}

Cell sizes can be controlled using attributes.    

{% list tabs %}

- Cell width

  To set a custom cell width, use the syntax `{style="width: 400px"}` inside the cell. 

  ```markdown
  #|
  |:{header-rows="1"}
  || Header1 {style="width: 400px"} | Header2 ||
  || Text | Text ||
  |#
  ```

  **Result**

  #|
  |:{header-rows="1"}
  || Header1 {style="width: 400px"} | Header2 ||
  || Text | Text ||
  |#

- Cell height

  To set a custom cell height, use the syntax `{style="height:100px"}` inside the cell.

  ```markdown
  #|
  |:{header-rows="1"}
  || Header1 {style="height:100px"} | Header2 ||
  || Text | Text ||
  |#
  ```

  **Result**

  #|
  |:{header-rows="1"}
  || Header1 {style="height:100px"} | Header2 ||
  || Text | Text ||
  |#

{% endlist %}


## Merging cells {#span}

Cells can be merged vertically using a cell with the "^" character:

```markdown
#|
|:{header-rows="1"}
|| Header1         | Header2   ||
|| Text spanning two rows  | Another text ||
|| ^                  | More text    ||
|#
```

**Result**

#|
|:{header-rows="1"}
|| Header1         | Header2   ||
|| Text spanning two rows  | Another text ||
|| ^                  | More text    ||
|#


Horizontal merging is supported via the ">" character:

```markdown
#|
|:{header-rows="1"}
|| Header1            | Header2   ||
|| Text spanning two columns  | >            ||
|| Another text          | More text    ||
|#
```

**Result**

#|
|:{header-rows="1"}
|| Header1            | Header2   ||
|| Text spanning two columns  | >            ||
|| Another text          | More text    ||
|#

Cell merge characters can be used together:

```markdown
#|
|:{header-rows="1"}
|| Header1                       | Header2   | Header3 ||
|| Text spanning two columns and two rows  | >            | Text      ||
|| ^                                | >            | More text  ||
|#
```

**Result**

#|
|:{header-rows="1"}
|| Header1                       | Header2   | Header3 ||
|| Text spanning two columns and two rows  | >            | Text      ||
|| ^                                | >            | More text  ||
|#

### Escaping cell merge characters

To get a cell with one of the merge characters, you can use escaping with "\",
i.e. "\^" and "\>". 

```markdown
#|
|:{header-rows="1"}
|| Header1                       | Header2 | Header3 ||
|| Text in one cell             | \>         | Text      ||
|| \^                               | \>         | More text  ||
|#
```

**Result**

#|
|:{header-rows="1"}
|| Header1                       | Header2 | Header3 ||
|| Text in one cell             | \>         | Text      ||
|| \^                               | \>         | More text  ||
|#

## Text alignment in cells {#cell-align}

Use `halign` (`start`, `center`, `end`) for horizontal alignment and `valign` (`top`, `center`, `bottom`) for vertical alignment. You can set each attribute independently.

```markdown
#|
|:{header-rows="1"}
|| Header1                              | Header2 | Header3 ||
||::{halign="center" valign="center"} Text spanning two columns and two rows | >          | Text      ||
|| ^                                       | >          | More text  ||
|#
```

**Result**

#|
|:{header-rows="1"}
|| Header1                              | Header2 | Header3 ||
||::{halign="center" valign="center"} Text spanning two columns and two rows | >          | Text      ||
|| ^                                       | >          | More text  ||
|#

### Deprecated syntax {#cell-align-legacy}

In Transform 5, a `{.cell-align-*}` class inside a cell still works and emits the `TABLE_CELL_ALIGN_CLASS` warning. Removal is planned for Transform 6. The `align` cell attribute is also deprecated and emits a warning.

| Old syntax | Place after the cell delimiter |
| --- | --- |
| `{.cell-align-top-left}` or `align="top-left"` | `::{halign="start" valign="top"}` |
| `{.cell-align-top-center}` or `align="top-center"` | `::{halign="center" valign="top"}` |
| `{.cell-align-top-right}` or `align="top-right"` | `::{halign="end" valign="top"}` |
| `{.cell-align-center}` or `align="center"` | `::{halign="center" valign="center"}` |
| `{.cell-align-bottom-left}` or `align="bottom-left"` | `::{halign="start" valign="bottom"}` |
| `{.cell-align-bottom-right}` or `align="bottom-right"` | `::{halign="end" valign="bottom"}` |

If the old braces contain other attributes, keep them and remove only the alignment class.

[How the CLI handles deprecation warnings](../../tools/docs/settings.md#deprecation-warnings)

[How to update markup with an agent](../index.md#transform-5-migration-skill)

## Opening in a modal window{#wide-content}

Wide tables are convenient to open in a modal window. In multiline tables, this is implemented using the attribute `{wide-content}`. The attribute is added immediately after the characters closing the table `|#`.

```markdown
#|
|:{header-rows="1"}
|| Header1 | Header2 ||
|| Text | Text ||
|| Text | Text ||
|| Text | Text ||
|# {wide-content}
```
**Result**

#|
|:{header-rows="1"}
|| Header1 | Header2 ||
|| Text | Text ||
|| Text | Text ||
|| Text | Text ||
|# {wide-content}

## Limiting table height{#sticky-header}

For simple and multiline tables, you can limit the height by adding the attribute `{sticky-header}`. If the table exceeds the screen size of the user's device, its header becomes fixed, the height is limited to the screen height, and the table content starts scrolling.

```markdown
#|
|:{header-rows="1"}
|| Header1                       | Header2 | Header3 ||
|| Text in one cell             | \>         | Text      ||
|| \^                               | \>         | More text  ||
|| Text in one cell             | \>         | Text      ||
...
|| \^                               | \>         | More text  ||
|| Text in one cell             | \>         | Text      ||
|| \^                               | \>         | **More text**  ||
|#

{sticky-header}
```

#|
|:{header-rows="1"}
|| Header1                       | Header2 | Header3 ||
|| Text in one cell             | \>         | Text      ||
|| \^                               | \>         | More text  ||
|| Text in one cell             | \>         | Text      ||
|| \^                               | \>         | **More text**  ||
|| Text in one cell             | \>         | Text      ||
|| \^                               | \>         | More text  ||
|| Text in one cell             | \>         | Text      ||
|| \^                               | \>         | **More text**  ||
|| Text in one cell             | \>         | Text      ||
|| \^                               | \>         | More text  ||
|| Text in one cell             | \>         | Text      ||
|| \^                               | \>         | **More text**  ||
|| Text in one cell             | \>         | Text      ||
|| \^                               | \>         | More text  ||
|| Text in one cell             | \>         | Text      ||
|| \^                               | \>         | **More text**  ||
|| Text in one cell             | \>         | Text      ||
|| \^                               | \>         | More text  ||
|| Text in one cell             | \>         | Text      ||
|| \^                               | \>         | **More text**  ||
|| Text in one cell             | \>         | Text      ||
|| \^                               | \>         | More text  ||
|| Text in one cell             | \>         | Text      ||
|| \^                               | \>         | **More text**  ||
|#

{sticky-header}
