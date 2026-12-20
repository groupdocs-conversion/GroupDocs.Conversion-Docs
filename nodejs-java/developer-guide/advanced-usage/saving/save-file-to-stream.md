---
id: save-file-to-stream
url: conversion/nodejs-java/save-file-to-stream
title: Saving a File to an Output Stream
weight: 4
description: "This article demonstrates how to convert a file and save it as a stream using GroupDocs.Conversion for Node.js via Java API."
keywords: Convert file to stream, Convert to stream
productName: GroupDocs.Conversion for Node.js via Java
hideChildren: False
---
To save the conversion results directly to a stream, pass a callback that returns the destination stream to `convert`.

This approach is useful when you want to process the converted file in memory, send it over a network, or integrate with APIs that require stream-based file handling.

```js
import java from 'java';
import { Converter, PdfConvertOptions } from '@groupdocs/groupdocs.conversion';

const ByteArrayOutputStream = java.import('java.io.ByteArrayOutputStream');
const outputStream = new ByteArrayOutputStream();

const converter = new Converter("business-plan.docx");
converter.convert(() => outputStream, new PdfConvertOptions());

console.log("Converted bytes:", outputStream.size());
```
