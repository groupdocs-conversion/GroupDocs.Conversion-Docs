---
id: convert-to-email-with-advanced-options
url: conversion/nodejs-java/convert-to-email-with-advanced-options
title: Convert to email formats with advanced options
weight: 24
description: "Convert to email formats with advanced options using GroupDocs.Conversion for Node.js via Java."
productName: GroupDocs.Conversion for Node.js via Java
hideChildren: False
---

Use `EmailConvertOptions` to select the output format. To control how the source message is read, use [EmailLoadOptions](/conversion/nodejs-java/load-email-document-with-options/).

```js
import { Converter, EmailConvertOptions, EmailFileType } from '@groupdocs/groupdocs.conversion';

const options = new EmailConvertOptions();
options.setFormat(EmailFileType.Msg);

const converter = new Converter("message.eml");
converter.convert("message.msg", options);
```
