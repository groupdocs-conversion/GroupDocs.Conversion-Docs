---
id: convert-specific-pages
url: conversion/nodejs-java/convert-specific-pages
title: Convert specific pages
weight: 3
description: "This article demonstrates how to convert specific document pages by page number using GroupDocs.Conversion for Node.js via Java API."
keywords: Convert page, Convert pages, Convert specific pages
productName: GroupDocs.Conversion for Node.js via Java
hideChildren: False
---
[**GroupDocs.Conversion**](https://products.groupdocs.com/conversion/nodejs-java) also provides the feature to convert selected page number. 

To convert specific pages, follow these steps: 

1.   Create an instance of the [Converter](#) class and pass source document path as a constructor parameter.
2.   Instantiate the appropriate [ConvertOptions](#) class e.g. (**[PdfConvertOptions](#)**, **[WordProcessingConvertOptions](#)**, **[SpreadsheetConvertOptions](#)** etc.)
3.   Set the [setPages](#) property of the [ConvertOptions](#) instance to the list of desired page number to be converted.
*   Call the [convert](#) method of the [Converter](#) class instance and pass the filename of the converted document and the instance of [ConvertOptions](#) from the previous steps.

  
The following code snippet shows how to convert first and third pages from the source document:

```js
import java from 'java';
import { Converter, PdfConvertOptions } from '@groupdocs/groupdocs.conversion';

const ArrayList = java.import('java.util.ArrayList');

const converter = new Converter("sample.docx");
const convertOptions = new PdfConvertOptions();

const pages = new ArrayList();
pages.add(1);
pages.add(3);
convertOptions.setPages(pages);

converter.convert("outputSpecPages.pdf", convertOptions);
```
