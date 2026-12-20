---
id: convert-to-page-description-language-with-advanced-options
url: conversion/nodejs-java/convert-to-page-description-language-with-advanced-options
title: Convert to page description language formats with advanced options
weight: 26
description: "Convert to page description language formats with advanced options using GroupDocs.Conversion for Node.js via Java."
productName: GroupDocs.Conversion for Node.js via Java
hideChildren: False
---

Use `PageDescriptionLanguageConvertOptions` to select the output format. This example uses the source document layout for XPS output. Check [supported file formats](/conversion/nodejs-java/supported-file-formats/) for the source and target combination.

```js
import { Converter, PageDescriptionLanguageConvertOptions, PageDescriptionLanguageFileType } from '@groupdocs/groupdocs.conversion';

const options = new PageDescriptionLanguageConvertOptions();
options.setFormat(PageDescriptionLanguageFileType.Xps);

const converter = new Converter("document.docx");
converter.convert("document.xps", options);
```
