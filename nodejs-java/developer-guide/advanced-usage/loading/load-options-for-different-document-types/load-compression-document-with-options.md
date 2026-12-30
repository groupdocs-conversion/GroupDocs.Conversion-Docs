---
id: load-compression-document-with-options
url: conversion/nodejs-java/load-compression-document-with-options
title: Load compression document with options
weight: 20
description: "Configure archive loading with CompressionLoadOptions in GroupDocs.Conversion for Node.js via Java, including ISO and UUE."
keywords: CompressionLoadOptions, archive loading, ZIP, ISO, UUE, archive password
productName: GroupDocs.Conversion for Node.js via Java
hideChildren: False
toc: True
---

Use `CompressionLoadOptions` to specify the source archive format, provide a password, or control how deeply nested contents are processed. Pass the options as the second `Converter` constructor argument.

## Available options

| Option | Description |
|--------|-------------|
| `setFormat(CompressionFileType)` | Explicitly specifies the source format. Leave it unset to use format detection. |
| `setPassword(String)` | Supplies the password for a protected source archive. |
| `setDepth(int)` | Sets the recursion depth for processing nested documents. The default is `3`. |
| `isConvertOwned()` | Returns `true`: contained documents are processed. This property is read-only. |
| `isConvertOwner()` | Returns `false`: the archive itself is not rendered as a document. This property is read-only. |

The supported compression file types include ZIP, RAR, 7Z, TAR, CPIO, CAB, GZ/GZIP, BZ2, LZ, LZMA, XZ, Z, ZST, ISO, and UUE. Available output formats depend on the source format. Use [Getting Possible Conversions]({{< ref "conversion/nodejs-java/developer-guide/basic-usage/get-possible-conversions.md" >}}) to inspect them.

## Specify the source format

This example loads an ISO image explicitly and converts it to a ZIP archive. Specifying the format is useful when loading a stream or a file with an ambiguous extension.

```js
import { CompressionConvertOptions, CompressionFileType, CompressionLoadOptions, Converter } from '@groupdocs/groupdocs.conversion';

const loadOptions = new CompressionLoadOptions();
loadOptions.setFormat(CompressionFileType.Iso);

const convertOptions = new CompressionConvertOptions();
convertOptions.setFormat(CompressionFileType.Zip);

const converter = new Converter("sample.iso", loadOptions);
converter.convert("converted.zip", convertOptions);
```

## Load a password-protected archive

Use the load-options password for the source archive. A password assigned to `CompressionConvertOptions`, where supported, controls the output archive instead.

```js
import { CompressionConvertOptions, CompressionFileType, CompressionLoadOptions, Converter } from '@groupdocs/groupdocs.conversion';

const loadOptions = new CompressionLoadOptions();
loadOptions.setFormat(CompressionFileType.Zip);
loadOptions.setPassword("archive-password");

const convertOptions = new CompressionConvertOptions();
convertOptions.setFormat(CompressionFileType.SevenZ);

const converter = new Converter("protected.zip", loadOptions);
converter.convert("converted.7z", convertOptions);
```

## Convert the contents of an archive

Loading an archive and converting its contained documents to PDF is a different operation from changing the archive format. Set the nesting depth in `CompressionLoadOptions` and convert with `PdfConvertOptions`, as shown in [Convert compression files]({{< ref "conversion/nodejs-java/developer-guide/basic-usage/convert/compression.md" >}}).

For archive-to-archive examples, including ISO and UUE, see [Convert archive formats]({{< ref "conversion/nodejs-java/developer-guide/advanced-usage/converting/conversion-options-by-document-family/convert-to-compression-with-advanced-options.md" >}}).
