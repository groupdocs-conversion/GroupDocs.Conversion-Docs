---
id: convert-each-email-attachment-to-different-format
url: conversion/nodejs-java/convert-each-email-attachment-to-different-format
title: Convert each email attachment to different format
weight: 2
description: "Follow this guide and learn how to convert email attachments to different format based on attachment type using GroupDocs.Conversion for Node.js via Java."
keywords: Convert email attachments, Convert MSG attachments, Convert EML attachments
productName: GroupDocs.Conversion for Node.js via Java
hideChildren: False
---
To convert each attachment within an email to a different format using [GroupDocs.Conversion for Node.js via Java](https://products.groupdocs.com/conversion/nodejs-java/), use the [EmailLoadOptions](https://reference.groupdocs.com/conversion/nodejs-java/com.groupdocs.conversion.options.load/emailloadoptions/) class. This class provides various properties to customize the loading and conversion of email documents.

The following code snippet shows how to convert each attachment to a different format based on attachment type:

```js
import java from 'java';
import { Converter, EmailFileType, EmailLoadOptions, ImageConvertOptions, PdfConvertOptions, WordProcessingConvertOptions, WordProcessingFileType } from '@groupdocs/groupdocs.conversion';

const FileOutputStream = java.import('java.io.FileOutputStream');
let index = 0;

const emailLoadOptions = new EmailLoadOptions();
emailLoadOptions.setConvertOwner(true);
emailLoadOptions.setConvertOwned(true);
emailLoadOptions.setDepth(2);

const converter = new Converter("with-attachment.eml", emailLoadOptions);

converter.convert(
  (fileType) => {
    const fileName = `converted/converted_${index}.${fileType.getExtension()}`;
    index += 1;
    return new FileOutputStream(fileName);
  },
  (sourceFileName, fileType) => {
    if (fileType.equals(EmailFileType.Eml)) {
      return new WordProcessingConvertOptions();
    }
    if (fileType.equals(WordProcessingFileType.Txt)) {
      return new PdfConvertOptions();
    }
    return new ImageConvertOptions();
  }
);
```
