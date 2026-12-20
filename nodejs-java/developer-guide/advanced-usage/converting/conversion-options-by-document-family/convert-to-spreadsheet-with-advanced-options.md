---
id: convert-to-spreadsheet-with-advanced-options
url: conversion/nodejs-java/convert-to-spreadsheet-with-advanced-options
title: Convert to Spreadsheet with advanced options
weight: 5
description: "Follow this guide and learn how to convert documents to Excel and Open Document spreadsheets of XLS, XLSX, ODS, OTS formats  with zoom and other customizations using GroupDocs.Conversion for Node.js via Java."
keywords: Convert Excel, Convert to Excel, Convert to spreadsheet, Convert to XLS, Convert to XLSX
productName: GroupDocs.Conversion for Node.js via Java
hideChildren: False
---
[**GroupDocs.Conversion**](#) provides [SpreadsheetConvertOptions](#) to give you control over conversion result when convert to spreadsheet format. Along with [common convert options](#) from base class [SpreadsheetConvertOptions](#) has the following additional options:

*   [setFormat](#) specifies desired result document type. Available options are: *Xls, Xlsx, Xlsm, Xlsb, Ods, Ots, Xltx, Xlt, Xltm, Tsc, Xlam, Csv*.
*   [setPassword](#) whether the converted document will be password protected with the specified password.
*   [setZoom](#) specifies the zoom level in percentage.

The following code snippet shows how to convert to Spreadsheet with advanced options:

```js
import { Converter, SpreadsheetConvertOptions, SpreadsheetFileType } from '@groupdocs/groupdocs.conversion';

const converter = new Converter("sample.docx");
const convertOptions = new SpreadsheetConvertOptions();
convertOptions.setPageNumber(2);
convertOptions.setPagesCount(1);
convertOptions.setFormat(SpreadsheetFileType.Xls);
convertOptions.setZoom(150);

converter.convert("converted.xls", convertOptions);
```
