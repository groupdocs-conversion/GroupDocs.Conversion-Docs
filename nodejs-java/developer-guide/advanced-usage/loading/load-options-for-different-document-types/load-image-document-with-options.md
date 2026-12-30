---
id: load-image-document-with-options
url: conversion/nodejs-java/load-image-document-with-options
title: Load image documents with options
weight: 17
description: "Load image documents with options using GroupDocs.Conversion for Node.js via Java."
productName: GroupDocs.Conversion for Node.js via Java
hideChildren: False
---

Use `ImageLoadOptions` to configure the input before conversion. This example resets the imaging engine’s font folders before loading. To turn raster text into searchable text, see [Convert images using OCR](/conversion/nodejs-java/convert/image-with-ocr/).

```js
import { Converter, ImageLoadOptions, PdfConvertOptions } from '@groupdocs/groupdocs.conversion';

const loadOptions = new ImageLoadOptions();
loadOptions.setResetFontFolders(true);

const converter = new Converter("scan.png", loadOptions);
converter.convert("converted.pdf", new PdfConvertOptions());
```

HEIC images require a decoder supplied through `RasterImageLoadOptions.setHeicConnector(...)`. See [Convert HEIC images](/conversion/nodejs-java/convert/image/#convert-heic-images).
