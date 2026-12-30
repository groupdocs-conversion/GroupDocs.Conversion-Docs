---
id: load-note-document-with-options
url: conversion/nodejs-java/load-note-document-with-options
title: Load Note document with options
weight: 4
description: "Learn this article and check how to load and convert Microsoft OneNote documents with advanced options using GroupDocs.Conversion for Node.js via Java API."
keywords: Load document, Load Microsoft OneNote document
productName: GroupDocs.Conversion for Node.js via Java
hideChildren: False
---
GroupDocs.Conversion provides [NoteLoadOptions](#) to give you control over how the source Note document will be processed. The following options could be set:

*   **[setDefaultFont](#)** specifies a default font for Note document. The specified font will be used if a font is missing.
*   **[setFontSubstitutes](#)** specifies substitutes specific fonts from the Note document.
*   **[setPassword](#)** specifies a password to unlock the protected document.

### Specify font substitution

The following code snippet shows how to convert a Note document and specify font substitution for missing fonts:

```js
import java from 'java';
import { Converter, FontSubstitute, NoteLoadOptions, PdfConvertOptions } from '@groupdocs/groupdocs.conversion';

const outputPath = "convertNoteBySpecifyingFontSubstitution.pdf"

const fontSubstitutes = java.newInstanceSync("java.util.ArrayList")
fontSubstitutes.add(FontSubstitute.create("Tahoma", "Arial"));
fontSubstitutes.add(FontSubstitute.create("Times New Roman", "Arial"));

const loadOptions = new NoteLoadOptions();
loadOptions.setFontSubstitutes(fontSubstitutes);

const converter = new Converter("sample.one", loadOptions)
const convertOptions = new PdfConvertOptions()

console.log(`Note document converted successfully to ${outputPath} (specifying font subs)`)
converter.convert(outputPath, convertOptions)
```
