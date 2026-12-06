---
id: get-possible-conversions
url: conversion/java/get-possible-conversions
title: Getting Possible Conversions
weight: 1
description: "This article explains how to obtain supported conversions when converting documents with GroupDocs.Conversion within your Java applications"
keywords: obtain supported conversions
productName: GroupDocs.Conversion for Java
hideChildren: False
toc: True
---

[GroupDocs.Conversion](https://products.groupdocs.com/conversion/java) supports a wide range of target formats for document conversion. While you can refer to the [supported file formats]({{< ref "conversion/java/supported-document-formats.md" >}}) documentation, the API also provides ways to programmatically retrieve possible conversions. This feature is useful for dynamically presenting conversion options to end-users or for system integrations.

## Get Possible Conversions for a Specific Document

To determine the possible conversion formats for a specific source document, follow these steps:

- **Initialize the Converter**: Create an instance of the `Converter` class by passing the source document path to its constructor.
- **Retrieve Conversions**: Call the `getPossibleConversions` method of the Converter object.
- **Process Results**: The method returns a `PossibleConversions` collection containing all the target formats supported for the given source document.

**Example Code**:

{{< tabs "get-possible-conversions-for-document">}}
{{< tab "SpecificDocumentConversions.java" >}}
```java
import com.groupdocs.conversion.Converter;
import com.groupdocs.conversion.contracts.PossibleConversions;
import com.groupdocs.conversion.contracts.TargetConversion;
import java.util.List;
import java.util.stream.Collectors;
import java.util.stream.StreamSupport;

public class SpecificDocumentConversions {
    public static void convert() {
        String sourceFile = "cost-analysis.xlsx";
        // Initialize the converter with the source document
        try(Converter converter = new Converter(sourceFile)){
            // Get possible conversions for the document
            PossibleConversions conversions = converter.getPossibleConversions();

            // Filter primary conversions
            List<String> primaryConversions = StreamSupport.stream(conversions.getAll().spliterator(), false)
                    .filter(TargetConversion::isPrimary)
                    .map(conversion -> conversion.getFormat().getExtension())
                    .collect(Collectors.toList());

            // Filter secondary conversions
            List<String> secondaryConversions = StreamSupport.stream(conversions.getAll().spliterator(), false)
                    .filter(conversion -> !conversion.isPrimary())
                    .map(conversion -> conversion.getFormat().getExtension())
                    .collect(Collectors.toList());

            // Print out the source format and its conversions
            System.out.println(" **Source format**: " + conversions.getSource().getDescription());
            System.out.println("  - **Primary conversions**: " + primaryConversions);
            System.out.println("  - **Secondary conversions**: " + secondaryConversions);

        }
    }

    public static void main(String[] args){
        convert();
    }
}
```
{{< /tab >}}
{{< tab "Console Output" >}}  
{{< tab-text >}}
**Source format**: Microsoft Excel Open XML Spreadsheet (xlsx)
- **Primary conversions**: [epub, mobi, azw3, eps, xps, tex, pdf, xls, xlsx, xlsm, xlsb, ods, xltx, xlt, xltm, tsv, xlam, csv, fods, dif, sxc, htm, html, mhtml, mht, json, xml]
- **Secondary conversions**: [tiff, tif, jpg, jpeg, png, gif, bmp, ico, psd, wmf, emf, dcm, dicom, webp, jp2, emz, wmz, svgz, tga, psb, ppt, pps, pptx, ppsx, odp, otp, potx, potm, pptm, ppsm, fodp, svg, doc, docm, docx, dot, dotm, dotx, rtf, odt, ott, txt, md, ml]
  {{< /tab-text >}}
  {{< /tab >}}
  {{< tab "cost-analysis.xlsx" >}}  
  {{< tab-text >}}
  `cost-analysis.xlsx` is sample file used in this example. Click [here](/conversion/java/_sample_files/developer-guide/converting-documents/get-possible-conversions/cost-analysis.xlsx) to download it.
  {{< /tab-text >}}
  {{< /tab >}}
  {{< /tabs >}}

## Get All Available Conversions

Call the static `Converter.getAllPossibleConversions()` method to get the supported source and target format pairs. In version 26.11, first construct a converter with the path to an existing document to initialize the conversion registry. The query lists conversions for all supported source formats, regardless of the initialization document.

```java
import com.groupdocs.conversion.Converter;
import com.groupdocs.conversion.contracts.PossibleConversions;
import com.groupdocs.conversion.contracts.TargetConversion;

public class AllAvailableConversions {
    public static void main(String[] args) {
        try (Converter converter = new Converter("sample.docx")) {
            for (PossibleConversions conversions : Converter.getAllPossibleConversions()) {
                System.out.printf("Source format: %s%n", conversions.getSource().getExtension());
                for (TargetConversion target : conversions.getAll()) {
                    System.out.printf("  %s (%s)%n", target.getFormat().getExtension(),
                            target.isPrimary() ? "primary" : "secondary");
                }
            }
        }
    }
}
```
