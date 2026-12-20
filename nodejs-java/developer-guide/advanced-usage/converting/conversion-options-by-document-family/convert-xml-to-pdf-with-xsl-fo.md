---
id: convert-xml-to-pdf-with-xsl-fo
url: conversion/nodejs-java/convert-xml-to-pdf-with-xsl-fo
title: Convert XML to PDF with XSL-FO
weight: 29
description: "Convert XML to PDF with XSL-FO using GroupDocs.Conversion for Node.js via Java."
productName: GroupDocs.Conversion for Node.js via Java
hideChildren: False
---

Provide a stylesheet whose transformation generates XSL Formatting Objects. The formatting objects describe the page layout for the PDF.

```js
import java from 'java';
import { readFileSync } from 'fs';
import { Converter, PdfConvertOptions, XmlLoadOptions } from '@groupdocs/groupdocs.conversion';

const GroupDocsOutputStream = java.import('com.groupdocs.conversion.custom.GroupDocsOutputStream');
const stylesheet = readFileSync("stylesheet.xsl");

const loadOptions = new XmlLoadOptions();
loadOptions.setXslFoFactory(() => {
  const stream = new GroupDocsOutputStream();
  const bytes = java.newArray('byte', Array.from(stylesheet));
  stream.write(bytes, 0, bytes.length);
  stream.setPosition(0);
  return stream;
});

const converter = new Converter("books.xml", loadOptions);
converter.convert("output.pdf", new PdfConvertOptions());
```

The supplier creates a fresh stream over the stylesheet bytes each time the converter requests it.
