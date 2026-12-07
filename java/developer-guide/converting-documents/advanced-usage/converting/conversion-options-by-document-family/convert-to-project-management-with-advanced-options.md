---
id: convert-to-project-management-with-advanced-options
url: conversion/java/convert-to-project-management-with-advanced-options
title: Convert to project management formats with advanced options
weight: 27
description: "Convert to project management formats with advanced options using GroupDocs.Conversion for Java."
productName: GroupDocs.Conversion for Java
hideChildren: False
---

Use `ProjectManagementConvertOptions` to select the output format. This example converts a Microsoft Project file to Microsoft Project Exchange format.

Pass the input and output paths as arguments, for example `project.mpp project.mpx`.

```java
import com.groupdocs.conversion.Converter;
import com.groupdocs.conversion.options.convert.ProjectManagementConvertOptions;
import com.groupdocs.conversion.filetypes.ProjectManagementFileType;

public class ConvertProject {
    public static void main(String[] args) {
        ProjectManagementConvertOptions options = new ProjectManagementConvertOptions();
        options.setFormat(ProjectManagementFileType.Mpx);

        try (Converter converter = new Converter(args[0])) {
            converter.convert(args[1], options);
        }
    }
}
```
