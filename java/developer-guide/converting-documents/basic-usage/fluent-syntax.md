---
id: fluent-syntax
url: conversion/java/fluent-syntax
title: Fluent conversion syntax
weight: 20
description: "Fluent conversion syntax using GroupDocs.Conversion for Java."
productName: GroupDocs.Conversion for Java
hideChildren: False
---

Start the fluent chain with `FluentConverter.load`. Call `convertTo` to select the output path, supply the target options with `withOptions`, and call `convert` to run the operation. Pass a DOCX input path and a PDF output path to this example.

```java
import com.groupdocs.conversion.fluent.FluentConverter;
import com.groupdocs.conversion.options.convert.PdfConvertOptions;

public class ConvertFluently {
    public static void main(String[] args) {
        FluentConverter.load(args[0])
                .convertTo(args[1])
                .withOptions(new PdfConvertOptions())
                .convert();
    }
}
```

The fluent API also accepts source load options via `load(...).withOptions(...)` before you call `convertTo`. See [Loading documents](/conversion/java/developer-guide/loading-documents/) for format-specific options.
