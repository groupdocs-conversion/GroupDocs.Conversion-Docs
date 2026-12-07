---
id: load-diagram-document-with-options
url: conversion/java/load-diagram-document-with-options
title: Load diagram documents with options
weight: 16
description: "Load diagram documents with options using GroupDocs.Conversion for Java."
productName: GroupDocs.Conversion for Java
hideChildren: False
---

Set a default font to use when the diagram refers to fonts that are unavailable on the system. Choose a fallback font installed in your environment.

Pass the input and output paths as arguments, for example `drawing.vsdx converted.vsdx`.

```java
import com.groupdocs.conversion.Converter;
import com.groupdocs.conversion.options.convert.DiagramConvertOptions;
import com.groupdocs.conversion.filetypes.DiagramFileType;
import com.groupdocs.conversion.options.load.DiagramLoadOptions;

public class LoadDiagram {
    public static void main(String[] args) {
        DiagramLoadOptions loadOptions = new DiagramLoadOptions();
        loadOptions.setDefaultFont("Arial");
        DiagramConvertOptions options = new DiagramConvertOptions();
        options.setFormat(DiagramFileType.Vsdx);
        try (Converter converter = new Converter(args[0], loadOptions)) {
            converter.convert(args[1], options);
        }
    }
}
```
