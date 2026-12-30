---
id: build-in-docker
url: conversion/net/build-in-docker
title: How to build in docker
weight: 7
description: "This is a guide about build an web api which uses GroupDocs.Conversion for .NET in a docker container"
keywords: 
productName: GroupDocs.Conversion for .NET
hideChildren: False
---

## Build web API project with GroupDocs.Conversion in Docker

To build a web API that uses GroupDocs.Conversion for .NET in a Docker container, use this sample Docker file:

```docker
FROM mcr.microsoft.com/dotnet/aspnet:8.0 AS base
WORKDIR /app
EXPOSE 8080

RUN echo "ttf-mscorefonts-installer msttcorefonts/accepted-mscorefonts-eula select true" | debconf-set-selections
RUN sed -i "s/Components: main/Components: main contrib/" /etc/apt/sources.list.d/debian.sources
RUN apt-get update && apt-get install -y fontconfig ttf-mscorefonts-installer && fc-cache -f

FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src
COPY ["YourApi/YourApi.csproj", "YourApi/"]
RUN dotnet restore "YourApi/YourApi.csproj"
COPY . .
WORKDIR "/src/YourApi"
RUN dotnet publish "YourApi.csproj" -c Release -o /app/publish

FROM base AS final
WORKDIR /app
COPY --from=build /app/publish .
ENTRYPOINT ["dotnet", "YourApi.dll"]
```

The process is the same as building a regular web API project in Docker. The main difference is the installation of the packages that GroupDocs.Conversion for .NET needs in a container:

```docker
RUN echo "ttf-mscorefonts-installer msttcorefonts/accepted-mscorefonts-eula select true" | debconf-set-selections
RUN sed -i "s/Components: main/Components: main contrib/" /etc/apt/sources.list.d/debian.sources
RUN apt-get update && apt-get install -y fontconfig ttf-mscorefonts-installer && fc-cache -f
```

* The first line accepts the license agreement of the Microsoft fonts, which cannot be done interactively during the build.
* The second line enables the Debian `contrib` repository, which holds `ttf-mscorefonts-installer`. The .NET 10 images are based on Ubuntu, where the package is available without this line: remove it when you use them.

## Optional packages

* **XBRL and iXBRL to spreadsheet:** add the [System.Drawing.Common](https://www.nuget.org/packages/System.Drawing.Common/4.7.3) 4.7.3 package to your project and install `libgdiplus` in the image: `apt-get install -y libgdiplus`. No other conversion needs them.
* **Audio and video:** GroupDocs.Conversion converts these formats through a connector that you implement. If your connector uses FFmpeg, install `ffmpeg` in the image. See [Convert video]({{< ref "conversion/net/developer-guide/basic-usage/convert/video.md" >}}).
