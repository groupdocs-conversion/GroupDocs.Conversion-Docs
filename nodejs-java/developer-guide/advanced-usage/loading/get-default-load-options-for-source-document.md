---
id: get-default-load-options-for-source-format
url: conversion/nodejs-java/get-default-load-options-for-source-format
title: Get default load options for a source format
weight: 1
description: "In this article, you will learn how to get default load options for a source format with GroupDocs.Conversion for Node.js via Java API."
keywords: Get default load options, Load options
productName: GroupDocs.Conversion for Node.js via Java
hideChildren: False
---
**[GroupDocs.Conversion](https://products.groupdocs.com/conversion/nodejs-java)** allows you to get default load options for the source document format. This will allow you to get default load options runtime, knowing the source format.

To get default options, follow these steps:

1.   Call the static [getPossibleConversions](https://reference.groupdocs.com/conversion/nodejs-java/com.groupdocs.conversion/converter/#getPossibleConversions--) method of the [Converter](https://reference.groupdocs.com/conversion/nodejs-java/com.groupdocs.conversion/converter/) class with source file extension as a parameter.
2.   From received possible conversion read the [LoadOptions](https://reference.groupdocs.com/conversion/nodejs-java/com.groupdocs.conversion.options.load/loadoptions/) property.
3.   Create an instance of the [Converter](https://reference.groupdocs.com/conversion/nodejs-java/com.groupdocs.conversion/converter/) class and pass source document path as a constructor parameter and load options from the previous step.
4.   Instantiate the appropriate [ConvertOptions](https://reference.groupdocs.com/conversion/nodejs-java/com.groupdocs.conversion.options.convert/convertoptions/) class e.g. (**[PdfConvertOptions](https://reference.groupdocs.com/conversion/nodejs-java/com.groupdocs.conversion.options.convert/pdfconvertoptions/)**, **[WordProcessingConvertOptions](https://reference.groupdocs.com/conversion/nodejs-java/com.groupdocs.conversion.options.convert/wordprocessingconvertoptions/)**, **[SpreadsheetConvertOptions](https://reference.groupdocs.com/conversion/nodejs-java/com.groupdocs.conversion.options.convert/spreadsheetconvertoptions/)** etc.).
5.   Call the [convert](https://reference.groupdocs.com/conversion/nodejs-java/com.groupdocs.conversion/converter/#convert-java.lang.String-com.groupdocs.conversion.options.convert.ConvertOptions-) method of the [Converter](https://reference.groupdocs.com/conversion/nodejs-java/com.groupdocs.conversion/converter/) class instance and pass filename for the converted document and the instance of [ConvertOptions](https://reference.groupdocs.com/conversion/nodejs-java/com.groupdocs.conversion.options.convert/convertoptions/) from the previous step.

The following code snippet shows how to get default load options for a Word processing document:

```js
import { Converter, PdfConvertOptions } from '@groupdocs/groupdocs.conversion';

const possibleConversions = Converter.getPossibleConversions("docx");
const loadOptions = possibleConversions.getLoadOptions();
loadOptions.setPassword("12345");

const converter = new Converter("password_protected.docx", loadOptions);
converter.convert("outputFile.pdf", new PdfConvertOptions());
```
