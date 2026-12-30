---
id: how-to-use-custom-cache-implementation
url: conversion/nodejs-java/how-to-use-custom-cache-implementation
title: How to use custom cache implementation
weight: 1
description: "Follow this guide and learn how to cache conversion results with GroupDocs.Conversion for Node.js via Java API."
keywords: Custom cache for GroupDocs.Conversion
productName: GroupDocs.Conversion for Node.js via Java
hideChildren: False
---

[**GroupDocs.Conversion**](https://products.groupdocs.com/conversion/nodejs-java) provides built-in caching for improved performance. Use `FileCache` or `MemoryCache`, or implement a custom cache and assign it through `ConverterSettings`.

## Cache conversion results on disk

```js
import { Converter, ConverterSettings, FileCache, PdfConvertOptions } from '@groupdocs/groupdocs.conversion';

const settings = new ConverterSettings();
settings.setCache(new FileCache("cache"));

const converter = new Converter("professional-services.pdf", settings);
const options = new PdfConvertOptions();

console.time("first");
converter.convert("converted.pdf", options);
console.timeEnd("first");

console.time("second");
converter.convert("converted-1.pdf", options);
console.timeEnd("second");
```

The second conversion reuses the cached result and is typically faster than the first conversion.
