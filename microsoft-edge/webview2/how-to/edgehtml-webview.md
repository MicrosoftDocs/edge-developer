---
title: Moving from Legacy WebView to WebView2
description: Moving from Legacy WebView to WebView2.
author: MSEdgeTeam
ms.author: msedgedevrel
ms.topic: article
ms.service: microsoft-edge
ms.subservice: webview
ms.date: 12/15/2026
---
# Moving from Legacy WebView to WebView2

This article is for first-party partners moving from EdgeHTML WebView1 to WebView2.

* [Recommended reading](#recommended-reading)
* [Distributing your app - the WebView2 Runtime](#distributing-your-app---the-webview2-runtime)
* [Mapping legacy Webview APIs to WebView2 APIs](#mapping-legacy-webview-apis-to-webview2-apis)
   * [Local web content](#local-web-content)
   * [Script injection](#script-injection)
   * [Navigation](#navigation)
   * [WinRT projection](#winrt-projection)
      * [Background](#background)
      * [References](#references)
   * [Make AddHostObjectToScript act more like Chakra WinRT projection](#make-addhostobjecttoscript-act-more-like-chakra-winrt-projection)
* [JavaScript and Web Platform differences](#javascript-and-web-platform-differences)
* [Storage](#storage)
* [Policy and enterprise](#policy-and-enterprise)
* [Diagnosing wv2winrt issues](#diagnosing-wv2winrt-issues)


<!-- ====================================================================== -->
## Distributing your app - the WebView2 Runtime

The WebView2 SDK contains API definitions and code to help find the WebView2 Runtime install.  The WebView2 API implementation lives in the WebView2 Runtime.  This runtime is essentially the Microsoft Edge browser binaries optimized for WebView2 use-cases.


<!-- ---------- -->
#### Using the Evergreen WebView2 Runtime

The recommended way to get the WebView2 Runtime is Evergreen.  When using the Evergreen Runtime, a copy of the runtime is installed, and the runtime is then kept up-to-date with the latest features, security updates, and bug fixes.

Update cadence of WebView1 vs. WebView2:
* WebView1 is a Windows component, and updates at the same cadence as Windows.
* WebView2 updates more frequently.  Stay aware of Chromium changes, and be prepared to update the app when Chromium has changes.


<!-- ---------- -->
#### Using the fixed-version WebView2 Runtime

In the alternative, fixed-version Runtime approach, the app ships with its own own private copy of the WebView2 Runtime.  The app updates the runtime.  The app manages updates according to the app's schedule, at the expense of using more disk space, and not always having the latest security fixes.

See also:
* [Distribute your app and the WebView2 Runtime](../concepts/distribution.md)


<!-- ====================================================================== -->
## Mapping legacy Webview APIs to WebView2 APIs

Many legacy WebView APIs have a direct corresponding WebView2 API often with the same name and involves just changing the namespace (`Windows.UI.XAML` --> `Microsoft.UI.XAML`).  Sometimes that's not the case and there's no direct corresponding WebView2 API, but we should have APIs to solve the same overall scenario.

For some of these scenarios:


<!-- ------------------------------ -->
#### Local web content

Legacy WebView has support for the following URI schemes:
* `ms-appx` and `ms-appx-web`, which access web content from your package.
* `ms-appdata`, which accesses web content from your app data.

WebView2 does not have direct support for the above URI schemes.  Instead, you can access local content via:

* **The file URI scheme:**  This URI scheme wasn't supported in the legacy WebView.  This URI scheme has the same limitations in WebView2 as in the browser.  Various security restrictions prevent mixing content from `http` into your file URI scheme.  Instead, consider using the next option.

* **The `CoreWebView2.SetVirtualHostNameToFolderMapping` method:**  This method lets you map a hostname that you specify to a local folder.  For example, mapping `app.example` to `C:\users\davris` means `https://app.example/index.html` will return `C:\users\davris\index.html`.  This lets your local content use the same rules as normal web content.  Use a `*.example` domain to avoid a conflict, and to avoid potential performance issues.  This mapping resolves in the networking process in Chromium, so it's faster than the next option.

* **The `CoreWebView2.WebResourceRequested` event:**  Used with `CoreWebView2.AddWebResourceRequestedFilter`, this event is raised whenever the WebView tries to resolve a URI (and if it matches a filter).  The event lets you inspect web requests before they're sent, and optionally provide your own response.  This gives you full control over the response data and headers.  However, it happens on the UI thread of your app process, so it's more controlled, at the expense of performance (compared to the previous option).  Be sure to use minimal filters via `CoreWebView2.AddWebResourceRequestedFilter`, to ensure that you're only raising the `WebResourceRequested` event when required.

* **Custom URI schemes:**  A custom URI scheme enables the WebView2 app to:

   * Handle the `CoreWebView2.WebResourceRequested` event for requests that have the specified URI scheme.
   * Navigate the WebView2 to the custom scheme.  See `CoreWebView2CustomSchemeRegistration`.

##### [.NET/C#](#tab/dotnetcsharp)

_todo: prop apis across 3 tabs_

##### [WinRT/C#](#tab/winrtcsharp)

* `CoreWebView2.SetVirtualHostNameToFolderMapping`

* [CoreWebView2.WebResourceRequested Event](/microsoft-edge/webview2/reference/winrt/microsoft_web_webview2_core/corewebview2#webresourcerequested)

* [CoreWebView2CustomSchemeRegistration](/microsoft-edge/webview2/reference/winrt/microsoft_web_webview2_core/corewebview2customschemeregistration)

##### [Win32/C++](#tab/win32cpp)

---


<!-- ------------------------------ -->
#### Script injection

**CoreWebView2.ExecuteScriptAsync** can replace **WebView.InvokeScriptAsync**.  The legacy Webview InvokeScriptAsync takes the name of a function to execute and an array of strings that are the parameters to call the function with.  For ExecuteScriptAsync you just provide script that will be executed.

| Legacy WebView Call | WebView2 Call |
|---|---|
| `WebView.InvokeScriptAsync("example", new string[]{"a", "b"})` | `CoreWebView2.ExecuteScriptAsync("example('a', 'b');)` |
| `WebView.InvokeScriptAsync("eval", new string[]{"1+1"})` | `CoreWebView2.ExecuteScriptAsync("1+1");` |

Additionally, there's `CoreWebView2.AddScriptToExecuteOnDocumentCreatedAsync`.  This method will add script that will be injected into the HTML documents in the WebView2 before the DOM is parsed or any other script from the document is run.

This gives you a chance to set up shims before any other script runs.  Since it runs before the DOM is parsed, calls to `document.getElementById` and other such DOM APIs won't give you the results you expect because the DOM tree doesn't exist yet.  You'd need to add an event handler to run your script later.

##### [.NET/C#](#tab/dotnetcsharp)

##### [WinRT/C#](#tab/winrtcsharp)

##### [Win32/C++](#tab/win32cpp)

---


<!-- ------------------------------ -->
#### Navigation

The navigation events and methods mostly match and should be clear which to use in WebView2.  See the [navigation events](../concepts/navigation-events) document.

For cases where it doesn't match up:

* **WebView1.UnviewableContentIdentified:** Unlike the legacyWebView, WebView2 supports downloads in the same manner as the Edge browser.  Navigating to a resource that cannot be rendered will result in a download of that resource instead.  Also, the CoreWebView2.DownloadStarting event will be raised.
* **WebView1.UnsafeContentWarningDisplaying:** If smart screen detects an unsafe page, there will be a NavigationCompleted with failure and then a second navigation that displays the smart screen error page.  Contact us if that doesn't suffice.
* **WebView1.UnsupportedUriSchemeIdentified:** If you navigate to an unknown URI scheme you should get a CoreWebView2.NavigationStarting/Completed events saying navigation failed.
* **WebView1.NavigateWithHttpRequesteMessage:** This is replaced by `CoreWebView2.NavigateWithWebResourceRequest`.
* **WebView1.NavigateToLocalStreamUri:** This is how legacyWebView supported custom URI schemes.  See Custom URI schemes above for more information about that in WebView2.
* **PDF:** WebView2 supports PDF in the same manner as the Edge browser.  This is unlike WebView1 which would try to download PDFs instead of rendering them.  (Technically this would fall under the `UnviewableContentIdentified` event, but PDF comes up a lot so calling this out separately.)

##### [.NET/C#](#tab/dotnetcsharp)

##### [WinRT/C#](#tab/winrtcsharp)

##### [Win32/C++](#tab/win32cpp)

---


<!-- ------------------------------ -->
#### WinRT projection



<!-- ---------- -->
###### Background

The EdgeHTML-based WebView implemented WinRT projection in the Chakra JavaScript engine via proxy code generated as needed at runtime based on winmd files in the package or the OS.  WebView2's WinRT projection does not work in this same way.  Instead, it's closer to React Native WinRT projection, or c++/winrt.  You run a tool and provide it a list of winmd files and a list of include and exclude namespace/runtimeclass directives and it produces c++/winrt based source code that you compile into your app.


<!-- ---------- -->
###### References

To call native-side WinRT code from JavaScript, see [Call native-side WinRT code from web-side code](../how-to/winrt-from-js.md).



<!-- ------------------------------ -->
#### Make AddHostObjectToScript act more like Chakra WinRT projection

The AddHostObjectToScript feature defaults to using async and verbose proxies (you can read more about that in the [AddHostObjectToScript documentation](../reference/win32/icorewebview2?view=webview2-1.0.1072.54#addhostobjecttoscript)).  To make it act more like the Chakra WinRT projection you'll need to set a few properties:

* `chrome.webview.hostObjects.option.defaultSyncProxy` Proxies may either be async or sync.  Normally we know when calling a method on a sync proxy that the result should also be a sync proxy.  But in some cases, we lose that context, like providing a reference to a function to native code and native code later calling that function.  In these cases, the proxy will be async unless this property is set.
* `chrome.webview.hostObjects.options.forceAsyncMethodMatches` This is an array of regular expressions.  If you call a method on a sync proxy, the method call will be performed asynchronously if the method name matches a string or regular expression in this array.  Setting this to [/Async$/] will make any method ending with Async be an asynchronous method call.  If an async method doesn't match here and isn't forced to be async, it will be invoked synchronously, blocking execution of the calling JavaScript and then returning the resolution of the promise rather than a promise.
* `chrome.webview.hostObjects.options.ignoreMemberNotFoundError` If you attempt to get the value of a property of proxy and the property does not exist on the corresponding native class; you will get an exception.  Unless you set this property to true in which case it will match Chakra WinRT projection behavior (and general JavaScript behavior) and return undefined with no error.


##### [.NET/C#](#tab/dotnetcsharp)

##### [WinRT/C#](#tab/winrtcsharp)

##### [Win32/C++](#tab/win32cpp)

---

For more options, see [HostObjectsOptions class](/microsoft-edge/webview2/reference/javascript/hostobjectsoptions).

Chakra WinRT projection put the WinRT namespaces directly on the root object.

* `AddHostObjectToScript` places async root proxies on `chrome.webview.hostObjects`.
* `AddHostObjectToScript` places sync root proxies on `chrome.webview.hostObjects.sync`.

To access the root proxies where Chakra WinRT projection code would expect, you can assign them over to the root object.  For example:

`window.Windows = chrome.webview.hostObjects.sync.Windows;`

To ensure that the JavaScript code that sets all this up is executed before any other code, you can either:
* Add the setup JavaScript code to your JavaScript.
* Tell WebView2 to inject the setup JavaScript code before running any other script, by using the `CoreWebView2.AddScriptToExecuteOnDocumentCreatedAsync` method.

The following example code uses all of the above techniques:

```javascript
webView->CoreWebView2->AddScriptToExecuteOnDocumentCreatedAsync(
            LR"(
                (() => {
                    if (chrome && chrome.webview) {
                        console.log('Setting up WinRT projection options');
                        chrome.webview.hostObjects.options.defaultSyncProxy = true;
                        chrome.webview.hostObjects.options.forceAsyncMethodMatches = [/Async$/,/AsyncWithSpeller$/];
                        chrome.webview.hostObjects.options.ignoreMemberNotFoundError = true;

                        window.CortanaApp = chrome.webview.hostObjects.sync.CortanaApp;
                        window.Cortana = chrome.webview.hostObjects.sync.Cortana;
                        window.Windows = chrome.webview.hostObjects.sync.Windows;
                    }
                })();
            )"));
```


<!-- ====================================================================== -->
## JavaScript and Web Platform differences

Moving to WebView2 means you are using the Chromium web platform codebase, rather than the EdgeHTML-based web platform.  If you had previously written and run your JavaScript, HTML, CSS and so on only in the context of EdgeHTML webviews, you may be depending on EdgeHTML-only behavior and APIs.  Some prominent examples:

* `Promise.done`:  This was implemented by WinJS but didn't end up in the Promise standard and isn't implemented in Chakra.  You might consider adding a shim, as follows:

   ```javascript
   if (typeof Promise.prototype.done === 'undefined') {
       console.log('Adding Promise.done method');
       Promise.prototype.done = function() {
           const self = arguments.length > 0 ? this.then.apply(this, arguments) : this;
           self.then(null, rejection => { setTimeout(() => { throw rejection; }, 0); });
       }
   }
   ```
   
* `URL.createObjectURL`:  This DOM method takes a Blob or File DOM object and produces a string containing a blob URI that resolves to the bytes in the Blob or File DOM object.  One can put a Blob containing image data into `createObjectURL`, put the resulting blob URI into an `img` tag, and the image will render.  This DOM method exists in WebView2 however WebView2 does not support the EdgeHTML specific extension of passing in a WinRT projection of a stream.  That is, in EdgeHTML you can pass in a WinRT stream to createObjectURL and get a blob URI that resolves to the bytes in the WinRT stream.  This is not supported in WebView2.  To use createObjectURL with WinRT objects, you'll need to convert your WinRT objects into a JavaScript File, Blob, MediaSource, or other object supported by the standard createObjectURL method.

* `MSStream`, `MSFile`:  These are DOM types that represent WinRT streams and files that do not exist in WebView2.

* Scrollbar customization: The default for `-ms-overflow-style` in EdgeHTML WebView was `-ms-autohiding-scrollbar`, which made the scrollbar act like a _UWP_ app's scrollbars when the end user used _touch_ input, and act like a _Win32_ app's scrollbars when the end user used _mouse_ input.  These scrollbars don't exist in Chromium.  WebView2 supports the following CSS scrollbar customizations:

   * [webkit-scrollbar](https://developer.mozilla.org/docs/Web/CSS/::-webkit-scrollbar)
   * [scrollbar-color](https://developer.mozilla.org/docs/Web/CSS/scrollbar-color)
   * [scrollbar-width](https://developer.mozilla.org/docs/Web/CSS/scrollbar-width)

   The above three items don't directly support the same behavior as `-ms-autohiding-scrollbar`.

There are other differences between Chromium and EdgeHTML that you may run into.  If you find an interesting or commonplace difference, please let the WebView2 team know.


<!-- ====================================================================== -->
## Storage

WebView2 apps use user data folders (UDFs) to store browser data, such as cookies, permissions, and cached resources.  Plan for migration of cookies/localStorage/IndexedDB etc. if you depend on EdgeHTML's store.  See [Manage user data folders](../concepts/user-data-folder.md).


<!-- ====================================================================== -->
## Policy and enterprise

Refer [Microsoft Edge WebView2 - Policies](/deployedge/microsoft-edge-webview-policies) to set up policies to configure how WebView2 runs in your organization.


<!-- ====================================================================== -->
## Diagnosing wv2winrt issues

If you add the `--verbose` flag to wv2winrt, wv2winrt provides more information about what files it's examining, what types it's wrapping, and why.  To turn on the `--verbose` flag, add the following code to your project (`.proj`) file:

`<WV2WinRTAdditionalParameters>--verbose</WV2WinRTAdditionalParameters>`


<!-- ====================================================================== -->
## See also

* [WebView2 documentation](../landing/index.yml)
* [Distribute your app and the WebView2 Runtime](../concepts/distribution.md)
* [Main classes for WebView2: Environment, Controller, and Core](../concepts/environment-controller-core)
* [Process model](../concepts/process-model)
* [Manage user data folders](../concepts/user-data-folder)
* [Versioning](../concepts/versioning)
* [Differences between Microsoft Edge and WebView2](../concepts/browser-features) - Generally, WebView2 supports the same features as the Microsoft Edge browser (more than legacy WebView matched the legacy EdgeHTML-based browser), but there are differences, enumerated here.
* [API Reference](/microsoft-edge/webview2/webview2-api-reference)
* [WebView2 sample apps](../samples/index.md)
* [Contact the WebView2 team](../contact.md) - If any inaccuracies or missing information are identified, please reach out to WebView2 team.

GitHub:
* [GitHub feedback repository](https://github.com/MicrosoftEdge/WebView2Feedback/issues) - for public discussion and issue reporting.
