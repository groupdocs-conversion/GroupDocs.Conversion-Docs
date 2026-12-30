---
id: convert-to-data-with-advanced-options
url: conversion/nodejs-java/convert-to-data-with-advanced-options
title: Convert to XML or JSON data with advanced options
weight: 9
description: "Learn how to convert documents to XML or JSON data using GroupDocs.Conversion for Node.js via Java."
keywords: Convert to JSON, Convert to XML
productName: GroupDocs.Conversion for Node.js via Java
hideChildren: False
---
[GroupDocs.Conversion](https://products.groupdocs.com/conversion/nodejs-java/) enables converting documents to web data formats such as JSON and XML with advanced customization options through the [WebConvertOptions](https://reference.groupdocs.com/conversion/nodejs-java/com.groupdocs.conversion.options.convert/webconvertoptions/) class. This class allows precise control over the conversion process, including specifying the output format via the [setFormat](https://reference.groupdocs.com/conversion/nodejs-java/com.groupdocs.conversion.options.convert/convertoptions/#setFormat-com.groupdocs.conversion.filetypes.FileType-) method.

## Supported Formats
The conversion supports multiple web data formats. To convert documents into JSON or XML, you must set the `Format` property to either `WebFileType.Json` or `WebFileType.Xml`.

## Convert CSV to JSON
Below is a code example demonstrating how to convert a CSV file to JSON format:

{{< tabs "convert-csv-to-json-advanced">}}
{{< tab "JavaScript" >}}
```js
import { Converter, WebConvertOptions, WebFileType } from '@groupdocs/groupdocs.conversion';

const options = new WebConvertOptions();
options.setFormat(WebFileType.Json);

const converter = new Converter("sample.csv");
converter.convert("converted.json", options);
```
{{< /tab >}}
{{< tab "sample.csv" >}}  
{{< tab-text >}}
`sample.csv` is sample file used in this example. Click [here](/conversion/nodejs-java/_sample_files/developer-guide/converting-documents/convert-to-data-with-advanced-options/sample.csv) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "converted.json" >}}  
{{< tab-text >}}
`converted.json` is converted JSON file. Click [here](/conversion/nodejs-java/_sample_files/developer-guide/converting-documents/convert-to-html-with-advanced-options/converted.json) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< /tabs >}}

By utilizing these options, you can generate tailored XML or JSON outputs suitable for integration with other systems or APIs.
