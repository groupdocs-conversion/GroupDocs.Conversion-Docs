---
id: installation-linux
url: conversion/net/installation-linux
title: Install GroupDocs.Conversion for .NET on Linux
linkTitle: Linux Installation
weight: 5
description: "Step-by-step guide to install and run GroupDocs.Conversion for .NET on Linux"
keywords:
productName: GroupDocs.Conversion for .NET
hideChildren: False
toc: True
---

This article explains how to install and run **GroupDocs.Conversion for .NET** on a Linux-based system using .NET 6+. It also includes instructions for installing native dependencies that might be required when running in a headless environment.

## Prerequisites

Ensure the following tools and packages are installed:

- .NET 6.0 SDK or later: [Install .NET on Linux](https://learn.microsoft.com/en-us/dotnet/core/install/linux)
- A Linux distribution such as Ubuntu, Debian, CentOS/RHEL, or Alpine
- `fontconfig` and TrueType fonts

## Installing Dependencies

### Ubuntu / Debian

Ensure the multiverse repository is enabled:

```bash
sudo add-apt-repository multiverse
sudo apt update
```

Install the required packages:

```bash
sudo apt install -y fontconfig ttf-mscorefonts-installer
```

> `ttf-mscorefonts-installer` downloads Microsoft fonts and asks you to accept their license agreement. It is in the `multiverse` repository on Ubuntu and in `contrib` on Debian, where you add `contrib` to the components of your APT sources instead of running `add-apt-repository multiverse`.

In a container or a script, accept the license agreement before the installation:

```bash
echo "ttf-mscorefonts-installer msttcorefonts/accepted-mscorefonts-eula select true" | sudo debconf-set-selections
```

### CentOS / RHEL

Enable EPEL repository and install required packages:

```bash
sudo yum install -y epel-release
sudo yum install -y fontconfig cabextract
```

To install Microsoft TrueType fonts:

```bash
wget https://downloads.sourceforge.net/project/mscorefonts2/rpms/msttcore-fonts-installer-2.6-1.noarch.rpm
sudo yum install -y msttcore-fonts-installer-2.6-1.noarch.rpm
```

> Note: This method uses a third-party RPM for Microsoft fonts. You may need `--nogpgcheck` depending on your system configuration.

### Alpine Linux

Install the dependencies and the Microsoft fonts using `apk`:

```bash
apk add --no-cache icu-libs fontconfig gcompat libstdc++ msttcorefonts-installer
update-ms-fonts && fc-cache -f
export DOTNET_SYSTEM_GLOBALIZATION_INVARIANT=false
```

> `icu-libs` and the environment variable turn on the culture support that conversions need; the Alpine .NET images turn it off. `gcompat` and `libstdc++` are needed to convert presentations.

### XBRL and iXBRL to spreadsheet

Only the conversion of XBRL and iXBRL documents to spreadsheet formats needs `libgdiplus`. Install it with the package manager of your distribution, for example `sudo apt install -y libgdiplus`, and add the [System.Drawing.Common](https://www.nuget.org/packages/System.Drawing.Common/4.7.3) 4.7.3 package to your project.

## Install GroupDocs.Conversion using .NET CLI

In your project directory:

```bash
dotnet add package GroupDocs.Conversion
dotnet restore
```

## Run Your Project

Build and run your project:

```bash
dotnet run
```

## Troubleshooting

- If a presentation fails to convert because `libaspose.slides.drawing.capi` cannot be loaded, install `fontconfig`; on Alpine, install `gcompat` and `libstdc++` too.
- If an XBRL or iXBRL document fails to convert because `System.Drawing.Common` or `libgdiplus` is missing, see [XBRL and iXBRL to spreadsheet](#xbrl-and-ixbrl-to-spreadsheet).
- If a conversion fails with `Cannot find any fonts installed on the system`, or fonts are rendered incorrectly, verify fonts are present and accessible.

---

For Docker-specific environments, see:

- [Build in Docker](https://docs.groupdocs.com/conversion/net/build-in-docker/)
- [Build in Docker - Alpine Linux](https://docs.groupdocs.com/conversion/net/build-in-docker-alpine-linux/)
