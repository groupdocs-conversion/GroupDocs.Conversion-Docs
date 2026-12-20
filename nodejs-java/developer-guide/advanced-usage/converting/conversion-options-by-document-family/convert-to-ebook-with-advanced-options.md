---
id: convert-to-ebook-with-advanced-options
url: conversion/nodejs-java/convert-to-ebook-with-advanced-options
title: Convert to eBook formats with advanced options
weight: 23
description: "Convert to eBook formats with advanced options using GroupDocs.Conversion for Node.js via Java."
productName: GroupDocs.Conversion for Node.js via Java
hideChildren: False
---

Use `EBookConvertOptions` to select the output format. This DOCX example produces reflowable EPUB. The reader controls how it paginates reflowable content.

```js
import { Converter, EBookConvertOptions, EBookFileType } from '@groupdocs/groupdocs.conversion';

const options = new EBookConvertOptions();
options.setFormat(EBookFileType.Epub);

const converter = new Converter("book.docx");
converter.convert("book.epub", options);
```
