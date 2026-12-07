---
id: convert-to-ebook-with-advanced-options
url: conversion/java/convert-to-ebook-with-advanced-options
title: Convert to eBook formats with advanced options
weight: 23
description: "Convert to eBook formats with advanced options using GroupDocs.Conversion for Java."
productName: GroupDocs.Conversion for Java
hideChildren: False
---

Use `EBookConvertOptions` to select the output format. This DOCX example produces reflowable EPUB. The reader controls how it paginates reflowable content.

Pass the input and output paths as arguments, for example `book.docx book.epub`.

```java
import com.groupdocs.conversion.Converter;
import com.groupdocs.conversion.options.convert.EBookConvertOptions;
import com.groupdocs.conversion.filetypes.EBookFileType;

public class ConvertEbook {
    public static void main(String[] args) {
        EBookConvertOptions options = new EBookConvertOptions();
        options.setFormat(EBookFileType.Epub);

        try (Converter converter = new Converter(args[0])) {
            converter.convert(args[1], options);
        }
    }
}
```
