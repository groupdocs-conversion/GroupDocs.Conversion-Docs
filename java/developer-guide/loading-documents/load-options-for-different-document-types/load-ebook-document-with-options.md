---
id: load-ebook-document-with-options
url: conversion/java/load-ebook-document-with-options
title: Load eBook documents with options
weight: 14
description: "Load eBook documents with options using GroupDocs.Conversion for Java."
productName: GroupDocs.Conversion for Java
hideChildren: False
---

Use `EpubLoadOptions` for EPUB input. It selects EPUB as the source format. Pair it with `PdfConvertOptions` to produce a PDF with fixed pagination.

Pass the input and output paths as arguments, for example `book.epub converted.pdf`.

```java
import com.groupdocs.conversion.Converter;
import com.groupdocs.conversion.options.convert.PdfConvertOptions;
import com.groupdocs.conversion.options.load.EpubLoadOptions;

public class LoadEbook {
    public static void main(String[] args) {
        EpubLoadOptions loadOptions = new EpubLoadOptions();
        try (Converter converter = new Converter(args[0], loadOptions)) {
            converter.convert(args[1], new PdfConvertOptions());
        }
    }
}
```
