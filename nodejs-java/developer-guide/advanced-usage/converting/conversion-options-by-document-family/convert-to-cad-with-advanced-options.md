---
id: convert-to-cad-with-advanced-options
url: conversion/nodejs-java/convert-to-cad-with-advanced-options
title: Convert to CAD with advanced options
weight: 21
description: "Convert to CAD with advanced options using GroupDocs.Conversion for Node.js via Java."
productName: GroupDocs.Conversion for Node.js via Java
hideChildren: False
---

Use `CadConvertOptions` to select the output format. Use `CadLoadOptions` to select a named layout in the source drawing. This example requests the Model layout and saves DXF.

```js
import java from 'java';
import { CadConvertOptions, CadFileType, CadLoadOptions, Converter } from '@groupdocs/groupdocs.conversion';

const options = new CadConvertOptions();
options.setFormat(CadFileType.Dxf);

const loadOptions = new CadLoadOptions();
loadOptions.setLayoutNames(java.newArray('java.lang.String', ['Model']));

const converter = new Converter("drawing.dwg", loadOptions);
converter.convert("drawing.dxf", options);
```
