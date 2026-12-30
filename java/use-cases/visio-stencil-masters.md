---
id: visio-stencil-masters
url: conversion/java/use-cases/visio-stencil-masters/
title: "Export Selected Visio Stencil Masters to PDF and PNG in Java"
description: "Select master shapes from VSS and VSSX stencils, preserve their requested order, and verify PDF and PNG outputs with Java 26.11."
keywords: [Visio stencil Java, VSS to PDF, VSSX to PNG, selected master shapes, GroupDocs.Conversion Java, stencil page selection]
productName: GroupDocs.Conversion for Java
author: GroupDocs Team
draft: false
toc: true
hideChildren: false
---

# Export Selected Visio Stencil Masters to PDF and PNG in Java

{{< alert style="info" >}}
Companion project: [visio-stencil-masters-java](https://github.com/groupdocs-conversion/visio-stencil-masters-java).
The repository is currently private and requires access.
{{< /alert >}}

Stencil master conversion is a GroupDocs.Conversion capability for Java that exports master shapes from VSS and VSSX files as document pages or individual images. This workflow selects masters 4 and 2, in that order. It creates a two-page PDF for review and separate PNG images for a shape catalog. The example uses version 26.11 and a fresh Converter for each output operation. It verifies the page callbacks instead of assuming that file creation proves the selected order. The source stencil remains unchanged.

## Overview

A stencil library can contain shapes that a reviewer needs to inspect without opening the original authoring file. A PDF groups selected shapes into one deliverable, while individual PNGs can supply thumbnails for a catalog. These outputs answer different needs, so the example keeps both. The selected master numbers are explicit rather than derived from a potentially misleading document-information count. The project exercises both VSS and VSSX using the same selection. I would keep the requested order visible in a test because a catalog can look plausible even when its items are rearranged.

This is a selected-master export, not a complete stencil inventory. It does not discover master names, enumerate every shape or reconstruct a diagram from its masters. The fixture selection must exist in the source you supply. Before applying the code to another stencil, choose valid master numbers and inspect their rendered content. The checks described below establish a specific output contract for the demonstrated files, not unrestricted support for every possible stencil feature.

## What should I use to select individual stencil masters?

Use the standard conversion page-selection options because this workflow treats stencil masters as pages. For the verified fixtures, setPages(Arrays.asList(4, 2)) selects those masters and requests that order. The PDF contains two pages, and the PNG save callback receives 4 followed by 2. Supply master numbers that exist in your input and verify the resulting shapes before using a different stencil.

## Prerequisites

Use JDK 11 or 17 and Maven. The example was compiled and executed on Java 11 with GroupDocs.Conversion for Java 26.11. Unrestricted verification requires a license that covers this version and is accepted by the library. An unlicensed run can produce evaluation watermarks or encounter output restrictions, so do not compare it with a licensed reference without accounting for those differences. Keep the license outside the project and replace the source placeholder only in a local verification copy.

The project expects documents/sample.vss and documents/sample.vssx. Its current fixtures come from the product test repository and are available for this local workflow; their redistribution rights have not been established. Before making a sample repository public, obtain approval for those files or replace them with stencils you can redistribute. Do not copy fixture images into public documentation as a substitute for clearing the source files. The conversion code itself does not depend on these particular filenames beyond the paths shown.

## Installation and project structure

The Maven descriptor pins the SDK dependency and declares the GroupDocs Java repository. StencilDemo.java lives under src/main/java/com/groupdocs/demo/. The documents directory holds the two local fixtures; Result is created at runtime and ignored by Git. README.md explains the output contract and fixture restrictions. Run from the directory containing pom.xml so relative paths resolve correctly.

```xml
<dependency>
  <groupId>com.groupdocs</groupId>
  <artifactId>groupdocs-conversion</artifactId>
  <version>26.11</version>
</dependency>
```

```sh
mvn compile exec:java
```

## Export the selected masters as PDF

The method exportMastersToPdf accepts an extension, either vss or vssx. PdfConvertOptions carries the requested selection. A Converter loads the corresponding file and writes a new PDF into Result. Both fixtures are processed by the entry point, so the PDF results have different format prefixes. No output overwrites the original stencil.

The body below is extracted from the tested method. It assumes the extension parameter, an existing Result directory and imports for Converter, PdfConvertOptions and Arrays. The complete class supplies those details. Use the same selection in the subsequent PNG comparison so the two exports can be checked against one another.

```java
PdfConvertOptions options = new PdfConvertOptions();
options.setPages(Arrays.asList(4, 2));
try (Converter converter = new Converter("documents/sample." + extension)) {
    converter.convert("Result/" + extension + "-masters-4-2.pdf", options);
}
```

During verification, each PDF contained two pages. Page dimensions followed the rendered shapes rather than a fixed A4 paper policy. If your downstream process requires a particular paper size, treat that as a separate requirement and test it explicitly. A two-page result establishes page count but does not, by itself, prove which master appears first. Compare it with the requested selection and the independently named PNG files.

## Save each master as a PNG

ImageConvertOptions selects PNG and the same page list. SavePageStream receives the master page number and returns a caller-owned ByteArrayOutputStream. A LinkedHashMap records callback insertion order. Keeping bytes in memory avoids leaving partially opened output file handles when conversion fails. It is suitable for the small demonstration selection; large catalogs need their own memory and output-management policy.

The first part of exportMastersToPng configures conversion and captures the streams. It does not name files from a sequential counter. Using the callback's page number keeps the source-master identity attached to each image. The next block continues in the same method scope.

```java
ImageConvertOptions options = new ImageConvertOptions();
options.setFormat(ImageFileType.Png);
options.setPages(Arrays.asList(4, 2));
Map<Integer, ByteArrayOutputStream> images = new LinkedHashMap<>();
try (Converter converter = new Converter("documents/sample." + extension)) {
    converter.convert((SavePageStream) page -> {
        ByteArrayOutputStream bytes = new ByteArrayOutputStream();
        images.put(page, bytes);
        return bytes;
    }, options);
}
```

After conversion, the method checks the observed order against [4, 2]. It then decodes each captured image with ImageIO before writing it. A nonempty byte array alone would be a weak format check. Successful decoding provides a more useful assertion for PNG output, while a visual review remains necessary to confirm that the shape looks right.

```java
if (!new ArrayList<>(images.keySet()).equals(Arrays.asList(4, 2))) {
    throw new IllegalStateException("Unexpected master order: " + images.keySet());
}
for (Map.Entry<Integer, ByteArrayOutputStream> image : images.entrySet()) {
    byte[] bytes = image.getValue().toByteArray();
    if (ImageIO.read(new ByteArrayInputStream(bytes)) == null) {
        throw new IllegalStateException("Invalid PNG for master " + image.getKey());
    }
    Files.write(Paths.get("Result", extension + "-master-" + image.getKey()
        + ".png"), bytes);
}
System.out.println("PASS " + extension + " master order: " + images.keySet());
```

The image paths include both source format and master number, such as Result/vss-master-4.png. This prevents the VSS and VSSX runs from colliding. It also lets a reviewer locate a shape without inferring identity from file listing order. The PDF path names the requested sequence, while each PNG path identifies one selected master. Keep that distinction if you add more export variants.

## Validate the output contract

| Check | Expected result for each fixture |
|---|---|
| PDF export | One PDF with two pages |
| PNG callbacks | Exactly 4, then 2 |
| PNG decoding | Both images readable by ImageIO |
| Source preservation | No writes to the input stencil |

The Maven project checks callback order and PNG decoding automatically. The licensed verification also used Poppler pdfinfo to confirm both PDF page counts. Selected PNGs were viewed without evaluation watermarks. These observations concern the supplied fixtures on the tested runtime. They do not establish rendering equivalence for every stencil, a conversion-speed target or a complete master count.

## Known limitation: reported page count

In the 26.11 fixture check, getDocumentInfo().getPagesCount() returned 1 even though masters 4 and 2 exported successfully. That behavior persisted during licensed execution. Its cause has not been established, so this workflow does not use it to enumerate masters or validate the selection range. Keep the explicit selection and output checks until the discrepancy is understood. Do not silently clamp a requested master list to the reported count.

## Operational considerations

Treat the two output operations independently when adapting this workflow. A successful PDF should not cause the application to report that every PNG succeeded, and a valid PNG should not substitute for checking the PDF. Preserve exception details with the input identifier when a conversion fails. A batch application can then retry the failed operation without overwriting outputs that were already approved. This demonstration leaves exceptions visible instead of converting them into success messages.

## FAQ

### Can I use another list of masters?

Yes, replace the explicit page list with valid master numbers from your stencil. Update the expected callback sequence and output checks at the same time. The selection [4, 2] is a fixture-specific example, not a requirement for every input. Keep the checks when substituting new files.

### Does this build a complete searchable shape catalog?

No. It produces selected PDF pages and PNG assets that another component could use. Master naming, indexing and search are outside the demonstrated API path. Add those stages only after you have a verified way to obtain their required source information.

## Next steps

Run the local project with approved input files and inspect the paired exports. Record valid selections for each stencil you introduce. Resolve the fixture redistribution requirement before public release, and retain the page-count limitation in technical review notes.

## See also

- [Convert diagrams](https://docs.groupdocs.com/conversion/java/convert/diagram/)
- [Java API reference](https://reference.groupdocs.com/conversion/java/)
