---
id: load-document-from-azure-blob-storage
url: conversion/nodejs-java/load-document-from-azure-blob-storage
title: Load document from Azure Blob Storage
weight: 6
description: "This article demonstrates how to convert document stored in Azure Blob storage using GroupDocs.Conversion for Node.js via Java API."
keywords: Convert document from Azure Blob storage, Convert file
productName: GroupDocs.Conversion for Node.js via Java
hideChildren: False
---
The following code snippet shows how to convert a document from Azure Blob Storage:

{{< alert style="info" >}}
This example uses the Azure Storage Blob SDK for Node.js. Install it with `npm install @azure/storage-blob`.
{{< /alert >}}

{{< tabs "load-document-from-azure-blob-storage" >}}
{{< tab "JavaScript" >}}
```js
import { BlobServiceClient } from '@azure/storage-blob';
import { Converter, PdfConvertOptions, StreamHelper, readDataFromStream } from '@groupdocs/groupdocs.conversion';

const connectionString = 'DefaultEndpointsProtocol=https;AccountName=account;AccountKey=key;EndpointSuffix=core.windows.net';
const blobServiceClient = BlobServiceClient.fromConnectionString(connectionString);
const containerClient = blobServiceClient.getContainerClient('my-container');
const blobClient = containerClient.getBlobClient('sample.docx');

const download = await blobClient.download();
const stream = await readDataFromStream(download.readableStreamBody);
const converter = new Converter(StreamHelper.getInputStreamSupplier(stream));
converter.convert('converted.pdf', new PdfConvertOptions());

console.log('Source document converted successfully. Check output in converted.pdf');
```
{{< /tab >}}
{{< /tabs >}}
