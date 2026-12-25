---
title: Local search based on lunr.js
keywords:
    - search
    - lunr
    - solr
    - search
---

# Local search based on lunr.js

### Configuration

```yaml
search:
  provider: local
  tolerance: 2
  confidence: phrased
```

#### confidence

Toggles the mode of additional search result ranking.

`confidence: phrased` - default value. Additionally ranks results by the length of the found phrase.

`confidence: sparsed` - Uses the standard ranking from LunrJS. That is, it simply counts the number of words found in the document, without considering the distance between them.

#### tolerance

Toggles the search query range.

`tolerance: 0` - Searches for exact word matches.

`tolerance: 1` - If there are not enough results with `tolerance=0`, searches for "tails", i.e. `word*`.

`tolerance: 2` - (default) If there are not enough results with `tolerance=1`, searches for "caps", i.e. `*word*`.

### Filter results by guide {#search-group}

Starting with CLI 5.75.0, readers can narrow local search to one guide in an HTML build. Enable `search.provider: local` in [`.yfm`](../settings.md#search-local), then mark items in [`toc.yaml`](./toc.md#structure).

```yaml
items:
  - name: Overview
    href: index.md
  - name: Mail
    searchGroup: true
    include:
      mode: link
      path: mail/toc.yaml
  - name: Files
    searchGroup:
      title: Drive
    items:
      - name: Upload a file
        href: files/upload.md
      - name: Share a file
        href: files/share.md
```

Search for a word that occurs in both guides. Select **Mail** in the suggestions and open advanced search. The selection carries over to the results page. Choose **Drive** to search only the two file articles. **All** also includes the overview.

- `searchGroup: true` uses the item name, here **Mail**. Set `searchGroup.title` to change the filter label without renaming the TOC item, or if the item has no name.
- Pages inherit the closest group, including pages in a linked TOC. A nested group takes precedence. If the same page occurs in several groups, the first grouped occurrence wins.
- The menu lists groups in TOC order after conditions and includes are resolved. It only shows groups with indexed pages in the current language. Headings with `labeled: true` do not create submenus. Groups with the same name under the same heading in one TOC share a single option.
- Changing the group preserves the query and tags and returns to the first page. The `searchGroup` URL parameter stores the group ID. Renaming a group or its labeled parent can change this ID. An unknown ID selects **All**.

To test the build, serve its output directory over HTTP. Opening HTML files directly from disk may prevent the search worker from loading.

### Architecture

LunrJS builds the search index when the documentation is built and searches it synchronously.
This imposes a number of limitations on the system:

#### Size

The search index can be quite large. On average, it takes up three times more space than the volume of textual information in the indexed documents.

Moreover, the index is re-initialized on every new documentation tab (at the moment of focus on the search element).

This can negatively affect the amount of memory used by the browser and the speed of search result initialization.

If the search index exceeds 100Mb, you should consider integrating with another search engine.

You can check the index size in the built documentation directory under `_search/<lang>/*-index.js`.

#### Synchrony

Because LunrJS has a synchronous implementation, most of its logic is moved to a WebWorker.

WebWorker has [a number of limitations](https://stackoverflow.com/questions/21408510/chrome-cant-load-web-worker) regarding file system access if you open the documentation fully locally (`file:///some-documentation`).

The implementation in Diplodoc tries to work around these limitations, but does not guarantee that everything will work under future browser policies.

### Issues

Report issues with local search to the [issues](https://github.com/diplodoc-platform/search-extension/issues) of the corresponding project.
