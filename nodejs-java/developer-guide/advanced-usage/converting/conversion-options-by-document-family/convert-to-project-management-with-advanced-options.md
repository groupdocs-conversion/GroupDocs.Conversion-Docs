---
id: convert-to-project-management-with-advanced-options
url: conversion/nodejs-java/convert-to-project-management-with-advanced-options
title: Convert to project management formats with advanced options
weight: 27
description: "Convert to project management formats with advanced options using GroupDocs.Conversion for Node.js via Java."
productName: GroupDocs.Conversion for Node.js via Java
hideChildren: False
---

Use `ProjectManagementConvertOptions` to select the output format. This example converts a Microsoft Project file to Microsoft Project Exchange format.

```js
import { Converter, ProjectManagementConvertOptions, ProjectManagementFileType } from '@groupdocs/groupdocs.conversion';

const options = new ProjectManagementConvertOptions();
options.setFormat(ProjectManagementFileType.Mpx);

const converter = new Converter("project.mpp");
converter.convert("project.mpx", options);
```
