---
id: convert-to-image-with-advanced-options
url: conversion/nodejs-java/convert-to-image-with-advanced-options
title: Convert to Image with advanced options
weight: 2
description: "Follow this guide and learn how to convert documents to image with height, width, resolution, brightness and other customizations using GroupDocs.Conversion for Node.js via Java."
keywords: Convert to Image, Convert Image
productName: GroupDocs.Conversion for Node.js via Java
hideChildren: False
---
[**GroupDocs.Conversion**](#) provides [ImageConvertOptions](#) to give you control over conversion result when convert to image. Along with [common convert options](#) from base class [ImageConvertOptions](#) has the following additional options:
*   [setFormat](#) specifies desired result document type. Available options are: *Tiff, Tif, Jpg, Jpeg, Png, Gig, Bmp, Ico, Psd, Wmf, Emf, Dcm, Webp, Dng, Svg, Jp2, Odg, J2c, J2k, Jpx, Jpf, Jpm, Eps, Cgm, Cdr, Cmx, Dib, Jpc, Jls, DjVu*
*   [setWidth](#) specifies desired image width after conversion.
*   [setHeight](#) specifies desired image height after conversion.
*   [setHorizontalResolution](#) specifies desired image horizontal resolution after conversion.
*   [setVerticalResolution](#) specifies desired image vertical resolution after conversion.
*   [setGrayscale](#) specifies if true converted image will be grayscaled.
*   [setRotateAngle](#) specifies image rotation angle.
*   [setFlipMode](#) specifies image flip mode. Available options are: *None, FlipX, FlipY, FlipXY*.
*   [setBrightness](#) adjusts image brightness.
*   [setContrast](#) adjusts image contrast.
*   [setGamma](#) adjust image gamma. 
*   [setJpegOptions](#) sets JPEG specific convert options.
*   [setTiffOptions](#) sets TIFF specific convert options.
*   [setPsdOptions](#) sets PSD specific convert options.
*   [setWebpOptions](#) sets WebP specific convert options.  
*   [setUsePdf](#). Sometimes, for better rendering and elements positioning the source document should be converted to PDF first. If this property is set to *true*, the input firstly is converted to PDF and after that to desired format.

The following code snippet shows how to convert to image with advanced options

```js
import { Converter, ImageConvertOptions, ImageFileType, ImageFlipModes } from '@groupdocs/groupdocs.conversion';

const converter = new Converter("sample.pdf");
const convertOptions = new ImageConvertOptions();

convertOptions.setFormat(ImageFileType.Png);
convertOptions.setFlipMode(ImageFlipModes.FlipY);
convertOptions.setBrightness(50);
convertOptions.setContrast(50);
convertOptions.setGamma(0.5);
convertOptions.setGrayscale(true);
convertOptions.setHorizontalResolution(300);
convertOptions.setVerticalResolution(100);
convertOptions.setPageNumber(1);
convertOptions.setPagesCount(1);

converter.convert("ConvertToImageWithAdvancedOptions-converted-page-1.png", convertOptions);
```

### JpegOptions

[JpegOptions](#) is subset of [ImageConvertOptions](#) which allow enhanced control over conversions to JPEG format. 

The following options are available:

*   [setQuality](#) specifies desired image quality.
*   [setColorMode](#) sets JPEG color mode. Available options are: *Rgb, YCbCr, Cmyk, Ycck, Grayscale*.
*   [setCompression](#) sets JPEG compression methods. Available options are: *Baseline, Progressive, Lossless, JpegLs*.

### TiffOptions

[TiffOptions](#) is subset of  [ImageConvertOptions](#) which allow enhanced control over conversions to TIFF format. 

The following options are available:

*   [setCompression](#) sets TIFF compression method. Available options are: None, Lzw, Ccitt3, Ccitt4, Rle.

### PsdOptions

[PsdOptions](#) is subset of [ImageConvertOptions](#) which allow enhanced control over conversions to PSD format. 

The following options are available:

*   [setChannelBitsCount](#) specifies bits count per channel.
*   [setChannelsCount](#) specifies color channels count.
*   [setColorMode](#) sets PSD color mode.
*   [setCompression](#) sets compression method. Available options are: Raw, Rle.
*   [setVersion](#) sets PSD file version.

### WebpOptions

[WebpOptions](#) is subset of [ImageConvertOptions](#) which allow enhanced control over conversions to WebP format. 

The following options are available:

*   [setLossless](#) specifies if the compression of the converted file will be lossless.
*   [setQuality](#) specifies the quality of the converted file.
