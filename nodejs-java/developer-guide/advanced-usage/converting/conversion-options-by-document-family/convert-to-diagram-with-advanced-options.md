---
id: convert-to-diagram-with-advanced-options
url: conversion/nodejs-java/convert-to-diagram-with-advanced-options
title: Convert to diagram formats with advanced options
weight: 22
description: "Convert to diagram formats with advanced options using GroupDocs.Conversion for Node.js via Java."
productName: GroupDocs.Conversion for Node.js via Java
hideChildren: False
---

Use `DiagramConvertOptions` to select the output format. Enable auto-fit to size the output page to the drawing content.

```js
import { Converter, DiagramConvertOptions, DiagramFileType } from '@groupdocs/groupdocs.conversion';

const options = new DiagramConvertOptions();
options.setFormat(DiagramFileType.Vsdx);
options.setAutoFitPageToDrawingContent(true);

const converter = new Converter("drawing.vsdx");
converter.convert("fitted.vsdx", options);
```
