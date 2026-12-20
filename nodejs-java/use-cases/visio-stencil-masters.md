---
id: visio-stencil-masters
url: conversion/nodejs-java/use-cases/visio-stencil-masters/
title: "Export Selected Visio Stencil Masters to PDF and PNG in Node.js"
description: "Select master shapes from VSS and VSSX stencils, preserve their requested order, and verify PDF and PNG outputs with GroupDocs.Conversion for Node.js via Java 26.12."
keywords: [Visio stencil Node.js, VSS to PDF, VSSX to PNG, selected master shapes, GroupDocs.Conversion Node.js, stencil page selection]
productName: GroupDocs.Conversion for Node.js via Java
author: GroupDocs Team
draft: false
toc: true
hideChildren: false
---

# Export Selected Visio Stencil Masters to PDF and PNG in Node.js

Stencil master conversion exports master shapes from VSS and VSSX files as document pages or individual images. This workflow selects masters 4 and 2, in that order. It creates a two-page PDF for review and separate PNG images for a shape catalog.

## Overview

A stencil library can contain shapes that a reviewer needs to inspect without opening the original authoring file. A PDF groups selected shapes into one deliverable, while individual PNGs can supply thumbnails for a catalog. These outputs answer different needs, so the example keeps both. The selected master numbers are explicit rather than derived from a potentially misleading document-information count.

This is a selected-master export, not a complete stencil inventory. It does not discover master names, enumerate every shape or reconstruct a diagram from its masters. Before applying the code to another stencil, choose valid master numbers and inspect their rendered content.

## What should I use to select individual stencil masters?

Use the standard conversion page-selection options because this workflow treats stencil masters as pages. For the verified fixtures, `setPages` with 4 and 2 selects those masters and requests that order. The PDF contains two pages, and the PNG save callback receives 4 followed by 2.

## Prerequisites

Use Node.js 20 or later, Java 17, and GroupDocs.Conversion for Node.js via Java 26.12. An unlicensed run can produce evaluation watermarks or encounter output restrictions.

The example expects `documents/sample.vss` and `documents/sample.vssx`. Replace them with stencils you can redistribute.

## Installation

```bash
npm install @groupdocs/groupdocs.conversion
```

## Export the selected masters as PDF

```js
import java from 'java';
import { Converter, PdfConvertOptions } from '@groupdocs/groupdocs.conversion';

const ArrayList = java.import('java.util.ArrayList');
const extension = "vss";

const pages = new ArrayList();
pages.add(4);
pages.add(2);

const options = new PdfConvertOptions();
options.setPages(pages);

const converter = new Converter("documents/sample." + extension);
converter.convert("Result/" + extension + "-masters-4-2.pdf", options);
```

During verification, each PDF contained two pages. Page dimensions followed the rendered shapes rather than a fixed A4 paper policy. A two-page result establishes page count but does not, by itself, prove which master appears first.

## Save each master as a PNG

```js
import java from 'java';
import { Converter, ImageConvertOptions, ImageFileType } from '@groupdocs/groupdocs.conversion';

const ArrayList = java.import('java.util.ArrayList');
const ByteArrayOutputStream = java.import('java.io.ByteArrayOutputStream');
const extension = "vss";

const pages = new ArrayList();
pages.add(4);
pages.add(2);

const options = new ImageConvertOptions();
options.setFormat(ImageFileType.Png);
options.setPages(pages);

const images = [];
const converter = new Converter("documents/sample." + extension);
converter.convert((page) => {
  const bytes = new ByteArrayOutputStream();
  images.push({ page, bytes });
  return bytes;
}, options);
```

After conversion, check the observed order and write each captured image:

```js
import { writeFileSync } from 'fs';

const observed = images.map((item) => item.page);
if (observed[0] !== 4 || observed[1] !== 2) {
  throw new Error("Unexpected master order: " + observed.join(", "));
}

for (const image of images) {
  const bytes = image.bytes.toByteArray();
  writeFileSync(`Result/${extension}-master-${image.page}.png`, Buffer.from(bytes));
}

console.log("PASS " + extension + " master order: " + observed.join(", "));
```

The image paths include both source format and master number, such as `Result/vss-master-4.png`.

## Validate the output contract

| Check | Expected result for each fixture |
|---|---|
| PDF export | One PDF with two pages |
| PNG callbacks | Exactly 4, then 2 |
| PNG files | Both images written |
| Source preservation | No writes to the input stencil |

## Known limitation: reported page count

`getDocumentInfo().getPagesCount()` can return 1 even though masters 4 and 2 export successfully. Do not use the reported page count to enumerate masters or validate the selection range.

## FAQ

### Can I use another list of masters?

Yes, replace the explicit page list with valid master numbers from your stencil. The selection `[4, 2]` is a fixture-specific example.

### Does this build a complete searchable shape catalog?

No. It produces selected PDF pages and PNG assets that another component could use.

## See also

- [Convert diagrams](https://docs.groupdocs.com/conversion/nodejs-java/convert/diagram/)
- [API reference](https://reference.groupdocs.com/conversion/nodejs-java/)
