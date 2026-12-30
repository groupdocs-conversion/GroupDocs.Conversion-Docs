---
id: build-in-docker-alpine-linux
url: conversion/net/build-in-docker-alpine-linux
title: How to build in docker Alpine Linux
weight: 8
description: "This is a guide about build an web api which uses GroupDocs.Conversion for .NET in a docker container with Alpine Linux"
keywords: 
productName: GroupDocs.Conversion for .NET
hideChildren: False
---

## Build web API project with GroupDocs.Conversion in Docker

To build a web API that uses GroupDocs.Conversion for .NET in a Docker container with Alpine Linux, use this sample Docker file:

```docker
FROM mcr.microsoft.com/dotnet/aspnet:8.0-alpine AS base
WORKDIR /app
EXPOSE 8080

ENV DOTNET_SYSTEM_GLOBALIZATION_INVARIANT=false
RUN apk add --no-cache icu-libs fontconfig gcompat libstdc++ msttcorefonts-installer
RUN update-ms-fonts && fc-cache -f

FROM mcr.microsoft.com/dotnet/sdk:8.0-alpine AS build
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
ENV DOTNET_SYSTEM_GLOBALIZATION_INVARIANT=false
RUN apk add --no-cache icu-libs fontconfig gcompat libstdc++ msttcorefonts-installer
RUN update-ms-fonts && fc-cache -f
```

* `icu-libs` and `DOTNET_SYSTEM_GLOBALIZATION_INVARIANT=false` turn on the culture support that conversions need. The Alpine .NET images turn it off.
* `gcompat` and `libstdc++` are needed to convert presentations.
* `msttcorefonts-installer` and `update-ms-fonts` install the Microsoft fonts.

## Optional packages

* **XBRL and iXBRL to spreadsheet:** add the [System.Drawing.Common](https://www.nuget.org/packages/System.Drawing.Common/4.7.3) 4.7.3 package to your project and install `libgdiplus` in the image: `apk add --no-cache libgdiplus`. No other conversion needs them.
* **Audio and video:** GroupDocs.Conversion converts these formats through a connector that you implement. If your connector uses FFmpeg, install `ffmpeg` in the image. See [Convert video]({{< ref "conversion/net/developer-guide/basic-usage/convert/video.md" >}}).
