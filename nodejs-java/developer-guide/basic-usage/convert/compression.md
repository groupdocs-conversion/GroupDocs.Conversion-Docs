---
id: convert-compression
url: conversion/nodejs-java/convert/compression
title: Convert compression formats
linkTitle: Archives
weight: 80
description: "In this article, you will learn how to extract compressed files and convert them to desired format with GroupDocs.Conversion for Node.js via Java."
keywords: Convert from ZIP, Convert from RAR, Convert from TGZ, Convert from 7Z
productName: GroupDocs.Conversion for Node.js via Java
toc: True
structuredData:
  showOrganization: True
  application:
    name: Convert compressed file in Node.js
    description: Convert content from a ZIP file to PDF natively with high performance using Node.js and GroupDocs.Conversion for Node.js via Java APIs
    productCode: conversion
    productPlatform: nodejs-java
  showVideo: True

---

## About compression file formats

File compression is a process aimed at reducing file sizes by eliminating unnecessary data. This compression technique enables the creation of smaller file archives, simplifying the transfer and backup of large files or file collections. Additionally, compressed files facilitate faster and more convenient downloads while maximizing the storage capacity of removable media. Below, we are going to guide you on converting the most popular compression file formats using GroupDocs.Conversion.

## Supported compression file conversions

{{< include file="/conversion/nodejs-java/_includes/supported-conversions/compression.md" type="page" >}}

## Extract and convert from an archive

Using [GroupDocs.Conversion](https://products.groupdocs.com/conversion/nodejs-java), you can convert the archive content to your desired format.

To illustrate, here is a code sample showcasing how to convert the content of a ZIP archive to PDF format. Each converted item is written to the same output path:

{{< tabs "convert-archive-content-to-pdf">}}
{{< tab "JavaScript" >}}
```js
import { CompressionLoadOptions, Converter, PdfConvertOptions } from '@groupdocs/groupdocs.conversion';

const loadOptions = new CompressionLoadOptions();
loadOptions.setDepth(3);

const converter = new Converter("sample.zip", loadOptions);
converter.convert("converted.pdf", new PdfConvertOptions());
```
{{< /tab >}}
{{< /tabs >}}
With this code snippet, you can convert the content of a ZIP archive to PDF format using GroupDocs.Conversion for Node.js via Java.

{{< alert style="info" >}}
Refer to the [API reference](https://reference.groupdocs.com/conversion/nodejs-java/com.groupdocs.conversion.options.convert/) for more conversion options and customizations.
{{< /alert >}}

## Convert to another archive format

To change an archive's format while retaining its files, load the source archive and convert it with `CompressionConvertOptions`:

```js
import { CompressionConvertOptions, CompressionFileType, Converter } from '@groupdocs/groupdocs.conversion';

const options = new CompressionConvertOptions();
options.setFormat(CompressionFileType.Zip);

const converter = new Converter("sample.7z");
converter.convert("converted.zip", options);
```

To configure a source format or password, see [Load compression document with options]({{< ref "conversion/nodejs-java/developer-guide/advanced-usage/loading/load-options-for-different-document-types/load-compression-document-with-options.md" >}}). For more archive-to-archive examples, see [Convert archive formats]({{< ref "conversion/nodejs-java/developer-guide/advanced-usage/converting/conversion-options-by-document-family/convert-to-compression-with-advanced-options.md" >}}).
