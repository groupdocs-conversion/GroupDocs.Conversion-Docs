---
id: load-diagram-document-with-options
url: conversion/nodejs-java/load-diagram-document-with-options
title: Load diagram documents with options
weight: 16
description: "Load diagram documents with options using GroupDocs.Conversion for Node.js via Java."
productName: GroupDocs.Conversion for Node.js via Java
hideChildren: False
---

Set a default font to use when the diagram refers to fonts that are unavailable on the system. Choose a fallback font installed in your environment.

```js
import { Converter, DiagramConvertOptions, DiagramFileType, DiagramLoadOptions } from '@groupdocs/groupdocs.conversion';

const loadOptions = new DiagramLoadOptions();
loadOptions.setDefaultFont("Arial");

const options = new DiagramConvertOptions();
options.setFormat(DiagramFileType.Vsdx);

const converter = new Converter("drawing.vsdx", loadOptions);
converter.convert("converted.vsdx", options);
```
