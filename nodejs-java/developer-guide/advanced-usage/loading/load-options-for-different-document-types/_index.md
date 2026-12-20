---
id: load-options-for-different-document-types
url: conversion/nodejs-java/load-options-for-different-document-types
title: Load options for different document types
weight: 2
description: "This article demonstrates how to load and convert PDF. Word, Excel, PowerPoint documents and Images using GroupDocs.Conversion for Node.js via Java API."
keywords: Load PDF, Load Word, Load Excel, Load PowerPoint, Load CAD, Load Image
productName: GroupDocs.Conversion for Node.js via Java
hideChildren: True
---

**[GroupDocs.Conversion for Node.js via Java](https://products.groupdocs.com/conversion/nodejs-java)** provides extensive functionality for converting documents between various formats. To ensure accurate and customized conversions, the library offers **load options** tailored to specific document types. This feature enables developers to control the behavior of the document loading process by configuring options suited to the format being processed.

## Overview of Load Options

Load options allow you to specify:

- The password for protected files.
- Specific pages or ranges of pages to convert.
- Encoding options for text-based files.
- Metadata handling.
- Format-specific settings (e.g., handling track changes in Word documents or enabling slide show mode for PowerPoint presentations).

By leveraging load options, you can optimize the conversion process and ensure precise handling of various document types.

## Supported Document Types

**[GroupDocs.Conversion for Node.js via Java](https://products.groupdocs.com/conversion/nodejs-java)** supports load options for a wide range of document formats, including but not limited to:

- **Word Processing Documents** (e.g., DOC, DOCX, RTF, ODT)
- **Spreadsheets** (e.g., XLS, XLSX, ODS, CSV)
- **Presentations** (e.g., PPT, PPTX, ODP)
- **Portable Document Format** (PDF)
- **Images** (e.g., PNG, JPG, BMP, SVG)
- **Text Files** (e.g., TXT, CSV)
- **CAD Drawings** (e.g., DWG, DXF)
- **Email Messages** (e.g., MSG, EML)
- **Markup Formats** (e.g., HTML, XML)

Each document type may have specific load options that cater to its unique requirements.

## Format-specific load options

- [Database documents](/conversion/nodejs-java/load-database-document-with-options/)
- [Diagrams](/conversion/nodejs-java/load-diagram-document-with-options/)
- [eBooks](/conversion/nodejs-java/load-ebook-document-with-options/)
- [Images](/conversion/nodejs-java/load-image-document-with-options/)

## Key Features of Load Options

### Password Protection
For documents secured with passwords, you can provide the password during loading to enable conversion.

### Page Range Selection
Define specific pages or ranges of pages to convert, reducing processing time and focusing on relevant content.

### Format-Specific Customizations
Configure settings unique to the document type, such as:
- Preserving hidden slides in PowerPoint.
- Displaying revisions in Word documents.
- Adjusting image quality and resolution.

### Metadata Management
Handle metadata such as titles, authors, and other properties during the conversion process.

## Conclusion

The load options feature in **[GroupDocs.Conversion for Node.js via Java](https://products.groupdocs.com/conversion/nodejs-java)** offers developers powerful tools to fine-tune the document loading process, ensuring flexibility and precision in handling diverse file formats. By understanding and utilizing these options, you can create efficient and robust document conversion workflows.

Explore the documentation further to dive into format-specific load options and advanced usage scenarios.

## Archive load options

See [Load compression document with options]({{< ref "conversion/nodejs-java/developer-guide/advanced-usage/loading/load-options-for-different-document-types/load-compression-document-with-options.md" >}}) for source formats, passwords, and nested archive processing.
