---
id: cancellation
url: conversion/nodejs-java/cancellation
title: Cancellation
linkTitle: Cancellation
weight: 6
description: "Cancel document conversions using cancellation tokens in GroupDocs.Conversion for Node.js via Java."
keywords: Cancel conversion, conversion timeout, CancellationToken, CancellationTokenSource
productName: GroupDocs.Conversion for Node.js via Java
hideChildren: False
toc: True
---

GroupDocs.Conversion for Node.js via Java provides a cancellation signal that you can pass to a conversion. Use it to request cancellation from another timer, callback, or after a timeout.

Create a `CancellationTokenSource`, pass its `getToken()` result to `convert`, and call `cancel()` to request cancellation. Existing `convert` overloads without a token keep working.

Cancellation is cooperative. Requesting cancellation does not forcibly interrupt an operation already running. The conversion call can return before that operation finishes, and output already written is not rolled back. Use a separate output path for each conversion and do not immediately reuse its resources after cancellation.

## Set a conversion timeout

Schedule `cancel()` with `setTimeout`. Clear the timer when conversion finishes.

```js
import { CancellationTokenSource, Converter, PdfConvertOptions } from '@groupdocs/groupdocs.conversion';

const cancellation = new CancellationTokenSource();
const timeout = setTimeout(() => cancellation.cancel(), 60000);

try {
  const converter = new Converter("sample.docx");
  converter.convert("converted.pdf", new PdfConvertOptions(), cancellation.getToken());
} catch (error) {
  console.log("Conversion was cancelled or timed out.");
} finally {
  clearTimeout(timeout);
}
```

The timeout requests cancellation after 60 seconds; it is not a hard deadline for stopping all work. Reuse of a cancelled token immediately cancels another conversion. Create a new token source for each independent operation.

## Request cancellation manually

Keep the token source accessible to the code handling a user action. The following example simulates that action by requesting cancellation after ten seconds.

```js
import { CancellationTokenSource, Converter, PdfConvertOptions } from '@groupdocs/groupdocs.conversion';

const cancellation = new CancellationTokenSource();
setTimeout(() => cancellation.cancel(), 10000);

try {
  const converter = new Converter("sample.docx");
  converter.convert("converted.pdf", new PdfConvertOptions(), cancellation.getToken());
} catch (error) {
  console.log("Conversion was cancelled by the user.");
}
```

Calling `cancel()` is thread-safe and does not wait for the conversion to finish. A cancelled source cannot be reset.
