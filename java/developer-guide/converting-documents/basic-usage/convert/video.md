---
id: video
url: conversion/java/convert/video
title: Convert video files
weight: 21
description: "Convert video files using GroupDocs.Conversion for Java."
productName: GroupDocs.Conversion for Java
hideChildren: False
---

Pass your application’s `IVideoConnector` implementation to `VideoLoadOptions`. GroupDocs.Conversion delegates transcoding to this connector. The connector must encode the source stream in the requested format. The video connector must return a seekable stream positioned so the library can rewind and copy it.

Call the method with paths such as `clip.mp4` and `clip.avi` and a configured connector.

```java
import com.groupdocs.conversion.Converter;
import com.groupdocs.conversion.filetypes.VideoFileType;
import com.groupdocs.conversion.options.convert.VideoConvertOptions;
import com.groupdocs.conversion.options.load.VideoLoadOptions;
import com.groupdocs.conversion.integration.video.IVideoConnector;

public class ConvertVideo {
    public static void convert(String inputPath, String outputPath, IVideoConnector connector) {
        VideoLoadOptions loadOptions = new VideoLoadOptions();
        loadOptions.setVideoConnector(connector);
        VideoConvertOptions options = new VideoConvertOptions();
        options.setFormat(VideoFileType.Avi);
        try (Converter converter = new Converter(inputPath, loadOptions)) {
            converter.convert(outputPath, options);
        }
    }
}
```

## Supported conversions

{{< include file="/conversion/java/_includes/supported-conversions/video.md" type="page" >}}
