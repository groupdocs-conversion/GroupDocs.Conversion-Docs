---
id: quick-start-guide
url: conversion/nodejs-java/getting-started/quick-start-guide
title: Quick Start Guide
linkTitle: Quick Start Guide
second_title: A simple example of how to use GroupDocs.Conversion for Node.js via Java
weight: 2
keywords: "hello world, example, get started"
description: "This quick start guide provides a comprehensive overview of setting up and using GroupDocs.Conversion for Node.js via Java. "
productName: GroupDocs.Conversion for Node.js via Java
hideChildren: False
toc: True
---

This guide provides a quick overview of how to set up and start using [GroupDocs.Conversion for Node.js via Java](https://products.groupdocs.com/conversion/nodejs-java/). This library enables developers to convert between various file formats (e.g., DOCX, PDF, PNG) with minimal configuration.

## Prerequisites

To proceed, make sure you have:

- **Configured** your development environment as described in the [System Requirements]({{< ref "conversion/nodejs-java/getting-started/system-requirements" >}}) topic.
- **Optionally**, obtained a [Temporary License](https://purchase.groupdocs.com/temporary-license/) to test all product features.

## Set Up Your Development Environment

### Install GroupDocs.Conversion for Node.js via Java

Install the package from npm:

```bash
npm install @groupdocs/groupdocs.conversion
```

Ensure that you are using:
- Node.js 20 LTS or later
- Java JRE/JDK 8 or later, Java 17 LTS recommended
- `JAVA_HOME` set and added to `PATH`

## Example 1: Convert DOCX to PDF

To quickly test the library, convert a **DOCX** file to **PDF**.

{{< tabs "demo_app_convert_docx_to_pdf">}}
{{< tab "JavaScript" >}}
```js
import { Converter, PdfConvertOptions } from '@groupdocs/groupdocs.conversion';

const converter = new Converter("./business-plan.docx");
converter.convert("./business-plan.pdf", new PdfConvertOptions());
console.log("Conversion completed successfully.");
```
{{< /tab >}}
{{< tab "business-plan.docx" >}}  
{{< tab-text >}}
`business-plan.docx` is sample file used in this example. Click [here](/conversion/nodejs-java/_sample_files/getting-started/quick-start-guide/business-plan.docx) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "business-plan.pdf" >}}  
{{< tab-text >}}
`business-plan.pdf` is expected output PDF file.
{{< /tab-text >}}
{{< /tab >}}
{{< /tabs >}}

### Explanation
- `Converter("./business-plan.docx")`: Initializes the converter with the DOCX file.
- `PdfConvertOptions()`: Specifies the output format as PDF.
- `converter.convert("./business-plan.pdf", options)`: Converts the DOCX file to PDF and saves it.

## Example 2: Convert PDF to PNG

{{< tabs "demo_app_convert_pdf_pages_to_png">}}
{{< tab "JavaScript" >}}
```js
import { Converter, ImageConvertOptions, ImageFileType } from '@groupdocs/groupdocs.conversion';

const options = new ImageConvertOptions();
options.setFormat(ImageFileType.Png);

const converter = new Converter("./annual-review.pdf");
converter.convert("./annual-review.png", options);
console.log("PDF converted to PNG successfully.");
```
{{< /tab >}}
{{< tab "annual-review.pdf" >}}  
{{< tab-text >}}
`annual-review.pdf` is sample file used in this example. Click [here](/conversion/nodejs-java/_sample_files/getting-started/quick-start-guide/annual-review.pdf) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< /tabs >}}

### Explanation
- `Converter("./annual-review.pdf")`: Initializes the converter with the PDF file.
- `ImageConvertOptions()`: Specifies the output format as image.
- `ImageFileType.Png`: Sets the output image format to PNG.
- `converter.convert("./annual-review.png", options)`: Converts the PDF file to PNG.

## Next Steps

After completing the basics, explore additional resources to enhance your usage:
- [Supported File Formats]({{< ref "conversion/nodejs-java/getting-started/supported-document-formats" >}}): Review the full list of supported file types.
- [Licensing]({{< ref "conversion/nodejs-java/getting-started/licensing-and-subscription" >}}): Check details on licensing and evaluation.
- [Technical Support]({{< ref "conversion/nodejs-java/technical-support" >}}): Contact support for assistance if you encounter issues.
