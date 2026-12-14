---
id: licensing-and-subscription
url: conversion/net/licensing-and-subscription
title: Licensing
weight: 6
description: free conversion API version is available to evaluate the API which will be similar to licensed version but with few limitations, including a limit of 10 conversions per process.
keywords: free conversion, license, conversion, API, evaluation limit, conversions per process, EvaluationLimitReachedException, trial page limit, evaluation watermark
productName: GroupDocs.Conversion for .NET
hideChildren: False
toc: True
---

Sometimes, to study the system better, you want to dive into the code as fast as possible. To make this easier, GroupDocs.Conversion offers a Free Trial and a 30-day Temporary License for evaluation and provides different purchase plans.

{{< alert style="info" >}}
Note that there are a number of general policies and practices that guide you on how to evaluate, properly license, and purchase our products. You can find them in the ["Purchase Policies and FAQ"](https://purchase.groupdocs.com/policies) section.
{{< /alert >}}

## Free Trial or Temporary License

You can try GroupDocs.Conversion without buying a license.

### Free Trial

The evaluation version is the same as the purchased one – the evaluation version simply becomes licensed when you set the license. You can set the license in a number of ways that are described in the next sections of this article.

GroupDocs.Conversion runs in evaluation mode until a valid license is applied: when no license is set, or when the license is invalid or expired. A [metered license](#set-metered-license) counts as a valid license.

In evaluation mode, every conversion works, with these limitations:

* At most 3 pages are converted from each document, and you choose which ones — see [Page limit](#page-limit).
* The converted document carries an evaluation mark — see [Evaluation mark](#evaluation-mark).
* For some formats, the trial output is shorter than 3 pages — see [Formats with shorter trial output](#formats-with-shorter-trial-output).
* At most 10 conversions are allowed per process — see [Conversion limit per process](#conversion-limit-per-process).

{{< alert style="info" >}}
To check the full output for your own documents, with every page and no evaluation mark, request a free 30-day [temporary license](https://purchase.groupdocs.com/temporary-license).
{{< /alert >}}

### Page limit

A trial conversion gives up to 3 pages of each document. The page selection options work the same as with a license, so you can convert any 3 pages of a document, not only the first ones. The following examples show what a trial conversion gives for each way of selecting pages.

#### Select a range of pages

When you set a range with [PageNumber](https://reference.groupdocs.com/conversion/net/groupdocs.conversion.options.convert/commonconvertoptions-1/pagenumber/) and [PagesCount](https://reference.groupdocs.com/conversion/net/groupdocs.conversion.options.convert/commonconvertoptions-1/pagescount/), you get the first 3 pages of the range. The following example asks for pages 5 to 14 and gives pages 5, 6 and 7:

```csharp
using (Converter converter = new Converter("sample.pdf"))
{
    PdfConvertOptions options = new PdfConvertOptions
    {
        PageNumber = 5,
        PagesCount = 10
    };
    converter.Convert("converted.pdf", options);
}
```

#### Select a list of pages

When you list pages with [Pages](https://reference.groupdocs.com/conversion/net/groupdocs.conversion.options.convert/commonconvertoptions-1/pages/), you get the first 3 pages of the list. The following example asks for pages 7, 2, 9 and 4 and gives pages 7, 2 and 9:

```csharp
using (Converter converter = new Converter("sample.pdf"))
{
    PdfConvertOptions options = new PdfConvertOptions
    {
        Pages = new List<int> { 7, 2, 9, 4 }
    };
    converter.Convert("converted.pdf", options);
}
```

#### Convert without a selection

When you don't select pages, you get the first 3 pages of the document:

```csharp
using (Converter converter = new Converter("sample.pdf"))
{
    PdfConvertOptions options = new PdfConvertOptions();
    converter.Convert("converted.pdf", options);
}
```

#### Good to know

* **Page order.** When the pages are saved as one document, they are in the same order as in the source. For example, `Pages = new List<int> { 3, 1 }` gives a document with page 1, then page 3. When you [convert page by page]({{< ref "conversion/net/developer-guide/basic-usage/context-objects-complete-guide.md" >}}), each page is passed to you in the order you listed it.
* **Pages that don't exist.** A request for a page that the document does not have fails with `InvalidConvertOptionsException`: "Page N was requested but the document has M pages." This works the same with a license. In evaluation mode, only the 3 pages that are converted are checked, so `Pages = new List<int> { 1, 2, 3, 99 }` gives pages 1, 2 and 3.
* **Each document separately.** The limit applies to every converted document on its own. An email and each of its attachments are separate documents, so you get up to 3 pages of the message and up to 3 pages of each attachment. The same goes for the files in an archive and the messages in a mailbox.
* **What counts as a page.** A page is a slide for presentations, a frame for multi-frame images such as TIFF, and a layout for CAD drawings. For spreadsheets, it is a printed page when you convert to PDF or a Word format, and a sheet when you convert to a spreadsheet or an image format. Page selection in a spreadsheet counts sheets.

For more about page selection, see [Convert specific pages]({{< ref "conversion/net/developer-guide/advanced-usage/converting/common-conversion-options/convert-specific-pages.md" >}}) and [Convert N consecutive pages]({{< ref "conversion/net/developer-guide/advanced-usage/converting/common-conversion-options/convert-n-consecutive-pages.md" >}}).

### Evaluation mark

The pages of a trial conversion carry an evaluation mark, such as a "Created with evaluation version of GroupDocs.Conversion" line, a text banner or an image stamp. Its look depends on the format. An email gets a notice in its body, and a spreadsheet converted to XLSX gets an extra "Evaluation Warning" sheet.

A license removes the evaluation mark. To check a document without it, use a [temporary license](https://purchase.groupdocs.com/temporary-license).

### Formats with shorter trial output

For some formats, a trial conversion gives less than 3 pages:

* **Word processing documents and Markdown.** In evaluation mode, part of the document's content is left out, and a line saying that the document was truncated is added. A trial conversion can therefore give fewer pages, and pages further in the document may not be available to select.
* **Project management documents**, such as MPP, give up to 2 pages. A request for a later page fails.
* **Web pages**, such as HTML, converted to a Word format give 1 page.
* **PSD images and 3D models** give 1 page.
* **GIS documents** give 1 page with the map. A request for page 2 or later fails.
* **Archives.** A converted archive holds up to 10 files.

These limits apply only in evaluation mode. With a license, the whole document is converted.

### Conversion limit per process

Without a license, GroupDocs.Conversion allows **10 conversions** and then refuses further ones until a license is applied. This limit is in addition to the evaluation limitations listed above; it does not replace them.

The allowance belongs to the loaded library instance, so restarting the application starts a fresh allowance. The 11th conversion throws `GroupDocs.Conversion.Exceptions.EvaluationLimitReachedException` (derived from `GroupDocsConversionException`) with the following message:

<blockquote class="gdoc-hint caution">
  <div class="gdoc-hint__text">You are using GroupDocs.Conversion in evaluation mode: the limit of 10 documents converted per process has been reached. Get a free 30-day temporary license to remove all evaluation limits: <a href="https://purchase.groupdocs.com/temporary-license/">https://purchase.groupdocs.com/temporary-license/</a></div>
</blockquote>

#### What counts as one conversion

Every `Converter.Convert(...)` call counts as exactly one, whichever overload is used — file or stream target, fixed options or an options provider, document-level or page-level callbacks, and the fluent API. The LowCode converters count the same way, since they run the same pipeline. A call counts when it starts, so a conversion that fails — for example because of invalid convert options — still uses one of the 10.

A source that produces many output documents — an archive, a document saved page by page, an email with attachments — still counts as **one**. The limit applies to conversion calls, not to produced files.

#### What does not count

* `Converter.GetDocumentInfo()`
* `Converter.IsDocumentPasswordProtected()`

Inspecting a document is not converting it, so these methods can be called freely in evaluation mode.

#### Handling the limit

```csharp
using GroupDocs.Conversion;
using GroupDocs.Conversion.Exceptions;
using GroupDocs.Conversion.Options.Convert;

try
{
    using (Converter converter = new Converter("sample.docx"))
    {
        converter.Convert("converted.pdf", new PdfConvertOptions());
    }
}
catch (EvaluationLimitReachedException ex)
{
    // The evaluation allowance for this process is used up.
    // Apply a license to continue converting.
    Console.WriteLine(ex.Message);
}
```

#### Removing the limit

Apply a license before converting — a [license file](#set-license-from-file), a [license stream](#set-license-from-stream), or a [metered license](#set-metered-license). Any of these switches the limit off for the rest of the process. Once a valid license is applied, conversions are neither counted nor capped, and conversions already performed in evaluation mode do not count against the licensed run.

{{< alert style="warning" >}}
A license that is missing, expired, corrupt, or issued for a different product does **not** lift the limit — the evaluation allowance keeps counting.
{{< /alert >}}

### Temporary License

If you wish to test GroupDocs.Conversion without the limitations of the trial version, you can also request a 30-day Temporary License. For more details, see the ["Get a Temporary License"](https://purchase.groupdocs.com/temporary-license) page.

## How to set up a license

{{< alert style="info" >}}

You can find pricing information on the ["Pricing Information"](https://purchase.groupdocs.com/pricing/conversion/net) page.

{{< /alert >}}

After the license is obtained you need to set up the license. This section describes options of how this can be done and also comments on some common questions.

The license should be set:

- Only once per application domain,
- and before using any other GroupDocs.Conversion classes.

{{< alert style="info" >}}

The license can be set multiple times per app domain but we recommend doing it once since all calls to the `SetLicense` method except for the first one will just waste processor time.

{{< /alert >}}


### Set License from File

The following code sets a license from a file.

```csharp
string licensePath = "path to the .lic file";
License license = new License();
license.SetLicense(licensePath);
```

### Set License from Stream

The following example shows how to set a license from a stream.

```csharp
string licensePath = "path to the .lic file";
using (FileStream fileStream = File.OpenRead(licensePath))
{
    License license = new License();
    license.SetLicense(fileStream);
}
```
<!--
{{< alert style="info" >}}Calling [License](https://reference.groupdocs.com/conversion/net/groupdocs.conversion/license).[SetLicense](https://reference.groupdocs.com/conversion/net/groupdocs.conversion/license/setlicense/) multiple times is not harmful but simply wastes processor time. If you are developing a Windows Forms or console application, call License.SetLicense in your startup code, before using GroupDocs.conversion classes.  
When developing an ASP.NET application, you can call License.SetLicense from the Global.asax.cs (Global.asax.vb) file in the Application\_Start protected method. It is called once when the application starts.  
Do not call [License](https://reference.groupdocs.com/conversion/net/groupdocs.conversion/license).[SetLicense](https://reference.groupdocs.com/conversion/net/groupdocs.conversion/license/setlicense/) from within Page\_Load methods since it means the license will be loaded every time a web page is loaded.
{{< /alert >}}
-->

### Set Metered License

You can also set [Metered](https://reference.groupdocs.com/conversion/net/groupdocs.conversion/metered) license as an alternative to the license file. It is a new licensing mechanism that will be used along with the existing licensing method. It is useful for customers who want to be billed based on the usage of the API features. For more details, please refer to [Metered Licensing FAQ](https://purchase.groupdocs.com/faqs/licensing/metered) section.

Following is the sample code demonstrating how to use `Metered` licensing.
<!--
Here are the simple steps to use the `Metered` class.

1. Create an instance of [Metered](https://reference.groupdocs.com/conversion/net/groupdocs.conversion/metered) class.
2. Pass public & private keys to [SetMeteredKey](https://reference.groupdocs.com/conversion/net/groupdocs.conversion/metered/setmeteredkey/) method.
3. Do processing (perform task).
4. call method [GetConsumptionQuantity](https://reference.groupdocs.com/conversion/net/groupdocs.conversion/metered/getconsumptionquantity) of the `Metered` class.
5. It will return the amount/quantity of API requests that you have consumed so far.
6. call method [GetConsumptionCredit](https://reference.groupdocs.com/conversion/net/groupdocs.conversion/metered/getconsumptioncredit) of the [Metered](https://reference.groupdocs.com/conversion/net/groupdocs.conversion/metered) class.
7. It will return the credit that you have consumed so far.

Following is the sample code demonstrating how to use [Metered](https://reference.groupdocs.com/conversion/net/groupdocs.conversion/metered) class.
-->

```csharp
string publicKey = ""; // Your public license key
string privateKey = ""; // Your private license key

Metered metered = new Metered();
metered.SetMeteredKey(publicKey, privateKey);

// Get amount (MB) consumed
decimal amountConsumed = GroupDocs.Conversion.Metered.GetConsumptionQuantity();
Console.WriteLine("Amount (MB) consumed: " + amountConsumed);

// Get count of credits consumed
decimal creditsConsumed = GroupDocs.Conversion.Metered.GetConsumptionCredit();
Console.WriteLine("Credits consumed: " + creditsConsumed);
```
