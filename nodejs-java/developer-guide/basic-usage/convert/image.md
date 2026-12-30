---
id: convert-image
url: conversion/nodejs-java/convert/image
title: Convert images
linkTitle: Images
weight: 50
description: "Learn this article and check how to convert JPG, PNG, TIFF and other images into various file formats with several lines of JavaScript code"
keywords: Convert Image, Convert JPG, Convert PNG, Convert PSD, Convert TIFF
productName: GroupDocs.Conversion for Node.js via Java
hideChildren: False
toc: True
---

## About image file formats

An image file format is a standard method for organizing and storing images on devices like computers, tablets, and smartphones. Digital images store image data in a 2-dimensional grid of pixels where each pixel is a representation of color in terms of a number of bits. Image file types are classified into vector image formats and raster image formats. 3D Images are another type of vector image file format that is used for managing 3D images.

### Raster formats

**Raster Graphics** are digital images that comprise pixels data for the representation of colors. These are the most common image types for graphics used for the web as well as digital photos. Some of the raster images can be compressed to reduce image file size. Common raster image file extensions and their file formats include **BMP** (Bitmap image file), **PNG** (Portable Network Graphics), and **GIF** (Graphics Interchange File).

### Vector formats

**Vector images** are defined by 2D points, instead of pixels, which are connected to give a geometric shape to the image. The points have properties that define the direction of paths, color, shape, curve, thickness, and fill. Common vector image file extensions and their file formats include **SVG** (Scalable Vector Graphics), **EPS** (Encapsulated PostScript language), and **PDF** (Portable Document Format).

## Supported image file conversions

{{< include file="/conversion/nodejs-java/_includes/supported-conversions/image.md" type="page" >}}

## Convert image to PDF

Converting an image into a PDF file is a common use case for example when you need to create a PDF document from a scanned paper. [GroupDocs.Conversion](https://products.groupdocs.com/conversion/nodejs-java) allows resolving this task easily and intuitively just using a few lines of JavaScript code as described below:

1. Create an instance of the `Converter` class and pass the source JPG file path as a constructor parameter. You may specify absolute or relative file paths as per your requirements.
2. Create an instance of the `PdfConvertOptions` class.
3. Call the `convert` method and pass the filename for the converted PDF file and the `PdfConvertOptions` object from the previous step as parameters.

```js
import { Converter, PdfConvertOptions } from '@groupdocs/groupdocs.conversion';

// Load the source JPG file
const converter = new Converter("sample.jpg");
// Set the convert options for PDF format
const options = new PdfConvertOptions();
// Convert to PDF format
converter.convert("converted.pdf", options);
```

NOTE: The code example above is the same for other image formats into PDF conversion, the only difference - you have to provide the file name with the appropriate extension.

## Convert image to Excel

If you need to get data from your previous tax returns into Excel and you only have printed copies just take a picture of each one and convert these images into XLS/XLSX workbook.

### Convert JPG to XLSX

```js
import { Converter, SpreadsheetConvertOptions } from '@groupdocs/groupdocs.conversion';

// Load the source JPG file
const converter = new Converter("sample.jpg");
const options = new SpreadsheetConvertOptions();
// Save converted XLS file
converter.convert("jpg-converted-to.xlsx", options);
```

### Convert PNG to XLSX

```js
import { Converter, SpreadsheetConvertOptions } from '@groupdocs/groupdocs.conversion';

// Load the source PNG  file
const converter = new Converter("sample.png");
const options = new SpreadsheetConvertOptions();
// Save converted XLS file
converter.convert("png-converted-to.xlsx", options);
```

## Convert image to PowerPoint presentation

If you need to make a PowerPoint presentation from images of **PNG**, **JPG/JPEG**, **TIF/TIFF**, **GIF**, or other formats, a possible solution is to convert them programmatically.  
Let’s review several code examples in JavaScript language below and see how to transform an image into a PPT/PPTX presentation.

### Convert JPG to PPTX

```js
import { Converter, PresentationConvertOptions } from '@groupdocs/groupdocs.conversion';

// Load the source JPG file
const converter = new Converter("sample.jpg");
const options = new PresentationConvertOptions();
// Save converted PPT file  
converter.convert("jpg-converted-to.pptx", options);
```

### Convert PNG to PPTX

```js
import { Converter, PresentationConvertOptions } from '@groupdocs/groupdocs.conversion';

// Load the source PNG file
const converter = new Converter("sample.jpg");
const options = new PresentationConvertOptions();
// Save converted PPT file
converter.convert("png-converted-to.pptx", options);
```

## Convert image to Microsoft Word document

To easily transform images into Microsoft Word documents programmatically, please check the following code snippet in JavaScript:

```js
import { Converter, WordProcessingConvertOptions } from '@groupdocs/groupdocs.conversion';

// Load the source JPG file
const converter = new Converter("sample.jpg");
const options = new WordProcessingConvertOptions();
// Save converted DOCX file
converter.convert("jpg-converted-to.docx", options);
```

## Convert HEIC images

HEIC images can be converted when a decoder is supplied through `RasterImageLoadOptions.setHeicConnector(...)`. The connector implements `IHeicConnector` and returns decoded bitmap data. A decoder implementation is required.

```js
import java from 'java';
import { Converter, ImageConvertOptions, RasterImageLoadOptions } from '@groupdocs/groupdocs.conversion';

const BitmapInfo = java.import('com.groupdocs.conversion.contracts.BitmapInfo');

const heicConnector = java.newProxy('com.groupdocs.conversion.integration.heic.IHeicConnector', {
  getBitmapInfo: function(heicStream) {
    // Decode heicStream with your HEIC library and return an Aspose Bitmap if needed.
    return null;
  },
  getDecodedBitmapInfo: function(heicStream) {
    // Decode heicStream with your HEIC library and return packed pixels.
    const width = 1;
    const height = 1;
    const pixels = java.newArray('byte', [0, 0, 0, 255]);
    return BitmapInfo.create(pixels, width, height, BitmapInfo.PixelFormat.Bgra32);
  }
});

const loadOptions = new RasterImageLoadOptions();
loadOptions.setHeicConnector(heicConnector);

const converter = new Converter("image.heic", loadOptions);
converter.convert("image.png", new ImageConvertOptions());
```
