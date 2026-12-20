---
id: convert-xml-as-datasource-to-spreadsheet-csv-json
url: conversion/nodejs-java/convert-xml-as-datasource-to-spreadsheet-csv-json
title: Convert XML as a data source to a Spreadsheet, CSV or JSON
weight: 13
description: "Learn how to convert a XML document as a data source to a spreadsheet, CSV or JSON using GroupDocs.Conversion for Node.js via Java."
keywords: XML to Excel, XML to a spreadsheet, XML as a data source to XLSX, Convert XML to Excel, XML to CSV, XML to JSON
productName: GroupDocs.Conversion for Node.js via Java
hideChildren: False
---

[GroupDocs.Conversion](https://products.groupdocs.com/conversion/nodejs-java/) allows you to use XML as a structured data source and convert it into various formats such as `Spreadsheet` (XLSX), `CSV`, or `JSON`. This flexibility is beneficial for analyzing data, processing it, or integrating it into other applications.

## Convert XML to Spreadsheet (XLSX)

{{< tabs "convert-xml-data-source-to-spreadsheet">}}
{{< tab "JavaScript" >}}
```js
import { Converter, SpreadsheetConvertOptions, XmlLoadOptions } from '@groupdocs/groupdocs.conversion';

const loadOptions = new XmlLoadOptions();
loadOptions.setUseAsDataSource(true);

const converter = new Converter("data.xml", loadOptions);
converter.convert("converted.xlsx", new SpreadsheetConvertOptions());
```
{{< /tab >}}
{{< tab "data.xml" >}}  
{{< tab-text >}}
`data.xml` is sample file used in this example. Click [here](/conversion/nodejs-java/_sample_files/developer-guide/converting-documents/convert-xml-as-datasource-to-spreadsheet-csv-json/data.xml) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "converted.xlsx" >}}  
{{< tab-text >}}
`converted.xlsx` is converted XLSX document. Click [here](/conversion/nodejs-java/_sample_files/developer-guide/converting-documents/convert-xml-as-datasource-to-spreadsheet-csv-json/converted.xlsx) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< /tabs >}}

## Convert XML to CSV

{{< tabs "convert-xml-data-source-to-csv">}}
{{< tab "JavaScript" >}}
```js
import { Converter, SpreadsheetConvertOptions, SpreadsheetFileType, XmlLoadOptions } from '@groupdocs/groupdocs.conversion';

const loadOptions = new XmlLoadOptions();
loadOptions.setUseAsDataSource(true);

const options = new SpreadsheetConvertOptions();
options.setFormat(SpreadsheetFileType.Csv);

const converter = new Converter("data.xml", loadOptions);
converter.convert("converted.csv", options);
```
{{< /tab >}}
{{< tab "data.xml" >}}  
{{< tab-text >}}
`data.xml` is sample file used in this example. Click [here](/conversion/nodejs-java/_sample_files/developer-guide/converting-documents/convert-xml-as-datasource-to-spreadsheet-csv-json/data.xml) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "converted.csv" >}}  
{{< tab-text >}}
`converted.csv` is converted CSV document. Click [here](/conversion/nodejs-java/_sample_files/developer-guide/converting-documents/convert-xml-as-datasource-to-spreadsheet-csv-json/converted.csv) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< /tabs >}}

## Convert XML to JSON

{{< tabs "convert-xml-data-source-to-json">}}
{{< tab "JavaScript" >}}
```js
import { Converter, WebConvertOptions, WebFileType, XmlLoadOptions } from '@groupdocs/groupdocs.conversion';

const loadOptions = new XmlLoadOptions();
loadOptions.setUseAsDataSource(true);

const options = new WebConvertOptions();
options.setFormat(WebFileType.Json);

const converter = new Converter("data.xml", loadOptions);
converter.convert("converted.json", options);
```
{{< /tab >}}
{{< tab "data.xml" >}}  
{{< tab-text >}}
`data.xml` is sample file used in this example. Click [here](/conversion/nodejs-java/_sample_files/developer-guide/converting-documents/convert-xml-as-datasource-to-spreadsheet-csv-json/data.xml) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "converted.json" >}}  
{{< tab-text >}}
`converted.json` is converted JSON file. Click [here](/conversion/nodejs-java/_sample_files/developer-guide/converting-documents/convert-xml-as-datasource-to-spreadsheet-csv-json/converted.json) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< /tabs >}}

### Key Notes:

#### XML as a Data Source:
The [XmlLoadOptions.setUseAsDataSource(true)](https://reference.groupdocs.com/conversion/nodejs-java/com.groupdocs.conversion.options.load/xmlloadoptions/#setUseAsDataSource-boolean-) treats the XML file as a structured data source, making it suitable for tabular formats (like Spreadsheet or CSV) or hierarchical formats (like JSON).
#### Conversion Options:
- [SpreadsheetConvertOptions](https://reference.groupdocs.com/conversion/nodejs-java/com.groupdocs.conversion.options.convert/spreadsheetconvertoptions/): Used for converting XML to Spreadsheet or CSV.
- [WebConvertOptions](https://reference.groupdocs.com/conversion/nodejs-java/com.groupdocs.conversion.options.convert/webconvertoptions/): Used for converting XML to JSON.
#### Output File Formats:
- XLSX for Excel spreadsheets.
- CSV for comma-separated values.
- JSON for structured web-friendly data.

These examples allow seamless integration of XML data into your workflows, whether for analysis, reporting, or web development.
