---
id: load-document-from-stream
url: conversion/nodejs-java/load-document-from-stream
title: Load document from stream
weight: 2
description: "This article demonstrates how to convert document presented as stream using GroupDocs.Conversion for Node.js via Java API."
keywords: Convert document from stream, Convert file
productName: GroupDocs.Conversion for Node.js via Java
hideChildren: False
---
There might be a case when your file is not physically located on the disk. Instead, you have the file in the form of a stream. In this case, to avoid the overhead of saving the stream as a file on disk, [**GroupDocs.Conversion**](https://products.groupdocs.com/conversion/nodejs-java) enables you to convert the file streams directly.

To load a file from a stream, follow these steps:

1. Read the Node.js stream with `readDataFromStream`.
2. Create a stream supplier with `StreamHelper.getInputStreamSupplier`.
3. Pass the supplier to the `Converter` class constructor.

The following code snippet serves this purpose:

```js
import { createReadStream } from 'fs';
import { Converter, PdfConvertOptions, StreamHelper, readDataFromStream } from '@groupdocs/groupdocs.conversion';

const readStream = createReadStream("sample.docx");
const stream = await readDataFromStream(readStream);
const streamSupplier = StreamHelper.getInputStreamSupplier(stream);

const converter = new Converter(streamSupplier);
converter.convert("LoadDocumentFromStream.pdf", new PdfConvertOptions());
```

The snippet above uses the [createReadStream](https://nodejs.org/api/fs.html#filehandlecreatereadstreamoptions) method. Similarly, you can use any other type of stream. Just make sure that the source stream contains any of the [supported file formats]({{< ref "conversion/nodejs-java/getting-started/supported-document-formats.md" >}}).
