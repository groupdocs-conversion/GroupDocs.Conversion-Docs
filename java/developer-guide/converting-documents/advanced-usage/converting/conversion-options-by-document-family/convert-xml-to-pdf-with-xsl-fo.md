---
id: convert-xml-to-pdf-with-xsl-fo
url: conversion/java/convert-xml-to-pdf-with-xsl-fo
title: Convert XML to PDF with XSL-FO
weight: 29
description: "Convert XML to PDF with XSL-FO using GroupDocs.Conversion for Java."
productName: GroupDocs.Conversion for Java
hideChildren: False
---

Provide a stylesheet whose transformation generates XSL Formatting Objects. The formatting objects describe the page layout for the PDF.

Pass the XML file, stylesheet and output path as arguments, for example `books.xml stylesheet.xsl output.pdf`.

```java
import com.groupdocs.conversion.Converter;
import com.groupdocs.conversion.options.convert.PdfConvertOptions;
import com.groupdocs.conversion.options.load.XmlLoadOptions;
import com.groupdocs.conversion.custom.GroupDocsOutputStream;
import java.nio.file.Files;
import java.nio.file.Paths;

public class ConvertXmlWithXslFo {
    public static void main(String[] args) throws java.io.IOException {
        byte[] stylesheet = Files.readAllBytes(Paths.get(args[1]));
        XmlLoadOptions loadOptions = new XmlLoadOptions();
        loadOptions.setXslFoFactory(
                () -> {
            GroupDocsOutputStream stream = new GroupDocsOutputStream();
            stream.write(stylesheet, 0, stylesheet.length);
            stream.setPosition(0);
            return stream;
        });
        try (Converter converter = new Converter(args[0], loadOptions)) {
            converter.convert(args[2], new PdfConvertOptions());
        }
    }
}
```

The supplier creates a fresh stream over the stylesheet bytes each time the converter requests it.
