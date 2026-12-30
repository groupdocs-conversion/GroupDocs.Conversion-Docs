---
id: load-document-from-ftp
url: conversion/nodejs-java/load-document-from-ftp
title: Load document from FTP
weight: 4
description: "This article demonstrates how to convert document stored in FTP storage using GroupDocs.Conversion for Node.js via Java API."
keywords: Convert document from FTP storage, Convert file
productName: GroupDocs.Conversion for Node.js via Java
hideChildren: False
---
The following code snippet shows how to convert a document from FTP:

{{< alert style="info" >}}
This example uses the `basic-ftp` package. Install it with `npm install basic-ftp`.
{{< /alert >}}

{{< tabs "load-document-from-ftp" >}}
{{< tab "JavaScript" >}}
```js
import { Client } from 'basic-ftp';
import { PassThrough } from 'stream';
import { Converter, PdfConvertOptions, StreamHelper, readDataFromStream } from '@groupdocs/groupdocs.conversion';

const client = new Client();
await client.access({
  host: 'ftp.example.com',
  user: 'anonymous',
  password: 'guest',
});

const passThrough = new PassThrough();
const reading = readDataFromStream(passThrough);
await client.downloadTo(passThrough, 'sample.doc');
const stream = await reading;
client.close();

const converter = new Converter(StreamHelper.getInputStreamSupplier(stream));
converter.convert('converted.pdf', new PdfConvertOptions());

console.log('Source document converted successfully. Check output in converted.pdf');
```
{{< /tab >}}
{{< /tabs >}}
