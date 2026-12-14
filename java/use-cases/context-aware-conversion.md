---
id: context-aware-conversion
url: conversion/java/use-cases/context-aware-conversion/
title: "Control Conversion Output and Completion with Contexts in Java"
description: "Use source and target metadata during loading, PDF output selection and document or page completion with GroupDocs.Conversion for Java 26.11."
keywords: [context-aware conversion Java, LoadContext, SaveContext, ConvertedPageContext, PDF output streams, GroupDocs.Conversion Java]
productName: GroupDocs.Conversion for Java
author: GroupDocs Team
draft: false
toc: true
hideChildren: false
---

# Control Conversion Output and Completion with Contexts in Java

{{< alert style="info" >}}
Companion project: [context-aware-conversion-java](https://github.com/groupdocs-conversion/context-aware-conversion-java).
The repository is currently private and requires access.
{{< /alert >}}

Context-aware conversion is a GroupDocs.Conversion capability for Java that supplies source, target or page metadata at the stage where an application makes a conversion decision. This use case loads a fictional text report, chooses a PDF output stream and validates completion callbacks. A second operation selects loading and conversion options through contexts and observes page completion. The example uses the public 26.11 API. It checks the metadata actually delivered instead of assuming that every callback carries the same information. The saved PDF is independent of the library's callback-stream lifetime.

## Overview

An application that handles conversion needs to associate results with their source. It may also need different options for different file types, or a place to record completed pages. Contexts put those decisions beside the relevant stage. LoadContext describes loading, while SaveContext describes the output being requested. Completion contexts describe the converted result after work has occurred. The project keeps those responsibilities separate so a save request is not mistaken for completed conversion.

The fixture is a synthetic UTF-8 TXT report, not a customer document. One method produces Result/report.pdf using a caller-owned memory stream. The other verifies page callbacks without persisting another output file. Both have explicit assertions and fail if the expected sequence or metadata changes. I would keep those assertions when integrating the example because a PDF can exist even when application-level bookkeeping associates it with the wrong source.

## When should I use context-aware callbacks?

Use context-aware callbacks when a conversion decision or completion record depends on the source name, source format, target format or page number. Choose the callback for the stage you need: loading, option selection, output selection or completed output. The example verifies those boundaries on a one-page TXT report and writes a PDF from caller-owned bytes after conversion has finished successfully.

## Contexts used by this workflow

| Stage | Context | Information used here |
|---|---|---|
| Load options | LoadContext | Source filename |
| Conversion options | ConvertContext | Source file type |
| Document output selection | SaveContext | Source name/type and target type |
| Document completion | ConvertedContext | Source name, converted type, stream length |
| Page completion | ConvertedPageContext | Page number, converted type, stream length |

These are different contracts. For example, SaveContext exposes getTargetFileType(), whereas the completion contexts expose getConvertedFileType(). A page completion also has a page number; a document completion is not a page enumeration. Use the actual getters for the chosen stage rather than adapting a callback by guessing names. The verified source provides the required types and casts for overload selection.

## Prerequisites and installation

Use JDK 11 or 17, Maven and GroupDocs.Conversion for Java 26.11. A license accepted by this version is needed for unrestricted verification. The supplied project was compiled and executed with Java 11 and an accepted license in a separate verification copy. Delivered source retains REPLACE_WITH_YOUR_LICENSE_PATH. Keep that local setup outside any commit, and never distribute the license file.

```xml
<dependency>
  <groupId>com.groupdocs</groupId>
  <artifactId>groupdocs-conversion</artifactId>
  <version>26.11</version>
</dependency>
```

ContextDemo.java is under src/main/java/com/groupdocs/demo/. The Maven descriptor declares the GroupDocs repository and entry point. documents/report.txt contains the fictional source text, and README.md describes expected results. Result is created at runtime and excluded from Git. Run from the project directory so relative paths point to the included fixture.

```sh
mvn compile exec:java
```

## Select the document output stream

saveDocumentWithContext starts with a ByteArrayOutputStream owned by the application. FluentConverter loads documents/report.txt and invokes the provider supplied to convertToWithContext. The provider checks the source filename, source type and target PDF type. It then returns the memory stream that receives the result. The sample uses a fixed fixture destination rather than treating an arbitrary source name as a trusted filesystem path.

The first extracted block starts the method and output-selection chain. The second continues that same chain with a completion handler. Both blocks share the variables already declared; they are not independent Java compilation units. The complete Maven project contains the enclosing method and imports.

```java
ByteArrayOutputStream bytes = new ByteArrayOutputStream();
List<String> stages = new ArrayList<>();
FluentConverter.load("documents/report.txt").convertToWithContext(context -> {
    require("report.txt".equals(context.getSourceFileName()), "Source name");
    require(WordProcessingFileType.Txt.equals(context.getSourceFileType()),
        "Source format");
    require(PdfFileType.Pdf.equals(context.getTargetFileType()), "Target format");
    stages.add("save");
    return bytes;
```

## Validate document completion

The document completion callback checks that the converted stream is nonempty and the converted type is PDF. It also checks the source name again so completion remains associated with the expected input. The stage list must contain save followed by completed. That order is an assertion for this verified example, not a blanket promise about every callback in every nested-document workflow. The explicit ConvertedDocumentCallback cast identifies the context-based overload.

```java
}).withOptions(new PdfConvertOptions())
    .onDocumentConversionCompleted((ConvertedDocumentCallback) context -> {
        require(context.getConvertedStream().getLength() > 0, "Empty PDF");
        require("report.txt".equals(context.getSourceFileName()), "Completed name");
        require(PdfFileType.Pdf.equals(context.getConvertedFileType()),
            "Completed format");
        stages.add("completed");
    }).convert();
require(stages.equals(Arrays.asList("save", "completed")), "Callback order");
Files.write(Paths.get("Result/report.pdf"), bytes.toByteArray());
System.out.println("PASS document callbacks: " + stages);
```

Only after convert returns does the method write the caller-owned bytes to Result/report.pdf. A successful output-selection callback would not justify that write on its own. If conversion throws, normal control flow does not reach the final file operation. In a production service, decide how to manage failed or partial destinations and preserve the original exception. The example deliberately does not convert an exception into a PASS status.

## Choose load and conversion options from contexts

convertPagesWithContext opens the source through Converter.withLoadContext. The provider validates the source name and returns WordProcessingLoadOptions for the text document. convertPagesWithContext then receives a conversion-options provider, which checks that the detected source type is TXT and returns PdfConvertOptions. These are separate moments in the workflow. A type available during conversion-option selection need not have been known before loading began.

```java
List<String> stages = new ArrayList<>();
try (Converter converter = Converter.withLoadContext("documents/report.txt",
    context -> {
        require("report.txt".equals(context.getSourceFileName()), "Load name");
        stages.add("load");
        return new WordProcessingLoadOptions();
    })) {
    converter.convertPagesWithContext(context -> {
        require(WordProcessingFileType.Txt.equals(context.getSourceFileType()),
            "Convert source format");
        stages.add("options");
        return new PdfConvertOptions();
```

When loading through an input-stream provider, LoadContext can initially carry FileType.Unknown before detection. If your application already knows the format, set it explicitly in the returned load options. This example tests a filename-based source; it does not demonstrate every stream-loading case. Avoid turning its TXT assertion into a universal requirement that LoadContext must always report a detected format. Add a dedicated stream fixture when that route becomes part of your application.

## Handle completed pages

The ConvertedPageCallback checks page number 1, PDF output type and a nonempty converted stream. It records page-completed rather than writing another PDF. The expected sequence is load, options, page-completed for this one-page fixture. The assertion catches missing or reordered observations in the demonstrated path. It does not validate the contents of every page in an arbitrary multi-page source.

```java
    }, (ConvertedPageCallback) context -> {
        require(context.getPage() == 1, "Page number");
        require(context.getConvertedStream().getLength() > 0, "Empty page");
        require(PdfFileType.Pdf.equals(context.getConvertedFileType()),
            "Page output format");
        stages.add("page-completed");
    });
}
require(stages.equals(Arrays.asList("load", "options", "page-completed")),
    "Page callback sequence: " + stages);
System.out.println("PASS page callbacks: " + stages);
```

The callback accesses the converted stream only while handling completion. The public getter exposes a library stream type, so the example avoids saving by casting that object to java.io.InputStream or retaining it for later use. The separate document method instead keeps a caller-owned ByteArrayOutputStream. That distinction makes output ownership visible without inventing a stream adapter. If you need page files, add a verified page output provider rather than assuming this notification method already persists them.

## Assertions used by the sample

The feature methods call a small require helper. It throws an IllegalStateException when the expected condition fails. Include it when copying the extracted blocks, or replace it with your application's assertion mechanism. It is verification support rather than a GroupDocs API requirement.

```java
private static void require(boolean condition, String message) {
    if (!condition) {
        throw new IllegalStateException(message);
    }
}
```

## Check the result

The application prints PASS messages only after its assertions complete. Licensed verification produced one readable A4 PDF, and Poppler pdfinfo reported one page. The document stages were save and completed; the page workflow reported load, options and page-completed. These results validate the selected API path on the synthetic fixture. They do not measure throughput, thread safety or every supported format.

For application integration, keep a separate result record for each conversion operation. Do not share the example's mutable stage list between concurrent requests. Choose output paths from an application policy, and handle name collisions explicitly. Source metadata is useful routing information, but it does not by itself establish that a filename is safe to use as an output path.

## FAQ

### Does the page example create an additional PDF file?

No. It checks the completed-page context and observes a nonempty stream. The document example is the part that persists Result/report.pdf. Keep that distinction in logs so a completed callback is not reported as proof that a separate file was saved.

### Must every callback have the same source type?

No assumption should replace the documented stage contract. In particular, stream loading may precede format detection. This example checks TXT during conversion-option selection on a known fixture. Test your own loading route before enforcing a stricter condition.

## Next steps

Run the complete project and inspect report.pdf alongside the callback log. Replace the synthetic input with an approved representative file and adapt the assertions to that case. Add another output route only after its ownership, naming and completion behavior are clear.

## See also

- [Java documentation](https://docs.groupdocs.com/conversion/java/)
- [Java API reference](https://reference.groupdocs.com/conversion/java/)
