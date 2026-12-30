---
id: load-database-document-with-options
url: conversion/java/load-database-document-with-options
title: Load database documents with options
weight: 15
description: "Load database documents with options using GroupDocs.Conversion for Java."
productName: GroupDocs.Conversion for Java
hideChildren: False
---

Use `DatabaseLoadOptions.setFormat` to identify the input format explicitly. The example loads a SQL script and renders it to PDF.

Pass the input and output paths as arguments, for example `schema.sql converted.pdf`.

```java
import com.groupdocs.conversion.Converter;
import com.groupdocs.conversion.options.convert.PdfConvertOptions;
import com.groupdocs.conversion.options.load.DatabaseLoadOptions;
import com.groupdocs.conversion.filetypes.DatabaseFileType;

public class LoadDatabase {
    public static void main(String[] args) {
        DatabaseLoadOptions loadOptions = new DatabaseLoadOptions();
        loadOptions.setFormat(DatabaseFileType.Sql);
        try (Converter converter = new Converter(args[0], loadOptions)) {
            converter.convert(args[1], new PdfConvertOptions());
        }
    }
}
```
