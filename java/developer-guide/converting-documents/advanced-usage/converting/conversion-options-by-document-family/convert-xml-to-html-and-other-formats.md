---
id: convert-xml-to-html-and-other-formats
url: conversion/java/convert-xml-to-html-and-other-formats
title: Convert XML with XSLT
weight: 28
description: "Convert XML with XSLT using GroupDocs.Conversion for Java."
productName: GroupDocs.Conversion for Java
hideChildren: False
---

Provide an XSLT stylesheet that transforms the source XML to HTML. To produce PDF or DOCX from the transformed document, choose `PdfConvertOptions` or `WordProcessingConvertOptions` and the corresponding output extension.

Pass the XML file, stylesheet and output path as arguments, for example `books.xml stylesheet.xsl output.html`.

```java
import com.groupdocs.conversion.Converter;
import com.groupdocs.conversion.options.convert.WebConvertOptions;
import com.groupdocs.conversion.options.load.XmlLoadOptions;
import com.groupdocs.conversion.custom.GroupDocsOutputStream;
import java.nio.file.Files;
import java.nio.file.Paths;

public class ConvertXmlWithXslt {
    public static void main(String[] args) throws java.io.IOException {
        byte[] stylesheet = Files.readAllBytes(Paths.get(args[1]));
        XmlLoadOptions loadOptions = new XmlLoadOptions();
        loadOptions.setXsltFactory(
                () -> {
            GroupDocsOutputStream stream = new GroupDocsOutputStream();
            stream.write(stylesheet, 0, stylesheet.length);
            stream.setPosition(0);
            return stream;
        });
        try (Converter converter = new Converter(args[0], loadOptions)) {
            converter.convert(args[2], new WebConvertOptions());
        }
    }
}
```

The supplier creates a fresh stream over the stylesheet bytes each time the converter requests it.
