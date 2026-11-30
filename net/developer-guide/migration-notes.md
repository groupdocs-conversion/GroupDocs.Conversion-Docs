---
id: migration-notes
url: conversion/net/migration-notes
title: Migration Notes
weight: 5
description: "How to migrate from earlier versions of GroupDocs.Conversion for .NET"
keywords: 
productName: GroupDocs.Conversion for .NET
hideChildren: False
toc: True
---

## Migrating to v26.11 (load options delegate)

Version 26.11 changes when the load options delegate `Func<LoadContext, LoadOptions>` is called, so that a document that fails to load can be loaded again with other options, such as a password supplied only when it is needed. Code compiles unchanged, and results are unchanged unless your delegate returns different options when it is asked again:

| Before 26.11 | Since 26.11 | What to do |
|---|---|---|
| The delegate was called before format detection and again after it | It is called once per load attempt, after detection, and its first call already sees the detected `LoadContext.SourceFormat` | Nothing, unless your delegate counts its calls or relies on the first call seeing the format from the file name |
| A document that failed to load was reported and skipped, or failed the conversion | For a missing or wrong password, an unsupported format or damaged content, the delegate is called once more with `Attempt = 2`, `LoadFailure` and `FailedLoadOptions`; options that differ from the failed ones load the document again | Return `null` on the second call to keep the earlier outcome, or use it as shown in [Supply the password only when a document needs it]({{< ref "conversion/net/developer-guide/advanced-usage/loading/load-password-protected-document.md#supply-the-password-only-when-a-document-needs-it" >}}) |
| The delegate was not called for an archive entry that could not be extracted | It is called once for that entry with `Attempt = 2` and `SourceStream` set to `null` | Check `SourceStream` for `null` before reading it |
| `ConversionEvents.OnDocumentFailed` was raised when a document failed to load | It is raised once per document, for its final outcome only: never for a document that a second attempt loads | Nothing |
| An encrypted entry without a password or with a wrong one, or a damaged entry, stopped the conversion of a ZIP, RAR or 7z archive | The entry is reported to `OnDocumentFailed` and skipped, and the rest of the archive converts | Handle the entry in `OnDocumentFailed`, or supply its password on the second call |
| Two `WebLoadOptions` that differed only in `ConfigureHeaders` or `CredentialsProvider` were equal | They are no longer equal | Nothing, unless you compare load options |
| The `Depth` of load options returned for a container inside another container (an archive in an archive, an email attached to an email) was ignored | It limits the documents that container holds to its own level plus `Depth`, never deeper than the main document's `Depth`. A returned option's default `Depth` counts too, for example 3 for `CompressionLoadOptions` | Return `null` for contained containers to keep the main document's limit only, or set `Depth` on the options you return |

`Converter.GetDocumentInfo()` asks the delegate again when the main document fails to load, so the information of a protected document is returned when its password is supplied on the second call. `Converter.GetPossibleConversions()` and `Converter.IsDocumentPasswordProtected()` call the delegate once and never ask again.

## Migrating to v26.10 (external resources)

Version 26.10 tightens how documents load the resources they reference. Code compiles unchanged, but a conversion that relied on the earlier rules can produce different output or fail. With the default `SkipExternalResources = true`:

| Before 26.10 | Since 26.10 | What to do |
|---|---|---|
| Local files outside the document's folder loaded | They are skipped | Add their folder to `WhitelistedResources` as a `file:` prefix, such as `file:///C:/assets/`, or copy the files next to the document |
| UNC paths (`\\server\share`) loaded while `SkipExternalResources` was `false` | They never load, whatever the options | Copy the files to a local folder, or serve them over `https` and whitelist that prefix |
| `WhitelistedResources` entries matched as fragments of the URL, such as `jpg` or `example.com` | Each entry must be an absolute URI prefix; any other entry makes the load fail with `InvalidLoadOptionsException` | Rewrite the entries, see [Migrating whitelist entries from earlier versions]({{< ref "conversion/net/developer-guide/advanced-usage/loading/skip-external-resources.md#migrating-whitelist-entries-from-earlier-versions" >}}) |
| Scripts in HTML, MHTML and SVG documents ran | No script runs | Set `ExecuteScripts = true` on `WebLoadOptions` or `SvgLoadOptions` for documents you trust |
| SVG and SVGZ documents converted without load options used `PageDescriptionLanguageLoadOptions`, which has no resource control | They use `SvgLoadOptions`, which skips external resources | Pass `SvgLoadOptions` with a whitelist, or with `SkipExternalResources = false` |
| XBRL and iXBRL taxonomies loaded from any location | A taxonomy outside the document's folder makes the load fail with `InvalidLoadOptionsException` | Pass `FinanceLoadOptions` with `SkipExternalResources = false` |
| 3D material libraries, textures and buffers loaded from any location | They load only from the model's own folder, and never from a remote location | Add their folder to `ThreeDLoadOptions.WhitelistedResources` as a `file:` prefix |

The same rules now also apply where they did not before: images outside the document's folder are no longer embedded when HTML or e-mail is converted to a spreadsheet format, Markdown documents no longer fetch remote images, and XML converted through an XSL-FO stylesheet no longer loads external images.

For example, an XBRL filing that references a remote taxonomy converts again with:

```csharp
using (Converter converter = new Converter("filing.xbrl", (LoadContext loadContext) => new FinanceLoadOptions { SkipExternalResources = false }))
{
    converter.Convert("filing.xlsx", new SpreadsheetConvertOptions());
}
```

To allow resources by your own rules instead, set an `ExternalResourceHandler`. See [Skip loading of external resources]({{< ref "conversion/net/developer-guide/advanced-usage/loading/skip-external-resources.md" >}}).

## Migrating to v26.9 (removed obsolete members)

Version 26.9 removes the members that were marked obsolete in earlier versions. Code that still uses them no longer compiles; replace them as follows:

| Removed in 26.9 | Replacement |
|---|---|
| `IConverterListener` and `ConverterSettings.Listener` | `ConversionEvents.OnConversionStarted` / `OnConversionProgress` / `OnConversionCompleted` |
| `ConverterSettings.OnConversionFailed` | `ConversionEvents.OnDocumentFailed` |
| `ConverterSettings.OnConversionByPageFailed` | `ConversionEvents.OnPageFailed` |
| `ConverterSettings.OnCompressionCompleted` | `ConversionEvents.OnCompressionCompleted` |
| Fluent `.OnCompressionCompleted(...)` after `.Compress(...)` (`IConversionCompressResultCompleted`) | `FluentConverter.WithEvents(e => e.OnCompressionCompleted = ...)` |
| Fluent interfaces `IConversionHandlerSetup`, `IConversionHandlerFailed`, `IConversionHandlerCompleted` | `IConversionHandlersStage` |
| Fluent interfaces `IConversionByPageHandlerSetup`, `IConversionByPageHandlerFailed`, `IConversionByPageHandlerCompleted` | `IConversionByPageHandlersStage` |
| `CadConvertOptions.PageSize` / `PageWidth` / `PageHeight` | `CadConvertOptions.SizeSettings` (`PageSizeOptions`) |
| `EBookConvertOptions.PageSize` / `PageWidth` / `PageHeight` | `EBookConvertOptions.SizeSettings` (`PageSizeOptions`) |

`WithOptions(...)` in the fluent API now returns `IConversionHandlersStage` (or `IConversionByPageHandlersStage` for page-by-page conversion). Chained calls such as `.WithOptions(...).OnConversionCompleted(...).OnConversionFailed(...).Convert()` compile unchanged; only code that stores an intermediate result in a variable of one of the removed interface types needs the new type.

Page size is now set only through `SizeSettings`.

**Before** (26.8 and earlier):

```csharp
var options = new CadConvertOptions { PageWidth = 800, PageHeight = 600 };
```

**After**:

```csharp
var options = new CadConvertOptions
{
    SizeSettings = new PageSizeOptions { PageWidth = 800, PageHeight = 600 }
};
```

On .NET 6 and later, the exception classes in `GroupDocs.Conversion.Exceptions` no longer declare the legacy serialization constructor `(SerializationInfo, StreamingContext)` or override `GetObjectData`; on .NET Framework they are unchanged. This only affects code that derives from these exception types and calls the serialization constructor.

## Migrating to ConversionEvents (v26.6)

Version 26.6 introduces the [ConversionEvents]({{< ref "conversion/net/developer-guide/advanced-usage/conversion-events.md" >}}) aggregator — a single typed object that replaces three previously separate registration paths: the per-handler properties on `ConverterSettings`, the `IConverterListener` assigned to `ConverterSettings.Listener`, and the fluent chain methods placed after `WithOptions(...)` or `Compress(...)`. The obsolete surfaces are removed in version 26.9 — see [Migrating to v26.9](#migrating-to-v269-removed-obsolete-members).

Per-result events were renamed at the same time — the noun moved from "Conversion" to "Document" or "Page" so the pipeline-lifecycle group could reuse "Conversion":

| Old name | New name |
|---|---|
| `OnConversionCompleted` (per-document) | `OnDocumentConverted` |
| `OnConversionFailed` (per-document) | `OnDocumentFailed` |
| `OnConversionByPageCompleted` | `OnPageConverted` |
| `OnConversionByPageFailed` | `OnPageFailed` |
| `OnCompressionCompleted` | (unchanged) |

The `OnConversionCompleted` name is **reused** for the new lifecycle event (`Action`, no parameters, fires once at pipeline end). The old per-document variant is now `OnDocumentConverted`.

### Classic API

**Before** — handlers were set as individual properties on `ConverterSettings`:

```csharp
var settings = new ConverterSettings();
settings.OnConversionFailed       = (ctx, ex) => Log(ex);
settings.OnConversionByPageFailed = (ctx, ex) => Log(ex);

using (var converter = new Converter("sample.docx", () => settings))
{
    converter.Convert("converted.pdf", new PdfConvertOptions());
}
```

**After** — handlers are aggregated in `ConversionEvents` and passed as the third factory:

```csharp
var events = new ConversionEvents
{
    OnDocumentConverted = ctx       => Console.WriteLine($"Done: {ctx.SourceFileName}"),
    OnDocumentFailed    = (ctx, ex) => Log(ex),
    OnPageFailed        = (ctx, ex) => Log(ex),
};

using (var converter = new Converter(
    "sample.docx",
    () => new ConverterSettings(),
    () => events))
{
    converter.Convert("converted.pdf", new PdfConvertOptions());
}
```

Existing `Converter` constructor signatures are preserved — the `events:` factory is exposed as an additional overload, not added to the existing ones.

### Fluent API

**Before** — handlers were registered via late-stage chain methods placed after `ConvertTo(...).WithOptions(...)`:

```csharp
FluentConverter
    .Load("sample.docx")
    .ConvertTo("converted.pdf").WithOptions(new PdfConvertOptions())
    .OnConversionCompleted(ctx => Console.WriteLine($"Done: {ctx.SourceFileName}"))
    .OnConversionFailed((ctx, ex) => Log(ex))
    .Convert();
```

**After** — handlers are aggregated in a single `WithEvents(...)` entry-stage call placed before `Load(...)`:

```csharp
FluentConverter
    .WithEvents(e =>
    {
        e.OnDocumentConverted = ctx       => Console.WriteLine($"Done: {ctx.SourceFileName}");
        e.OnDocumentFailed    = (ctx, ex) => Log(ex);
    })
    .Load("sample.docx")
    .ConvertTo("converted.pdf").WithOptions(new PdfConvertOptions())
    .Convert();
```

### Fluent API — compression result-delivery

**Before** — the compressed archive stream was handled via `.OnCompressionCompleted(...)` placed after `.Compress(...)`:

```csharp
FluentConverter
    .Load("documents.rar")
    .ConvertTo((SaveContext _) => new MemoryStream()).WithOptions(new PdfConvertOptions())
    .Compress(new CompressionConvertOptions { Format = CompressionFileType.Zip })
    .OnCompressionCompleted(stream => HandleArchive(stream))
    .Convert();
```

**After** — the handler is registered at the entry stage via `WithEvents(...)`:

```csharp
FluentConverter
    .WithEvents(e => e.OnCompressionCompleted = stream => HandleArchive(stream))
    .Load("documents.rar")
    .ConvertTo((SaveContext _) => new MemoryStream()).WithOptions(new PdfConvertOptions())
    .Compress(new CompressionConvertOptions { Format = CompressionFileType.Zip })
    .Convert();
```

The chain method was obsolete from v26.6 and is removed in v26.9, together with the `IConversionCompressResultCompleted` interface that declared it.

### Pipeline lifecycle — replacing IConverterListener

**Before** (26.8 and earlier) — implement `IConverterListener` and assign the instance to `ConverterSettings.Listener`:

```csharp
public class MyListener : IConverterListener
{
    public void Started()              => Console.WriteLine("Conversion started");
    public void Progress(byte percent) => Console.WriteLine($"Progress: {percent}%");
    public void Completed()            => Console.WriteLine("Conversion finished");
}

var settings = new ConverterSettings { Listener = new MyListener() };
using (var converter = new Converter("sample.docx", () => settings))
{
    converter.Convert("converted.pdf", new PdfConvertOptions());
}
```

**After** — register lifecycle handlers directly on `ConversionEvents`:

```csharp
var events = new ConversionEvents
{
    OnConversionStarted   = ()      => Console.WriteLine("Conversion started"),
    OnConversionProgress  = percent => Console.WriteLine($"Progress: {percent}%"),
    OnConversionCompleted = ()      => Console.WriteLine("Conversion finished"),
};

using (var converter = new Converter(
    "sample.docx",
    () => new ConverterSettings(),
    () => events))
{
    converter.Convert("converted.pdf", new PdfConvertOptions());
}
```

`ConverterSettings.Listener` and the `IConverterListener` interface were obsolete from v26.6 and are removed in v26.9.

### Per-call vs global precedence

Handlers registered through `ConversionEvents` are **global** and fire on every `Convert(...)` call. The `Convert(...)` overloads that accept an `Action<ConvertedContext>` register a **per-call** handler that wins over the global `OnDocumentConverted` for that single call only — the precedence rule is `(perCall ?? global)?.Invoke(...)`. Between consecutive runs on the same converter, only the per-call slot is reset; the global events bag is preserved.

See [Conversion events]({{< ref "conversion/net/developer-guide/advanced-usage/conversion-events.md" >}}) for the full reference.
