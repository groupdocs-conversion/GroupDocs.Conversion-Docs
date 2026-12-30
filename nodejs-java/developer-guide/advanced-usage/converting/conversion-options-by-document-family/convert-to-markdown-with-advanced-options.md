---
id: convert-to-markdown-with-advanced-options
url: conversion/nodejs-java/convert-to-markdown-with-advanced-options
title: Convert to Markdown with advanced options
weight: 25
description: "Convert to Markdown with advanced options using GroupDocs.Conversion for Node.js via Java."
productName: GroupDocs.Conversion for Node.js via Java
hideChildren: False
---

Use `WordProcessingConvertOptions` to select the output format. Use `MarkdownOptions` to embed exported images as Base64 in the Markdown output.

```js
import { Converter, MarkdownOptions, WordProcessingConvertOptions, WordProcessingFileType } from '@groupdocs/groupdocs.conversion';

const options = new WordProcessingConvertOptions();
options.setFormat(WordProcessingFileType.Md);

const markdown = new MarkdownOptions();
markdown.setExportImagesAsBase64(true);
options.setMarkdownOptions(markdown);

const converter = new Converter("document.docx");
converter.convert("document.md", options);
```
