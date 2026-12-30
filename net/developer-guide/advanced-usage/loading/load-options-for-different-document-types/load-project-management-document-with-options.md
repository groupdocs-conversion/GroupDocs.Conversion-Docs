---
id: load-project-management-document-with-options
url: conversion/net/load-project-management-document-with-options
title: Load project management document with options
weight: 24
description: "Learn how to set the date range and the timescale of the Gantt chart when converting Microsoft Project and Primavera files (MPP, MPT, MPX, XER) using GroupDocs.Conversion for .NET API."
keywords: Load project file, Convert MPP to PDF, Gantt chart date range, Gantt chart timescale, ProjectManagementLoadOptions
productName: GroupDocs.Conversion for .NET
hideChildren: False
toc: True
---
[**GroupDocs.Conversion**](https://products.groupdocs.com/conversion/net) provides [ProjectManagementLoadOptions](https://reference.groupdocs.com/conversion/net/groupdocs.conversion.options.load/projectmanagementloadoptions/) to control how the Gantt chart of a project file (MPP, MPT, MPX or XER) is drawn. The class is available since version 26.12. The following options can be set:

| Option | Description |
|--------|-------------|
|**[Format](https://reference.groupdocs.com/conversion/net/groupdocs.conversion.options.load/projectmanagementloadoptions/format/)** | The document type is auto-detected during loading, but you can explicitly specify the source format. Available options are: *Mpp, Mpt, Mpx, Xer* |
|**[StartDate](https://reference.groupdocs.com/conversion/net/groupdocs.conversion.options.load/projectmanagementloadoptions/startdate/)** | The date the timeline starts at. Default is `null`: the timeline starts at the earliest task start, or at the project's start date when no task has dates. |
|**[EndDate](https://reference.groupdocs.com/conversion/net/groupdocs.conversion.options.load/projectmanagementloadoptions/enddate/)** | The date the timeline ends at. Default is `null`: the timeline ends at the latest task finish, or at the project's finish date when no task has dates. |
|**[Timescale](https://reference.groupdocs.com/conversion/net/groupdocs.conversion.options.load/projectmanagementloadoptions/timescale/)** | The timescale the chart is drawn in, one of the [ProjectManagementTimescale](https://reference.groupdocs.com/conversion/net/groupdocs.conversion.options.load/projectmanagementtimescale/) values: *DefinedInView* (default, the timescale of the project's default view), *Days*, *ThirdsOfMonths* or *Months*. |

The dates and the timescale apply when the project is converted to a format that shows the chart: PDF, an image, SVG, HTML, and the formats built from the project's PDF. Conversions to a spreadsheet or to another project format ignore them.

## Set the date range

The following code snippet shows how to draw the chart for the first quarter of 2026 only:

```csharp
Func<LoadContext, LoadOptions> getLoadOptions = loadContext => new ProjectManagementLoadOptions
{
    StartDate = new DateTime(2026, 1, 1),
    EndDate = new DateTime(2026, 3, 31)
};
using (Converter converter = new Converter("sample.mpp", getLoadOptions))
{
    PdfConvertOptions options = new PdfConvertOptions();
    converter.Convert("converted.pdf", options);
}
```

You can set only one of the dates; the other keeps its default. A longer range takes more pages. A range that holds no task is drawn as given, with an empty timeline.

## Set the timescale

A long project takes many pages when every day has its own column. The following code snippet shows how to draw one column per month, so that the project fits on fewer pages:

```csharp
Func<LoadContext, LoadOptions> getLoadOptions = loadContext => new ProjectManagementLoadOptions
{
    Timescale = ProjectManagementTimescale.Months
};
using (Converter converter = new Converter("sample.mpp", getLoadOptions))
{
    PdfConvertOptions options = new PdfConvertOptions();
    converter.Convert("converted.pdf", options);
}
```

## Date range errors

The conversion fails with `InvalidLoadOptionsException` when:

* a date is not between 1984-01-01 and 2149-12-31, the dates Microsoft Project supports;
* the start is later than the end;
* only one date is set and the project carries no date for the other.

Before the conversion fails, the load options delegate is called once more for that project, with the exception in `LoadContext.LoadFailure`. Return options with a usable range to convert the project. See [Context objects]({{< ref "conversion/net/developer-guide/basic-usage/context-objects-complete-guide.md" >}}) for the members of `LoadContext`.
