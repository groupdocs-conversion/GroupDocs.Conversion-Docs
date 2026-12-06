---
id: load-password-protected-document
url: conversion/net/load-password-protected-document
title: Load password-protected document
weight: 4
description: "Learn this article and check how to load and convert password-protected documents using GroupDocs.Conversion for .NET API."
keywords: Load and convert password-protected document, convert protected document, Load and convert document with password, convert document with password
productName: GroupDocs.Conversion for .NET
hideChildren: False
---
[**GroupDocs.Conversion**](https://products.groupdocs.com/conversion/net) supports the conversion of documents that are protected with a password.

To load and convert a password-protected document, follow these steps:

1.   Define a Func<[LoadOptions](https://reference.groupdocs.com/conversion/net/groupdocs.conversion.options.load/loadoptions)\> delegate, which should return an instance of document-specific load options with the password specified.
2.   Create an instance of the [Converter](https://reference.groupdocs.com/conversion/net/groupdocs.conversion/converter) class and pass the source document path and the load options delegate as the constructor parameters.
3.   Instantiate the appropriate [ConvertOptions](https://reference.groupdocs.com/conversion/net/groupdocs.conversion.options.convert/convertoptions) class e.g. (**[PdfConvertOptions](https://reference.groupdocs.com/conversion/net/groupdocs.conversion.options.convert/pdfconvertoptions)**, **[WordProcessingConvertOptions](https://reference.groupdocs.com/conversion/net/groupdocs.conversion.options.convert/wordprocessingconvertoptions)**, **[SpreadsheetConvertOptions](https://reference.groupdocs.com/conversion/net/groupdocs.conversion.options.convert/spreadsheetconvertoptions)**, etc.)
4.   Call the [Convert](https://reference.groupdocs.com/conversion/net/groupdocs.conversion/converter/convert/#convert_3) method of the [Converter](https://reference.groupdocs.com/conversion/net/groupdocs.conversion/converter) class instance and pass the filename for the converted document and the instance of the [ConvertOptions](https://reference.groupdocs.com/conversion/net/groupdocs.conversion.options.convert/convertoptions) from the previous step.

The following code snippet shows how to convert password protected document:

```csharp
Func<LoadContext, LoadOptions> getLoadOptions = loadContext => new WordProcessingLoadOptions
{
    Password = "12345"
};
using (Converter converter = new Converter("sample_with_password.docx", getLoadOptions))
{
    PdfConvertOptions options = new PdfConvertOptions();
    converter.Convert("converted.pdf", options);
}
```

You can also use [fluent syntax]({{< ref "conversion/net/developer-guide/basic-usage/fluent-syntax.md" >}}):

```csharp
FluentConverter
    .Load("sample_with_password.docx").WithOptions((LoadContext loadContext) => new WordProcessingLoadOptions
    {
        Password = "12345"
    })
    .ConvertTo("converted.pdf")
    .Convert();
```

## Supply the password only when a document needs it

Since version 26.11 you do not need to know beforehand which document is protected. The load options delegate is called once for each load attempt. When a document fails to load because it needs a password, or the password was wrong, the delegate is called once more for that document:

* [LoadContext.Attempt](https://reference.groupdocs.com/conversion/net/groupdocs.conversion/loadcontext/attempt/) is `2`;
* [LoadContext.LoadFailure](https://reference.groupdocs.com/conversion/net/groupdocs.conversion/loadcontext/loadfailure/) holds the failure, for example `PasswordRequiredException` or `IncorrectPasswordException`;
* [LoadContext.FailedLoadOptions](https://reference.groupdocs.com/conversion/net/groupdocs.conversion/loadcontext/failedloadoptions/) holds a copy of the load options that failed.

When the failed options implement [IPasswordLoadOptions](https://reference.groupdocs.com/conversion/net/groupdocs.conversion.options.load/ipasswordloadoptions/), set the password on them and return them: the document is loaded again with that password. Return `null` to keep the failure. `CompressionLoadOptions`, `NoteLoadOptions`, `PdfLoadOptions`, `PresentationLoadOptions`, `SpreadsheetLoadOptions` and `WordProcessingLoadOptions` implement the interface.

```csharp
Func<LoadContext, LoadOptions> getLoadOptions = loadContext =>
{
    IPasswordLoadOptions failedOptions = loadContext.FailedLoadOptions as IPasswordLoadOptions;
    if (loadContext.Attempt < 2 || failedOptions == null)
    {
        return null;
    }

    failedOptions.Password = AskForPassword(loadContext.SourceFileName);
    return (LoadOptions)failedOptions;
};
using (Converter converter = new Converter("sample_with_password.docx", getLoadOptions))
{
    PdfConvertOptions options = new PdfConvertOptions();
    converter.Convert("converted.pdf", options);
}
```

`AskForPassword` stands for your own code, for example a prompt that asks the user for the password of that file.

The same delegate is called for every document inside an email, a mailbox or an archive, so a protected attachment or a protected file inside a ZIP, RAR or 7z archive can be opened the same way. For an archive entry that could not be extracted, `FailedLoadOptions` holds a copy of the archive's `CompressionLoadOptions`, and the password you return applies to that entry only.

Each document is asked again at most once. If the second attempt also fails, or the delegate returns `null` or the same options, the document gets the same outcome as without the second attempt: a contained document is reported to `ConversionEvents.OnDocumentFailed` and skipped or passed through as before, and a failing main document fails the conversion.
