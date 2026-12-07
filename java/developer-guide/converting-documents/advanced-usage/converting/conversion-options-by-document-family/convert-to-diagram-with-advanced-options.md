---
id: convert-to-diagram-with-advanced-options
url: conversion/java/convert-to-diagram-with-advanced-options
title: Convert to diagram formats with advanced options
weight: 22
description: "Convert to diagram formats with advanced options using GroupDocs.Conversion for Java."
productName: GroupDocs.Conversion for Java
hideChildren: False
---

Use `DiagramConvertOptions` to select the output format. Enable auto-fit to size the output page to the drawing content.

Pass the input and output paths as arguments, for example `drawing.vsdx fitted.vsdx`.

```java
import com.groupdocs.conversion.Converter;
import com.groupdocs.conversion.options.convert.DiagramConvertOptions;
import com.groupdocs.conversion.filetypes.DiagramFileType;

public class ConvertDiagram {
    public static void main(String[] args) {
        DiagramConvertOptions options = new DiagramConvertOptions();
        options.setFormat(DiagramFileType.Vsdx);
        options.setAutoFitPageToDrawingContent(true);

        try (Converter converter = new Converter(args[0])) {
            converter.convert(args[1], options);
        }
    }
}
```
