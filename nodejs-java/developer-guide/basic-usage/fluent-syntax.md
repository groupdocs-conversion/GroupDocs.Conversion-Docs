---
id: fluent-syntax
url: conversion/nodejs-java/fluent-syntax
title: Fluent conversion syntax
weight: 20
description: "Sequential conversion workflow using GroupDocs.Conversion for Node.js via Java."
productName: GroupDocs.Conversion for Node.js via Java
hideChildren: False
---

In Node.js, start conversion with the `Converter` class. Pass the source path to the constructor, create the target convert options, and call `convert` with the output path. The following example converts a DOCX file to PDF.

```js
import { Converter, PdfConvertOptions } from '@groupdocs/groupdocs.conversion';

const converter = new Converter("sample.docx");
converter.convert("converted.pdf", new PdfConvertOptions());
```

To supply format-specific load options, pass them as the second constructor argument. See [Loading documents]({{< ref "conversion/nodejs-java/developer-guide/advanced-usage/loading/" >}}) for details.

```js
import { Converter, PdfConvertOptions, WordProcessingLoadOptions } from '@groupdocs/groupdocs.conversion';

const loadOptions = new WordProcessingLoadOptions();
loadOptions.setHideComments(true);

const converter = new Converter("sample.docx", loadOptions);
converter.convert("converted.pdf", new PdfConvertOptions());
```
