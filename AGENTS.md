# GroupDocs.Conversion Docs - AGENTS.md

> Instructions for AI agents working with **GroupDocs.Conversion** documentation in this repository.

GroupDocs.Conversion converts documents between PDF, Word, Excel, PowerPoint, OpenDocument, email, CAD, archive, image and related formats. Format lists differ between platforms, so do not quote one platform's list or count for another.

## Platforms in this docs tree

| Platform slug | Docs hub | Formats table |
|---|---|---|
| `net` | [net/_index.md](net/_index.md) | [net/getting-started/supported-document-formats.md](net/getting-started/supported-document-formats.md) |
| `java` | [java/_index.md](java/_index.md) | [java/getting-started/supported-document-formats.md](java/getting-started/supported-document-formats.md) |
| `nodejs-java` | [nodejs-java/_index.md](nodejs-java/_index.md) | [nodejs-java/getting-started/supported-document-formats.md](nodejs-java/getting-started/supported-document-formats.md) |
| `python-net` | [python-net/_index.md](python-net/_index.md) | [python-net/getting-started/supported-document-formats.md](python-net/getting-started/supported-document-formats.md) |
| `mcp` | [mcp/_index.md](mcp/_index.md) | [mcp/supported-formats.md](mcp/supported-formats.md) |

## Node.js via Java (26.12)

- Package: `@groupdocs/groupdocs.conversion` 26.12.0
- Install: `npm i @groupdocs/groupdocs.conversion`
- Offline archive on GroupDocs Releases is a `.tgz` file, installed with `npm install ./groupdocs-groupdocs.conversion-<version>.tgz`
- Runtime: Node.js 20 LTS or later, JRE/JDK 8 or later (17 LTS recommended), `JAVA_HOME` set
- Formats table: 176 listed extensions, 174 with Load, 126 with Save. Public pages say 170+.
- The Node.js formats table is the canon for this platform. Do not copy the .NET 3D rows into it: on the 26.12 Node.js/Java engine those 3D types open as unknown and do not convert.

## Product lines (do not confuse)

| Line | Where to send readers |
|---|---|
| **On-premise SDK** (this docs tree) | Platform hubs above; examples repos; NuGet / Maven / npm / PyPI packages |
| **GroupDocs.Conversion MCP server** (`mcp/`) | Local conversion for AI agents |
| **GroupDocs Cloud** | Separate Cloud product docs/packages - do not mix install snippets |

## Editing conventions

- The public URL of a page comes from its `url:` front matter, not from its file path. Keep `url:` unchanged when you move or rename a file.
- `{{< ref "..." >}}` resolves content paths: after moving a file, update every `ref` that points to it.
- Code examples on a page have runnable counterparts in the platform's examples repository; keep the two in sync.
- Do not edit `common/` if it is present as a theme submodule.

## Useful entry URLs

| Resource | URL |
|---|---|
| Docs home | https://docs.groupdocs.com/conversion/ |
| Node.js docs | https://docs.groupdocs.com/conversion/nodejs-java/ |
| Products | https://products.groupdocs.com/conversion/ |
| Releases | https://releases.groupdocs.com/conversion/ |
| API reference | https://reference.groupdocs.com/conversion/ |
| Examples (Node.js) | https://github.com/groupdocs-conversion/GroupDocs.Conversion-for-Node.js-via-Java |
