---
id: video
url: conversion/nodejs-java/convert/video
title: Convert video files
weight: 21
description: "Convert video files using GroupDocs.Conversion for Node.js via Java."
productName: GroupDocs.Conversion for Node.js via Java
hideChildren: False
---

Pass your application's `IVideoConnector` implementation to `VideoLoadOptions`. GroupDocs.Conversion delegates transcoding to this connector. The connector must encode the source stream in the requested format. The video connector must return a seekable stream positioned so the library can rewind and copy it.

```js
import java from 'java';
import { Converter, VideoConvertOptions, VideoFileType, VideoLoadOptions } from '@groupdocs/groupdocs.conversion';

const loadOptions = new VideoLoadOptions();
loadOptions.setVideoConnector(java.newProxy('com.groupdocs.conversion.integration.video.IVideoConnector', {
  convertVideo: function(sourceStream, convertOptions) {
    // Encode sourceStream with your video library and return a seekable Stream.
    return sourceStream;
  }
}));

const options = new VideoConvertOptions();
options.setFormat(VideoFileType.Avi);

const converter = new Converter("clip.mp4", loadOptions);
converter.convert("clip.avi", options);
```

## Supported conversions

{{< include file="/conversion/nodejs-java/_includes/supported-conversions/video.md" type="page" >}}
