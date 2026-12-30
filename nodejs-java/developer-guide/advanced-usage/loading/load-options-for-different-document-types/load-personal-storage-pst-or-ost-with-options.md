---
id: load-personal-storage-pst-or-ost-with-options
url: conversion/nodejs-java/load-personal-storage-pst-or-ost-with-options
title: Load personal storage PST or OST with options
weight: 7
description: "Learn this article and check how to load and convert PST/OST documents with advanced options using GroupDocs.Conversion for Node.js via Java API."
keywords: Load PST, Load OST, Convert PST content, Convert OST content
productName: GroupDocs.Conversion for Node.js via Java
hideChildren: False
toc: True
---
[GroupDocs.Conversion for Node.js via Java](https://products.groupdocs.com/conversion/nodejs-java/) provides developers with the ability to load and process email storage files, such as PST (Personal Storage Table) or OST (Offline Storage Table), with advanced configuration options. This functionality supports custom handling of email data during the conversion process, enabling precise control over the input data. Using the [PersonalStorageLoadOptions](https://reference.groupdocs.com/conversion/nodejs-java/com.groupdocs.conversion.options.load/personalstorageloadoptions/) class for this you can set the following options:
| Option | Description |
|--------|-------------|
| [**isConvertOwned()**](https://reference.groupdocs.com/conversion/nodejs-java/com.groupdocs.conversion.options.load/personalstorageloadoptions/#isConvertOwned--) | Returns whether owned documents of the document container are converted. |
| [**isConvertOwner()**](https://reference.groupdocs.com/conversion/nodejs-java/com.groupdocs.conversion.options.load/personalstorageloadoptions/#isConvertOwner--) | Returns whether the document container itself is converted. |
| [**setDepth()**](https://reference.groupdocs.com/conversion/nodejs-java/com.groupdocs.conversion.options.load/personalstorageloadoptions/#getDepth--) | Controls how many levels in depth to perform the conversion. |
| [**setFolder()**](https://reference.groupdocs.com/conversion/nodejs-java/com.groupdocs.conversion.options.load/personalstorageloadoptions/#getFolder--) | A folder to be processed. Default is Inbox. |

### Get folders from personal storage

The following code snippet shows how to get folders within the personal storage document:

{{< tabs "personal-storage-get-folders">}}
{{< tab "JavaScript" >}}
```js
import { Converter } from '@groupdocs/groupdocs.conversion';

const converter = new Converter("sample.ost");
const ostInfo = converter.getDocumentInfo();

console.log(ostInfo.getRootFolderName());
const folders = ostInfo.getFolders();
for (let i = 0; i < folders.size(); i++) {
  console.log(folders.get(i));
}
```
{{< /tab >}}
{{< tab "sample.ost" >}}  
{{< tab-text >}}
`sample.ost` is sample file used in this example. Click [here](/conversion/nodejs-java/_sample_files/developer-guide/loading-documents/load-personal-storage-pst-or-ost-with-options/sample.ost) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< /tabs >}}


### Convert personal storage content

The following code snippet shows how to load a personal storage file from a selected folder and convert its content to PDF:

{{< tabs "personal-storage-convert-content-different-formats">}}
{{< tab "JavaScript" >}}
```js
import { Converter, PdfConvertOptions, PersonalStorageLoadOptions } from '@groupdocs/groupdocs.conversion';

const loadOptions = new PersonalStorageLoadOptions();
loadOptions.setFolder("Inbox");
loadOptions.setDepth(2);

const converter = new Converter("sample.ost", loadOptions);
converter.convert("converted.pdf", new PdfConvertOptions());
```
{{< /tab >}}
{{< tab "sample.ost" >}}  
{{< tab-text >}}
`sample.ost` is sample file used in this example. Click [here](/conversion/nodejs-java/_sample_files/developer-guide/loading-documents/load-personal-storage-pst-or-ost-with-options/sample.ost) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "converted.pdf" >}}  
{{< tab-text >}}
`converted.pdf` is the converted PDF document produced from the selected personal storage folder.
{{< /tab-text >}}
{{< /tab >}}
{{< /tabs >}}
