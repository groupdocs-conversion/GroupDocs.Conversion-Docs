---
id: listening
url: conversion/nodejs-java/listening
title: Listening to conversion process events
linkTitle: Listening to events
weight: 4
description: "Follow this guide and learn how to track conversion process by subscribing to specific events of GroupDocs.Conversion for Node.js via Java API."
keywords: Track conversion process, Subscribe to conversion process events
productName: GroupDocs.Conversion for Node.js via Java
hideChildren: False
---
In some scenarios, it is necessary to track the conversion process and receive updates about the start, progress, and completion of the conversion. To address such requirements, [GroupDocs.Conversion](https://products.groupdocs.com/conversion/nodejs-java/) provides an extension point that allows client applications to subscribe to these events and receive real-time updates.

To enable event listening during the conversion process, follow these steps:

1. Implement the listener callbacks for start, progress, and completion.
2. Create an instance of the `ConverterSettings` class and configure it with the listener.
3. Pass the configured `ConverterSettings` instance to the `Converter` class constructor.
4. Call the `convert` method on the `Converter` class to start the conversion process.

{{< tabs "listen-to-conversion-process-events">}}
{{< tab "JavaScript" >}}
```js
import java from 'java';
import { Converter, ConverterSettings, PdfConvertOptions } from '@groupdocs/groupdocs.conversion';

const listener = java.newProxy('com.groupdocs.conversion.reporting.IConverterListener', {
  started: function() {
    console.log("Conversion started...");
  },
  progress: function(current) {
    console.log("... " + current + "% completed...");
  },
  completed: function() {
    console.log("... Conversion completed!");
  }
});

const settings = new ConverterSettings();
settings.setListener(listener);

const converter = new Converter("formatting.docx", settings);
converter.convert("converted.pdf", new PdfConvertOptions());
```
{{< /tab >}}
{{< tab "Console output" >}}  
{{< tab-text >}}
```
Conversion started...
... 7% completed...
... 14% completed...
... 100% completed...
... Conversion completed!
```
{{< /tab-text >}}
{{< /tab >}}
{{< /tabs >}}
