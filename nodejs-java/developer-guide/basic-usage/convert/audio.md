---
id: audio
url: conversion/nodejs-java/convert/audio
title: Convert audio files
weight: 20
description: "Convert audio files using GroupDocs.Conversion for Node.js via Java."
productName: GroupDocs.Conversion for Node.js via Java
hideChildren: False
---

Pass your application's `IAudioConnector` implementation to `AudioLoadOptions`. GroupDocs.Conversion delegates transcoding to this connector. The connector must encode the source stream in the requested format.

```js
import java from 'java';
import { AudioConvertOptions, AudioFileType, AudioLoadOptions, Converter } from '@groupdocs/groupdocs.conversion';

const loadOptions = new AudioLoadOptions();
loadOptions.setAudioConnector(java.newProxy('com.groupdocs.conversion.integration.audio.IAudioConnector', {
  convertAudio: function(sourceStream, convertOptions) {
    // Encode sourceStream with your audio library and return the converted InputStream.
    return sourceStream;
  }
}));

const options = new AudioConvertOptions();
options.setFormat(AudioFileType.Wav);

const converter = new Converter("song.mp3", loadOptions);
converter.convert("song.wav", options);
```

## Supported conversions

{{< include file="/conversion/nodejs-java/_includes/supported-conversions/audio.md" type="page" >}}
