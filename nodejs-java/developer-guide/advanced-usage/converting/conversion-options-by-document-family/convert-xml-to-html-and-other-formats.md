---
id: convert-xml-to-html-and-other-formats
url: conversion/nodejs-java/convert-xml-to-html-and-other-formats
title: Convert XML with XSLT
weight: 28
description: "Convert XML with XSLT using GroupDocs.Conversion for Node.js via Java."
productName: GroupDocs.Conversion for Node.js via Java
hideChildren: False
---

Provide an XSLT stylesheet that transforms the source XML to HTML. To produce PDF or DOCX from the transformed document, choose `PdfConvertOptions` or `WordProcessingConvertOptions` and the corresponding output extension.

```js
import java from 'java';
import { readFileSync } from 'fs';
import { Converter, WebConvertOptions, XmlLoadOptions } from '@groupdocs/groupdocs.conversion';

const GroupDocsOutputStream = java.import('com.groupdocs.conversion.custom.GroupDocsOutputStream');
const stylesheet = readFileSync("stylesheet.xsl");

const loadOptions = new XmlLoadOptions();
loadOptions.setXsltFactory(() => {
  const stream = new GroupDocsOutputStream();
  const bytes = java.newArray('byte', Array.from(stylesheet));
  stream.write(bytes, 0, bytes.length);
  stream.setPosition(0);
  return stream;
});

const converter = new Converter("books.xml", loadOptions);
converter.convert("output.html", new WebConvertOptions());
```

The supplier creates a fresh stream over the stylesheet bytes each time the converter requests it.
