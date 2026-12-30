---
id: load-image-document-with-options
url: conversion/java/load-image-document-with-options
title: Load image documents with options
weight: 17
description: "Load image documents with options using GroupDocs.Conversion for Java."
productName: GroupDocs.Conversion for Java
hideChildren: False
---

Use `ImageLoadOptions` to configure the input before conversion. This example resets the imaging engine’s font folders before loading. To turn raster text into searchable text, see [Convert images using OCR](/conversion/java/convert/image-with-ocr/).

Pass the input and output paths as arguments, for example `scan.png converted.pdf`.

```java
import com.groupdocs.conversion.Converter;
import com.groupdocs.conversion.options.convert.PdfConvertOptions;
import com.groupdocs.conversion.options.load.ImageLoadOptions;

public class LoadImage {
    public static void main(String[] args) {
        ImageLoadOptions loadOptions = new ImageLoadOptions();
        loadOptions.setResetFontFolders(true);
        try (Converter converter = new Converter(args[0], loadOptions)) {
            converter.convert(args[1], new PdfConvertOptions());
        }
    }
}
```
