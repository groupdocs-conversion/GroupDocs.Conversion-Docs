---
id: convert-to-markdown-with-advanced-options
url: conversion/java/convert-to-markdown-with-advanced-options
title: Convert to Markdown with advanced options
weight: 25
description: "Convert to Markdown with advanced options using GroupDocs.Conversion for Java."
productName: GroupDocs.Conversion for Java
hideChildren: False
---

Use `WordProcessingConvertOptions` to select the output format. Use `MarkdownOptions` to embed exported images as Base64 in the Markdown output.

Pass the input and output paths as arguments, for example `document.docx document.md`.

```java
import com.groupdocs.conversion.Converter;
import com.groupdocs.conversion.options.convert.WordProcessingConvertOptions;
import com.groupdocs.conversion.filetypes.WordProcessingFileType;
import com.groupdocs.conversion.options.convert.MarkdownOptions;

public class ConvertMarkdown {
    public static void main(String[] args) {
        WordProcessingConvertOptions options = new WordProcessingConvertOptions();
        options.setFormat(WordProcessingFileType.Md);
        MarkdownOptions markdown = new MarkdownOptions();
        markdown.setExportImagesAsBase64(true);
        options.setMarkdownOptions(markdown);

        try (Converter converter = new Converter(args[0])) {
            converter.convert(args[1], options);
        }
    }
}
```
