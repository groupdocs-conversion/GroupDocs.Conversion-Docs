---
id: audio
url: conversion/java/convert/audio
title: Convert audio files
weight: 20
description: "Convert audio files using GroupDocs.Conversion for Java."
productName: GroupDocs.Conversion for Java
hideChildren: False
---

Pass your application’s `IAudioConnector` implementation to `AudioLoadOptions`. GroupDocs.Conversion delegates transcoding to this connector. The connector must encode the source stream in the requested format.

Call the method with paths such as `song.mp3` and `song.wav` and a configured connector.

```java
import com.groupdocs.conversion.Converter;
import com.groupdocs.conversion.filetypes.AudioFileType;
import com.groupdocs.conversion.options.convert.AudioConvertOptions;
import com.groupdocs.conversion.options.load.AudioLoadOptions;
import com.groupdocs.conversion.integration.audio.IAudioConnector;

public class ConvertAudio {
    public static void convert(String inputPath, String outputPath, IAudioConnector connector) {
        AudioLoadOptions loadOptions = new AudioLoadOptions();
        loadOptions.setAudioConnector(connector);
        AudioConvertOptions options = new AudioConvertOptions();
        options.setFormat(AudioFileType.Wav);
        try (Converter converter = new Converter(inputPath, loadOptions)) {
            converter.convert(outputPath, options);
        }
    }
}
```

## Supported conversions

{{< include file="/conversion/java/_includes/supported-conversions/audio.md" type="page" >}}
