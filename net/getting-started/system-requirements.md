---
id: system-requirements
url: conversion/net/system-requirements
title: System requirements
weight: 3
description: GroupDocs.Conversion for .NET can be used on any operating system where the .NET framework is installed
keywords: GroupDocs.Conversion for .NET, Conversion
productName: GroupDocs.Conversion for .NET
hideChildren: False
toc: True
---
{{< alert style="info" >}}

GroupDocs.Conversion for .NET does not require any external software to be installed such as Microsoft Word, Microsoft Excel or Microsoft PowerPoint. To install GroupDocs.Conversion for .NET just follow one of the ways as described in the [Installation]({{< ref "conversion/net/getting-started/installation.md" >}}) section.

{{< /alert >}}

## Supported Operating Systems


GroupDocs.Conversion for .NET can be used on any operating system where the .NET framework is installed including, but not limited to:

### Windows

*   Microsoft Windows Server 2012 R2 and later
*   Microsoft Windows 7 SP1 and later (x64, x86)
*   Microsoft Windows 10 (x64, x86, Arm64)
*   Microsoft Windows 11 (x64, Arm64)

On Windows Arm64, target a `-windows` framework, such as `net8.0-windows`, so that NuGet restores the runtime package built for it.

### Linux

*   Ubuntu 18.04 and later
*   Debian 10 and later
*   CentOS 7 and later
*   Fedora 33 and later
*   Alpine 3.13 and later

Linux needs `fontconfig` and the fonts your documents use. See [Linux installation]({{< ref "conversion/net/getting-started/installation-linux.md" >}}). On Linux Arm64, converting presentations requires glibc 2.38 or later, such as Ubuntu 24.04; Debian 12 has an older version. On Alpine, converting presentations also requires the `gcompat` and `libstdc++` packages.

### macOS

*   macOS 12 (Monterey) and later (x64, Arm64)



## Supported Frameworks

GroupDocs.Conversion for .NET supports .NET frameworks as follows:

*   .NET Framework 4.6.2 and later (a separate .NET Framework 4.8 build is included since version 26.11)
*   .NET 6.0 and later

{{< alert style="warning" >}}
Microsoft ends support for .NET Framework 4.6.2 on January 12, 2027. After that date the .NET Framework 4.6.2 build is shipped as deprecated for a few more months and then removed, and .NET Framework 4.8 becomes the minimum supported .NET Framework version. Projects that target .NET Framework 4.6.2 to 4.7.2 keep working with the 4.6.2 build until then; we recommend moving them to .NET Framework 4.8.
{{< /alert >}}


## Development Environments

GroupDocs.Conversion for .NET can be used to develop applications in any development environment that targets the .NET platform, but the following environments are explicitly supported:

*   Microsoft Visual Studio 2017 and later
*   JetBrains Rider
*   Visual Studio Code with C# extension

