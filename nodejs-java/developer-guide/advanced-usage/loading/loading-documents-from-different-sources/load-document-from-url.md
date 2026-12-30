---
id: load-document-from-url
url: conversion/nodejs-java/load-document-from-url
title: Load document from URL
weight: 3
description: "This article explains how to load PDF, Word, Excel, PowerPoint documents from URL when using GroupDocs.Conversion for Node.js via Java."
keywords: Load document from URL, Load document by URL GroupDocs.Conversion
productName: GroupDocs.Conversion for Node.js via Java
hideChildren: False
---
The following code snippet shows how to convert a document from a URL:

```js
import java from 'java';
import { Converter, PdfConvertOptions, StreamHelper } from '@groupdocs/groupdocs.conversion';

const URL = java.import('java.net.URL');
const url = 'https://github.com/groupdocs-conversion/GroupDocs.Conversion-for-Node.js-via-Java/blob/master/Examples/Resources/SampleFiles/sample.docx?raw=true';

const stream = new URL(url).openStream();
const streamSupplier = StreamHelper.getInputStreamSupplier(stream);

const converter = new Converter(streamSupplier);
converter.convert('loadDocumentFromUrl.pdf', new PdfConvertOptions());
```
