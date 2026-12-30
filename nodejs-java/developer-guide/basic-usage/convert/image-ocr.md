---
id: convert-image-with-ocr
url: conversion/nodejs-java/convert/image-with-ocr
title: Convert images with optical character recognition
linkTitle: Images OCR
weight: 55
description: "In this article, you will learn how to convert an image file to text or PDF using OCR with GroupDocs.Conversion for Node.js via Java."
keywords: Convert JPG to DOCX, Convert PNG to PDF, OCR image, Image ocr,
productName: GroupDocs.Conversion for Node.js via Java
toc: True
structuredData:
  showOrganization: True
  application:
    name: Convert Image with OCR in Node.js
    description: Convert JPG to PDF natively with high performance using Node.js and GroupDocs.Conversion for Node.js via Java APIs
    productCode: conversion
    productPlatform: nodejs-java
  showVideo: True
  howTo:
    name: How to convert JPG to PDF with OCR in Node.js
    description: Learn how to convert JPG to PDF with OCR in Node.js step by step
    steps:
      - name: Load source JPG file
        text: Create an instance of Converter class and pass source JPG file path as a constructor parameter. You may specify absolute or relative file paths as per your requirements.
      - name: Specify convert options
        text: Create an instance of PdfConvertOptions class.
      - name: Convert to PDF and save result
        text: Call Converter class convert method and pass the filename for the converted PDF file and the PdfConvertOptions object from the previous step as parameters.
---

## About image file formats

An image file format is a standard method for organizing and storing images on devices like computers, tablets and smartphones. Digital images store image data in a 2-dimensional grid of pixels where each pixel is a representation of color in terms of a number of bits. Image file types are classified into vector image formats and raster image formats. 3D Images are another type of vector image file format that is used for managing 3D images.

### Raster formats

**Raster Graphics** are digital images that comprise of pixels data for the representation of colors. These are the most common image types for graphics used for the web as well as digital photos. Some of the raster images can be compressed to reduce image file size. Common raster image file extensions and their file formats include **BMP** (Bitmap image file), **PNG** (Portable Network Graphics) and **GIF** (Graphics Interchange File).

### Vector formats

**Vector images** are defined by 2D points, instead of pixels, which are connected to give a geometric shape to the image. The points have properties that define the direction of paths, color, shape, curve, thickness, and fill. Common vector image file extensions and their file formats include **SVG** (Scalable Vector Graphics), **EPS** (Encapsulated PostScript language) and **PDF** (Portable Document Format).

## Convert from an image using OCR

With [GroupDocs.Conversion](https://products.groupdocs.com/conversion/nodejs-java) you can easily convert your image files using OCR.

To allow OCR conversions [GroupDocs.Conversion](https://products.groupdocs.com/conversion/nodejs-java) provides an extension point to offload the actual OCR process to the OCR processing library, but at the same time gives you the simplicity of conversion setup.

GroupDocs.Conversion offloads OCR to an `IOcrConnector` implementation. Choose an OCR library, implement the connector, and pass it through `ImageLoadOptions`.

The following example uses `java.newProxy` to implement the connector in Node.js. Replace the `recognize` body with a call to your OCR engine and return a `RecognizedImage`.

{{< tabs "convert-image-using-ocr">}}
{{< tab "JavaScript" >}}
```js
import java from 'java';
import { Converter, ImageLoadOptions, PdfConvertOptions } from '@groupdocs/groupdocs.conversion';

const RecognizedImage = java.import('com.groupdocs.conversion.integration.ocr.RecognizedImage');

const ocrConnector = java.newProxy('com.groupdocs.conversion.integration.ocr.IOcrConnector', {
  recognize: function(imageStream) {
    // Call your OCR engine with imageStream and return recognized lines and fragments.
    return RecognizedImage.EMPTY;
  }
});

const imageLoadOptions = new ImageLoadOptions();
imageLoadOptions.setOcrConnector(ocrConnector);

const converter = new Converter("sample.jpeg", imageLoadOptions);
converter.convert("converted.pdf", new PdfConvertOptions());
```
{{< /tab >}}
{{< tab "sample.jpeg" >}}  
{{< tab-text >}}
`sample.jpeg` is the sample file used in this example. Click [here](/conversion/nodejs-java/_images/sample.jpeg) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "converted.pdf" >}}  
{{< tab-text >}}
`converted.pdf` is the expected output PDF file. Click [here](/conversion/nodejs-java/_sample_files/developer-guide/converting-documents/image-ocr/converted.pdf) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< /tabs >}}

Install an OCR processing library, implement `IOcrConnector`, load the image into `Converter` with that connector, select the output format, and GroupDocs.Conversion produces the converted file.

{{< alert style="info" >}}
Refer to the [API reference](https://reference.groupdocs.com/conversion/nodejs-java/com.groupdocs.conversion.options.convert/) for more conversion options and customizations.
{{< /alert >}}
