---
id: load-pdf-document-with-options
url: conversion/nodejs-java/load-pdf-document-with-options
title: Load PDF document with options
weight: 5
description: "Learn this article and check how to load and convert PDF documents with advanced options using GroupDocs.Conversion for Node.js via Java API."
keywords: Load document, Load and convert PDF document
productName: GroupDocs.Conversion for Node.js via Java
hideChildren: False
---
GroupDocs.Conversion provides [PdfLoadOptions](#) to give you control over how the source PDF document will be processed. The following options could be set:

*   **[setFormat](#)** allows you to specify explicitly the type of the source document. Available options are: *Pdf, Epub, Xps, Tex, Ps, Pcl*.
*   **[setRemoveEmbeddedFiles](#)** whether to remove the embedded files from the source document during the conversion.
*   **[setPassword](#)** specifies a password to unlock the protected document.
*   **[setHidePdfAnnotations](#)** specifies that annotations in the source document should be hidden.
*   **[setFlattenAllFields](#)** specifies that all fields in the source document should be flattened during the conversion.
*   **[setRemoveJavascript](#)** removes JavaScript while loading a PDF.
*   **[setClearBuiltInDocumentProperties](#)** and **[setClearCustomDocumentProperties](#)** clear document metadata during conversion.

### Flatten all fields

The following code snippet shows how to convert a PDF document and flatten all fields:

```js
import { Converter, PdfLoadOptions, WordProcessingConvertOptions } from '@groupdocs/groupdocs.conversion';

const loadOptions = new PdfLoadOptions()
loadOptions.setFlattenAllFields(true)

const converter = new Converter("sample.pdf", loadOptions)

const outputPath = "ConvertPdfAndFlattenAllFields.docx"

const convertOptions = new WordProcessingConvertOptions()

console.log(`Pdf document converted successfully to ${outputPath} (pdf & flatten all fields)`)
converter.convert(outputPath, convertOptions)
```

### Hide annotations

The following code snippet shows how to convert a PDF document and hide annotations:

```js
import { Converter, PdfLoadOptions, WordProcessingConvertOptions } from '@groupdocs/groupdocs.conversion';

const loadOptions = new PdfLoadOptions()
loadOptions.setHidePdfAnnotations(true)

const converter = new Converter("sample.pdf", loadOptions)

const outputPath = "ConvertPdfAndHideAnnotations.docx"

const convertOptions = new WordProcessingConvertOptions()

console.log(`Pdf document converted successfully to ${outputPath} (pdf & hide annotations)`)
converter.convert(outputPath, convertOptions)
```

### Remove embedded files

The following code snippet shows how to convert a PDF document and remove embedded files:

```js
import { Converter, PdfLoadOptions, WordProcessingConvertOptions } from '@groupdocs/groupdocs.conversion';

const loadOptions = new PdfLoadOptions()
loadOptions.setRemoveEmbeddedFiles(true)

const converter = new Converter("sample.pdf", loadOptions)

const outputPath = "ConvertPdfAndRemoveEmbeddedFiles.docx"

const convertOptions = new WordProcessingConvertOptions()

console.log(`Pdf document converted successfully to ${outputPath} (pdf & remove embedded files)`)
converter.convert(outputPath, convertOptions)
```

### Remove JavaScript

The following code snippet shows how to convert a PDF document and remove JavaScript:

```js
import { Converter, PdfLoadOptions, WordProcessingConvertOptions } from '@groupdocs/groupdocs.conversion';

const loadOptions = new PdfLoadOptions();
loadOptions.setRemoveJavascript(true);

const converter = new Converter("sample.pdf", loadOptions);
converter.convert("converted.docx", new WordProcessingConvertOptions());
```
