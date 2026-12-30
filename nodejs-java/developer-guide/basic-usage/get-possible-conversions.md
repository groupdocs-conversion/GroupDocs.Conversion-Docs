---
id: get-possible-conversions
url: conversion/nodejs-java/get-possible-conversions
title: Get possible conversions
weight: 1
description: "This article explains how to obtain supported conversions when converting documents with GroupDocs.Conversion within your Node.js applications"
keywords: obtain supported conversions
productName: GroupDocs.Conversion for Node.js via Java
hideChildren: False
toc: True
---
There are multiple target formats available when converting documents with **[GroupDocs.Conversion](https://products.groupdocs.com/conversion/nodejs-java)** and you can always refer to [supported file formats]({{< ref "conversion/nodejs-java/getting-started/supported-document-formats.md" >}}) documentation for more details.  
But what about getting possible conversions programmatically? For example, it could allow end-users to select the target format for a specific document or to display the complete list of supported formats. 
Fortunately GroupDocs.Conversion API provides several ways to achieve this, so please check the available options below.

## Get possible conversions for a specific document

When you need to know possible conversions for a provided source document you can do this by following the below steps:

1.   Create an instance of the [Converter](#) class by passing the source document path as the constructor's parameter.
2.   Call the [getPossibleConversions](#) method of the converter object.

The method will return the [PossibleConversions](#) collection with a complete list of possible conversions for the source document type.

The following code snippet shows how to get possible conversions of the source document:

```js
import { Converter } from '@groupdocs/groupdocs.conversion';

const sourceFile = "sample.docx";
const converter = new Converter(sourceFile);
const conversions = converter.getPossibleConversions();

console.log(`${sourceFile} is of type ${conversions.getSource().getExtension()} and could be converted to:`);

const items = conversions.getAll();
for (let i = 0; i < items.size(); i += 1) {
  const item = items.get(i);
  console.log(`\t ${item.getFormat().getExtension()} as ${item.isPrimary() ? "primary" : "secondary"} conversion.`);
}
```

## Get all available conversions

Call the static [getAllPossibleConversions](#) method of the [Converter](#) class to get the supported source and target format pairs. First construct a converter with the path to an existing document to initialize the conversion registry. The query lists conversions for all supported source formats, regardless of the initialization document.

The following code snippet shows how to get all possible conversions:

```js
import { Converter } from '@groupdocs/groupdocs.conversion';

const converter = new Converter("sample.docx");
const conversions = Converter.getAllPossibleConversions();

for (let i = 0; i < conversions.size(); i += 1) {
  const conversion = conversions.get(i);
  console.log(`Source format: ${conversion.getSource().getExtension()}`);

  const items = conversion.getAll();
  for (let j = 0; j < items.size(); j += 1) {
    const item = items.get(j);
    console.log(`  ${item.getFormat().getExtension()} (${item.isPrimary() ? "primary" : "secondary"})`);
  }
}
```
