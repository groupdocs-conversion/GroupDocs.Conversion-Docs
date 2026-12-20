---
id: save-file-to-local-disk
url: conversion/nodejs-java/save-file-to-local-disk
title: Saving a File to Local Disk
weight: 1
description: "This article demonstrates how to convert files stored on local disk using GroupDocs.Conversion for Node.js via Java API."
keywords: Convert local file, Convert file
productName: GroupDocs.Conversion for Node.js via Java
hideChildren: False
---
To save the conversion results to a local disk, call `convert` with the output file path and convert options.

- `filePath` is the path where the output file will be saved.
- `convertOptions` specifies the conversion settings.

The following code snippet demonstrates how to convert a Word document to PDF and save it on the local disk:

```js
import { Converter, PdfConvertOptions } from '@groupdocs/groupdocs.conversion';

const converter = new Converter("business-plan.docx");
converter.convert("business-plan.pdf", new PdfConvertOptions());
```
