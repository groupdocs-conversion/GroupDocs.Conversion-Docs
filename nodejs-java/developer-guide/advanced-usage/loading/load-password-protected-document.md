---
id: load-password-protected-document
url: conversion/nodejs-java/load-password-protected-document
title: Load password-protected document
weight: 3
description: "Learn this article and check how to load and convert password-protected documents using GroupDocs.Conversion for Node.js via Java API."
keywords: Load and convert password-protected document, Load and convert protected document, Load and convert document with password
productName: GroupDocs.Conversion for Node.js via Java
hideChildren: False
---
[**GroupDocs.Conversion**](https://products.groupdocs.com/conversion/nodejs-java) supports the conversion of documents that are protected with a password.

To load and convert a password-protected document, follow these steps:

1.   Create an instance of the [Converter](#) class and pass the source document path and the load options delegate as constructor parameters.
2.   Instantiate the appropriate [ConvertOptions](#) class e.g. (**[PdfConvertOptions](#)**, **[WordProcessingConvertOptions](#)**, **[SpreadsheetConvertOptions](#)** etc.)
3.   Call the [convert](#) method of the [Converter](#) class instance and pass the filename for the converted document and the instance of [ConvertOptions](#) from the previous step.

The following code snippet shows how to convert password-protected document:

```js
import { Converter, PdfConvertOptions, WordProcessingLoadOptions } from '@groupdocs/groupdocs.conversion';

const loadOptions = new WordProcessingLoadOptions()
loadOptions.setPassword("12345");

const converter = new Converter("sample_with_password.docx", loadOptions);
const convertOptions =  new PdfConvertOptions();
converter.convert("converted.pdf", convertOptions);
```
