---
id: convert-to-email-with-advanced-options
url: conversion/java/convert-to-email-with-advanced-options
title: Convert to email formats with advanced options
weight: 24
description: "Convert to email formats with advanced options using GroupDocs.Conversion for Java."
productName: GroupDocs.Conversion for Java
hideChildren: False
---

Use `EmailConvertOptions` to select the output format. For email targets the Java options class selects the destination format. To control how the source message is read, use [EmailLoadOptions](/conversion/java/load-email-document-with-options/).

Pass the input and output paths as arguments, for example `message.eml message.msg`.

```java
import com.groupdocs.conversion.Converter;
import com.groupdocs.conversion.options.convert.EmailConvertOptions;
import com.groupdocs.conversion.filetypes.EmailFileType;

public class ConvertEmail {
    public static void main(String[] args) {
        EmailConvertOptions options = new EmailConvertOptions();
        options.setFormat(EmailFileType.Msg);

        try (Converter converter = new Converter(args[0])) {
            converter.convert(args[1], options);
        }
    }
}
```
