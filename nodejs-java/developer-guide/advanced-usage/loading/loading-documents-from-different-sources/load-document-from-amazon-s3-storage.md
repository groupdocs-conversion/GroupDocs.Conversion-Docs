---
id: load-document-from-amazon-s3-storage
url: conversion/nodejs-java/load-document-from-amazon-s3-storage
title: Load document from Amazon S3 Storage
weight: 5
description: "This article demonstrates how to convert document stored in Amazon S3 storage using GroupDocs.Conversion for Node.js via Java API."
keywords: Convert document from Amazon S3 storage, Convert file
productName: GroupDocs.Conversion for Node.js via Java
hideChildren: False
---
The following code snippet shows how to convert a document from Amazon S3 Storage:

{{< alert style="info" >}}
This example uses the AWS SDK for JavaScript v3. Install it with `npm install @aws-sdk/client-s3`.
{{< /alert >}}

{{< tabs "load-document-from-amazon-s3-storage" >}}
{{< tab "JavaScript" >}}
```js
import { S3Client, GetObjectCommand } from '@aws-sdk/client-s3';
import { Converter, PdfConvertOptions, StreamHelper, readDataFromStream } from '@groupdocs/groupdocs.conversion';

const s3 = new S3Client({
  region: 'us-east-2',
  credentials: {
    accessKeyId: '<AWS accesskey>',
    secretAccessKey: '<AWS secretkey>',
  },
});

const response = await s3.send(new GetObjectCommand({
  Bucket: 'my-bucket',
  Key: 'sample.docx',
}));

const stream = await readDataFromStream(response.Body);
const converter = new Converter(StreamHelper.getInputStreamSupplier(stream));
converter.convert('converted.pdf', new PdfConvertOptions());

console.log('Source document converted successfully. Check output in converted.pdf');
```
{{< /tab >}}
{{< /tabs >}}
