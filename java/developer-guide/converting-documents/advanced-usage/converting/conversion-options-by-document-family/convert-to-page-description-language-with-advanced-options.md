---
id: convert-to-page-description-language-with-advanced-options
url: conversion/java/convert-to-page-description-language-with-advanced-options
title: Convert to page description language formats with advanced options
weight: 26
description: "Convert to page description language formats with advanced options using GroupDocs.Conversion for Java."
productName: GroupDocs.Conversion for Java
hideChildren: False
---

Use `PageDescriptionLanguageConvertOptions` to select the output format. This example uses the source document layout for XPS output. Check [supported file formats](/conversion/java/supported-file-formats/) for the source and target combination.

Pass the input and output paths as arguments, for example `document.docx document.xps`.

```java
import com.groupdocs.conversion.Converter;
import com.groupdocs.conversion.options.convert.PageDescriptionLanguageConvertOptions;
import com.groupdocs.conversion.filetypes.PageDescriptionLanguageFileType;

public class ConvertPageDescriptionLanguage {
    public static void main(String[] args) {
        PageDescriptionLanguageConvertOptions options = new PageDescriptionLanguageConvertOptions();
        options.setFormat(PageDescriptionLanguageFileType.Xps);

        try (Converter converter = new Converter(args[0])) {
            converter.convert(args[1], options);
        }
    }
}
```
