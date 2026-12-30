---
id: context-aware-conversion
url: conversion/nodejs-java/use-cases/context-aware-conversion/
title: "Control Conversion Output and Completion with Contexts in Node.js"
description: "Use source and target metadata during loading, PDF output selection and document or page completion with GroupDocs.Conversion for Node.js via Java 26.12."
keywords: [context-aware conversion Node.js, LoadContext, SaveContext, ConvertedPageContext, PDF output streams, GroupDocs.Conversion Node.js]
productName: GroupDocs.Conversion for Node.js via Java
author: GroupDocs Team
draft: false
toc: true
hideChildren: false
---

# Control Conversion Output and Completion with Contexts in Node.js

Context-aware conversion supplies source, target or page metadata at the stage where an application makes a conversion decision. This use case loads a fictional text report, writes a PDF output stream and records completion. A second operation selects loading and conversion options through contexts and observes page completion.

## Overview

An application that handles conversion needs to associate results with their source. Contexts put those decisions beside the relevant stage. `LoadContext` describes loading, while `SaveContext` describes the output being requested. Completion contexts describe the converted result after work has occurred.

The fixture is a synthetic UTF-8 TXT report. One method produces `Result/report.pdf` using a caller-owned memory stream. The other verifies page callbacks without persisting another output file.

## When should I use context-aware callbacks?

Use context-aware callbacks when a conversion decision or completion record depends on the source name, source format, target format or page number. Choose the callback for the stage you need: loading, option selection, output selection or completed output.

## Contexts used by this workflow

| Stage | Context | Information used here |
|---|---|---|
| Load options | LoadContext | Source filename |
| Conversion options | ConvertContext | Source file type |
| Document output | Stream callback | Output stream |
| Page completion | ConvertedPageContext | Page number |

## Prerequisites and installation

Use Node.js 20 or later, Java 17, and GroupDocs.Conversion for Node.js via Java 26.12.

```bash
npm install @groupdocs/groupdocs.conversion
```

## Select the document output stream

The first example writes the converted PDF to a caller-owned `ByteArrayOutputStream`, then saves those bytes after conversion finishes.

```js
import java from 'java';
import { writeFileSync } from 'fs';
import { Converter, PdfConvertOptions } from '@groupdocs/groupdocs.conversion';

const ByteArrayOutputStream = java.import('java.io.ByteArrayOutputStream');
const bytes = new ByteArrayOutputStream();

const converter = new Converter("documents/report.txt");
converter.convert(() => bytes, new PdfConvertOptions());

writeFileSync("Result/report.pdf", Buffer.from(bytes.toByteArray()));
console.log("PASS document conversion");
```

Only after `convert` returns does the method write the caller-owned bytes to `Result/report.pdf`.

## Choose load and conversion options from contexts

`Converter.withLoadContext` opens the source and returns load options from the `LoadContext`. `convertPagesWithContext` then receives a conversion-options provider and a page completion callback.

```js
import { Converter, PdfConvertOptions, WordProcessingLoadOptions } from '@groupdocs/groupdocs.conversion';

const stages = [];
const converter = Converter.withLoadContext("documents/report.txt", (context) => {
  if (context.getSourceFileName() !== "report.txt") {
    throw new Error("Load name");
  }
  stages.push("load");
  return new WordProcessingLoadOptions();
});

converter.convertPagesWithContext((context) => {
  stages.push("options");
  return new PdfConvertOptions();
}, (context) => {
  if (context.getPage() !== 1) {
    throw new Error("Page number");
  }
  stages.push("page-completed");
});

if (stages.join(",") !== "load,options,page-completed") {
  throw new Error("Page callback sequence: " + stages.join(", "));
}

console.log("PASS page callbacks: " + stages.join(", "));
```

When loading through an input-stream provider, `LoadContext` can initially carry `FileType.Unknown` before detection. If your application already knows the format, set it explicitly in the returned load options.

## Assertions used by the sample

```js
function requireCondition(condition, message) {
  if (!condition) {
    throw new Error(message);
  }
}
```

## FAQ

### Does the page example create an additional PDF file?

No. It checks the completed-page context. The document example is the part that persists `Result/report.pdf`.

### Must every callback have the same source type?

No. Stream loading may precede format detection. Test your own loading route before enforcing a stricter condition.

## See also

- [Node.js documentation](https://docs.groupdocs.com/conversion/nodejs-java/)
- [API reference](https://reference.groupdocs.com/conversion/nodejs-java/)
