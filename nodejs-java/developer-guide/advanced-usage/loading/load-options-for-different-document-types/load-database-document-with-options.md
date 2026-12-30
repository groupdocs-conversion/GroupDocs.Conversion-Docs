---
id: load-database-document-with-options
url: conversion/nodejs-java/load-database-document-with-options
title: Load database documents with options
weight: 15
description: "Load database documents with options using GroupDocs.Conversion for Node.js via Java."
productName: GroupDocs.Conversion for Node.js via Java
hideChildren: False
---

Use `DatabaseLoadOptions.setFormat` to identify the input format explicitly. The example loads a SQL script and renders it to PDF.

```js
import { Converter, DatabaseFileType, DatabaseLoadOptions, PdfConvertOptions } from '@groupdocs/groupdocs.conversion';

const loadOptions = new DatabaseLoadOptions();
loadOptions.setFormat(DatabaseFileType.Sql);

const converter = new Converter("schema.sql", loadOptions);
converter.convert("converted.pdf", new PdfConvertOptions());
```
