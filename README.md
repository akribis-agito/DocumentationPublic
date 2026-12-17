# Agito documents

The current version of every published Agito document. To link to a document, use its address on this page, which always leads to its current version: `https://github.com/akribis-agito/DocumentationPublic#<id>`, for example `https://github.com/akribis-agito/DocumentationPublic#communication`.

| Document | Type | Version | PDF | Also |
|---|---|---|---|---|
| <a id="agd200"></a>AGD200 | Product manual | 3.5 | [English](https://github.com/akribis-agito/DocumentationPublic/releases/download/promotion-1.2/agd200.en.pdf) · [中文](https://github.com/akribis-agito/DocumentationPublic/releases/download/promotion-1.2/agd200.zh-CN.pdf) |  |
| <a id="ascii-programming"></a>Agito ASCII Protocol Programming Manual | User manual | 1.2 | [English](https://github.com/akribis-agito/DocumentationPublic/releases/download/promotion-1.21/ascii-programming.en.pdf) · [中文](https://github.com/akribis-agito/DocumentationPublic/releases/download/promotion-1.21/ascii-programming.zh-CN.pdf) |  |
| <a id="communication"></a>Communication | User manual | 3.5 | [English](https://github.com/akribis-agito/DocumentationPublic/releases/download/promotion-1.21/communication.en.pdf) · [中文](https://github.com/akribis-agito/DocumentationPublic/releases/download/promotion-1.21/communication.zh-CN.pdf) |  |
| <a id="keyword-reference"></a>Keyword Reference | User manual | 1.0 | [English](https://github.com/akribis-agito/DocumentationPublic/releases/download/promotion-1.23/keyword-reference.en.pdf) · [中文](https://github.com/akribis-agito/DocumentationPublic/releases/download/promotion-1.23/keyword-reference.zh-CN.pdf) | [Pages](https://github.com/akribis-agito/DocumentationPublic/tree/main/03%20USER%20MANUALS/00%20KEYWORD%20REFERENCE%20MANUAL) |

## About this repository

Nothing writes here except the promotion job of
[akribis-agito/Documentation](https://github.com/akribis-agito/Documentation),
`_tools/promotion/promote.py`, which also writes this README (AGITO-AN-001,
N19). This repository's main branch refuses every other push, so a pull request
here cannot be merged.

**To change a document, edit its source in Documentation and open the pull
request there.** A document is published here when its entry in Documentation's
`PROMOTION_WHITELIST.yaml` is approved (N31). The keyword reference is published
again whenever its source in Documentation changes, and its PDFs are built again
whenever their cover, version or revision history there changes too.

A document is published here as its renditions: its PDFs and, where it has
them, its HTML editions, as release assets, and its item in `promotion.json`. Only a document whose whitelist entry has
`publish: pages`, the keyword reference first, also has its pages in this
repository, at the path its item names, for browsing page by page or for
external tools.

Each promotion that changes this repository is tagged `promotion-1.N`. A
document's PDFs and HTML editions, one per language, are assets of the release
of the tag that first published its current version; `promotion.json` names
that release. The list above is written from the current items on every
promotion, each at the address `#<id>`, the id of its whitelist entry, so a
link to it keeps leading to the current version. The keyword reference's item also names, as `pdf_commit`, the
Documentation commit its PDFs were built from. A withdrawn document's PDFs and
HTML editions are deleted from every release; a superseded one's stay.
