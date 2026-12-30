---
id: load-ebook-document-with-options
url: conversion/nodejs-java/load-ebook-document-with-options
title: Load eBook documents with options
weight: 14
description: "Load eBook documents with options using GroupDocs.Conversion for Node.js via Java."
productName: GroupDocs.Conversion for Node.js via Java
hideChildren: False
---

Use `EpubLoadOptions` for EPUB input. It selects EPUB as the source format. Pair it with `PdfConvertOptions` to produce a PDF with fixed pagination.

```js
import { Converter, EpubLoadOptions, PdfConvertOptions } from '@groupdocs/groupdocs.conversion';

const loadOptions = new EpubLoadOptions();
const converter = new Converter("book.epub", loadOptions);
converter.convert("converted.pdf", new PdfConvertOptions());
```
