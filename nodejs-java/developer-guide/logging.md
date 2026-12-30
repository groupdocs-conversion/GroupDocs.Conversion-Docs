---
id: logging
url: conversion/nodejs-java/logging
title: Logging
weight: 4
description: "Learn how to enable logging in GroupDocs.Conversion for Node.js via Java."
keywords: logging, ConsoleLogger, ILogger
productName: GroupDocs.Conversion for Node.js via Java
hideChildren: False
toc: True
---

[GroupDocs.Conversion](https://products.groupdocs.com/conversion/nodejs-java/) provides logging capabilities to track the application's behavior, debug issues, and record important events. You can use the built-in `ConsoleLogger` class to log to the console or implement a custom logger.

## Logging to the Console

The `ConsoleLogger` class writes log messages to the standard console output.

```js
import { ConsoleLogger, Converter, ConverterSettings, PdfConvertOptions } from '@groupdocs/groupdocs.conversion';

const settings = new ConverterSettings();
settings.setLogger(new ConsoleLogger());

const converter = new Converter("formatting.docx", settings);
converter.convert("converted.pdf", new PdfConvertOptions());
```
