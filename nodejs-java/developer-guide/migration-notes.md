---
id: migration-notes
url: conversion/nodejs-java/migration-notes
title: Migration notes
weight: 5
description: "How to migrate from earlier versions of GroupDocs.Conversion for Node.js via Java"
keywords: 
productName: GroupDocs.Conversion for Node.js via Java
hideChildren: False
toc: True
---
## Why migrate?
  
Here are the key reasons to use the new updated API provided by GroupDocs.Conversion for Node.js via Java since version 20.2:

* The [**Converter**](https://reference.groupdocs.com/conversion/nodejs-java/com.groupdocs.conversion/Converter) class was introduced as a **single entry point** to manage the document conversion process to any supported file format (instead of the **ConversionHander** class from previous versions).
* The overall **conversion speed improved** dramatically by saving each page as soon as it was converted, not when all pages list were converted.
* Product architecture was redesigned from scratch in order to **decrease memory usage** (from 10% to 400% approx. depending on the document type).
* Document **conversion options were simplified** for easy control over document conversion and saving processes. 

## How to migrate?

Here is a brief comparison of how to convert a document into PDF format using old API and new one.  

**Old coding style**

```js
import { PdfFileType } from '@groupdocs/groupdocs.conversion';

const documentPath = "sample.docx";
const outputPath = "C:\\output\\converted.pdf";

const conversionHandler = Common.getConversionHandler();

const saveOptions = new PdfSaveOptions();
saveOptions.setConvertFileType(PdfFileType.Pdf);

const convertedDocumentPath = conversionHandler.convert(documentPath, saveOptions);
convertedDocumentPath.save("C:\\output\\converted.pdf");
```

**New coding style**

```js
import { Converter, PdfConvertOptions } from '@groupdocs/groupdocs.conversion';

const converter = new Converter("C:\\sample.docx");
converter.convert("C:\\output\\converted.pdf", new PdfConvertOptions());
```

For more code examples and specific use cases please refer to our [Developer Guide]({{< ref "conversion/nodejs-java/developer-guide/_index.md" >}}) documentation or [GitHub](https://github.com/groupdocs-conversion/GroupDocs.Conversion-for-Node.js-via-Java) samples and showcases.
