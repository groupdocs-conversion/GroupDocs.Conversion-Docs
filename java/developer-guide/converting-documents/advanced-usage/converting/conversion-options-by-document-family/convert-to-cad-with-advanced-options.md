---
id: convert-to-cad-with-advanced-options
url: conversion/java/convert-to-cad-with-advanced-options
title: Convert to CAD with advanced options
weight: 21
description: "Convert to CAD with advanced options using GroupDocs.Conversion for Java."
productName: GroupDocs.Conversion for Java
hideChildren: False
---

Use `CadConvertOptions` to select the output format. Use `CadLoadOptions` to select a named layout in the source drawing. This example requests the Model layout and saves DXF.

Pass the input and output paths as arguments, for example `drawing.dwg drawing.dxf`.

```java
import com.groupdocs.conversion.Converter;
import com.groupdocs.conversion.options.convert.CadConvertOptions;
import com.groupdocs.conversion.filetypes.CadFileType;
import com.groupdocs.conversion.options.load.CadLoadOptions;

public class ConvertCad {
    public static void main(String[] args) {
        CadConvertOptions options = new CadConvertOptions();
        options.setFormat(CadFileType.Dxf);
        CadLoadOptions loadOptions = new CadLoadOptions();
        loadOptions.setLayoutNames(new String[] {"Model"});

        try (Converter converter = new Converter(args[0], loadOptions)) {
            converter.convert(args[1], options);
        }
    }
}
```
