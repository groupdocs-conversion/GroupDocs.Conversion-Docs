---
id: convert-to-compression-with-advanced-options
url: conversion/nodejs-java/convert-to-compression-with-advanced-options
title: Convert archive formats
weight: 19
description: "Convert archive formats with CompressionConvertOptions in GroupDocs.Conversion for Node.js via Java, including ZIP to ISO and GZIP to UUE."
keywords: CompressionConvertOptions, ZIP to ISO, ISO to ZIP, GZIP to UUE, UUE to GZIP
productName: GroupDocs.Conversion for Node.js via Java
hideChildren: False
toc: True
---

Use `CompressionConvertOptions` to change the archive format while retaining its contained files. For example, convert a ZIP archive into an ISO image, or re-encode single-file compressed data from GZIP into UUE.

To convert the documents inside an archive to PDF instead, see [Convert compression files]({{< ref "conversion/nodejs-java/developer-guide/basic-usage/convert/compression.md" >}}).

## Convert ZIP to ISO

Set `CompressionConvertOptions.setFormat` to the desired output format and pass the options to `Converter.convert`.

```js
import { CompressionConvertOptions, CompressionFileType, Converter } from '@groupdocs/groupdocs.conversion';

const options = new CompressionConvertOptions();
options.setFormat(CompressionFileType.Iso);

const converter = new Converter("sample.zip");
converter.convert("converted.iso", options);
```

For the reverse conversion, load `sample.iso`, use `CompressionFileType.Zip`, and save to `converted.zip`. Conversion between ISO and TAR, CPIO, or 7Z archives is also supported.

## Convert GZIP to UUE

UUE encodes a single file. This example changes a GZIP-compressed payload into UUE without converting the payload document itself.

```js
import { CompressionConvertOptions, CompressionFileType, CompressionLoadOptions, Converter } from '@groupdocs/groupdocs.conversion';

const loadOptions = new CompressionLoadOptions();
loadOptions.setFormat(CompressionFileType.Gzip);

const options = new CompressionConvertOptions();
options.setFormat(CompressionFileType.Uue);

const converter = new Converter("sample.gz", loadOptions);
converter.convert("converted.uue", options);
```

## Convert UUE to GZIP

Specify UUE as the source and GZIP as the target:

```js
import { CompressionConvertOptions, CompressionFileType, CompressionLoadOptions, Converter } from '@groupdocs/groupdocs.conversion';

const loadOptions = new CompressionLoadOptions();
loadOptions.setFormat(CompressionFileType.Uue);

const options = new CompressionConvertOptions();
options.setFormat(CompressionFileType.Gzip);

const converter = new Converter("sample.uue", loadOptions);
converter.convert("converted.gz", options);
```
