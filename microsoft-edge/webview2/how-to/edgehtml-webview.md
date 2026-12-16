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

* [Target Audience](#target-audience)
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
## Target Audience

This is a document intended for first party partners moving from EdgeHTML WebView1 to WebView2.


<!-- ====================================================================== -->
## Recommended reading

A comprehensive set of [public documentation](https://learn.microsoft.com/en-us/microsoft-edge/webview2/landing/) is maintained and regularly updated.  If any inaccuracies or missing information are identified, please reach out to WebView2 team.  Additionally, a [GitHub feedback repository](https://github.com/MicrosoftEdge/WebView2Feedback/issues) is available for public discussion and issue reporting.

Recommended public documentation to read:
* [Main classes for WebView2: Environment, Controller, and Core](https://docs.microsoft.com/en-us/microsoft-edge/webview2/concepts/environment-controller-core?tabs=dotnetcsharp)
* [Process model](https://docs.microsoft.com/en-us/microsoft-edge/webview2/concepts/process-model)
* [Manage user data folders](https://docs.microsoft.com/en-us/microsoft-edge/webview2/concepts/user-data-folder?tabs=win32)
* [Versioning](https://docs.microsoft.com/en-us/microsoft-edge/webview2/concepts/versioning)
* [Differences between Microsoft Edge and WebView2](https://docs.microsoft.com/en-us/microsoft-edge/webview2/concepts/browser-features) - Generally, you should find that WebView2 supports the same features as the Edge browser (more than legacy WebView matched the legacy Edge browser), but there are differences enumerated by this document.
* [API Reference](https://learn.microsoft.com/en-us/microsoft-edge/webview2/webview2-api-reference?tabs=dotnetcsharp)
* [WebView2 sample apps](https://learn.microsoft.com/en-us/microsoft-edge/webview2/code-samples-links)


<!-- ====================================================================== -->
## Distributing your app - the WebView2 Runtime

The WebView2 SDK contains API definitions and code to help find the WebView2 Runtime install.  The WebView2 API implementation lives in the WebView2 Runtime.  This runtime is essentially the Edge browser binaries optimized for WebView2 use-cases.  The recommended way to get the WebView2 Runtime is evergreen in which one copy is installed, and it is kept always up to date with the latest features, security updates, and bug fixes.

<!--
AK:
One important difference between WV1 and WV2 is that WV1 is a Windows component and update at the cadence of Windows.  Whereas WV2 updates more frequently with constant churn.  Though this para covers the evergreen part it, we should cover explicitly somewhere in this doc that app developers should be aware of Chromium changes and is signing up to make updates as and when Chromium has changes.
GK:
I do not think this might the right place for that.  It should be in our public documentation of WebView2.
-->

There's also BYO in which the app ships and updates their own private copy of the WebView2 Runtime thus managing updates according to the app's schedule at the expense of using more disk space and not always having the latest security fixes.

See the [WebView2 Runtime documentation](https://docs.microsoft.com/en-us/microsoft-edge/webview2/concepts/distribution) for more information.


<!-- ====================================================================== -->
## Mapping legacy Webview APIs to WebView2 APIs

Many legacy WebView APIs have a direct corresponding WebView2 API often with the same name and involves just changing the namespace (`Windows.UI.XAML` --> `Microsoft.UI.XAML`).  Sometimes that's not the case and there's no direct corresponding WebView2 API, but we should have APIs to solve the same overall scenario.

For some of these scenarios:


<!-- ------------------------------ -->
#### Local web content

Legacy WebView has support for URI schemes `ms-appx` and `ms-appx-web` that access web content from your package, and `ms-appdata` that access web content from your app data.  WebView2 does not have direct support for these URI schemes.  Instead, you can access local content via:

* **file URI scheme:*  This wasn't supported in the legacy WebView.  It works just as well in WebView2 as it does in the browser, which is to say, probably not how you'd like.  Various security restrictions prevent mixing content from http into your file URI scheme.  Instead, you probably want the next option.
* **CoreWebView2.SetVirtualHostNameToFolderMapping:**  This lets you map a hostname you specify to a local folder.  So, mapping `app.example` to `C:\users\davris` means `https://app.example/index.html` will return `C:\users\davris\index.html`.  This lets your local content play by the same rules as normal web content.  Use a `*.example` domain to ensure you don't pick something in conflict and to avoid potential perf issues.  Speaking of perf, this mapping resolves in the networking process in chromium so it's faster than the next option.
* **CoreWebView2.WebResourceRequested:**  Used with `CoreWebView2.AddWebResourceRequestedFilter` this event is raised whenever the webview tries to resolve a URI (and if it matches a filter).  The event lets you inspect web requests before they're sent and optionally provide your own response.  This gives you total control over the response data and headers, however it happens on the UI thread of your app process, so it's more controlled at the expense of perf (compared to the previous option).  Be sure to use minimal filters via AddWebResourceRequestedFilter to ensure you are only raising the WebResourceRqeuested event when required.
* **Custom URI schemes:**  This allows the WebView2 app to be able to handle [CoreWebView2.WebResourceRequested](https://learn.microsoft.com/en-us/microsoft-edge/webview2/reference/winrt/microsoft_web_webview2_core/corewebview2?view=webview2-winrt-1.0.3351.48#webresourcerequested) event for requests with the specified scheme and be able to navigate the WebView2 to the custom scheme.  For more information please visit [CoreWebView2CustomSchemeRegistration | Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-edge/webview2/reference/winrt/microsoft_web_webview2_core/corewebview2customschemeregistration?view=webview2-winrt-1.0.3351.48)


<!-- ------------------------------ -->
#### Script injection

**CoreWebView2.ExecuteScriptAsync** can replace **WebView.InvokeScriptAsync**.  The legacy Webview InvokeScriptAsync takes the name of a function to execute and an array of strings that are the parameters to call the function with.  For ExecuteScriptAsync you just provide script that will be executed.

| Legacy WebView Call | WebView2 Call |
|---|---|
| `WebView.InvokeScriptAsync("example", new string[]{"a", "b"})` | `CoreWebView2.ExecuteScriptAsync("example('a', 'b');)` |
| `WebView.InvokeScriptAsync("eval", new string[]{"1+1"})` | `CoreWebView2.ExecuteScriptAsync("1+1");` |

Additionally, there's `CoreWebView2.AddScriptToExecuteOnDocumentCreatedAsync`.  This method will add script that will be injected into the HTML documents in the WebView2 before the DOM is parsed or any other script from the document is run.

This gives you a chance to set up shims before any other script runs.  Since it runs before the DOM is parsed, calls to `document.getElementById` and other such DOM APIs won't give you the results you expect because the DOM tree doesn't exist yet.  You'd need to add an event handler to run your script later.


<!-- ------------------------------ -->
#### Navigation

The navigation events and methods mostly match and should be clear which to use in WebView2.  See the [navigation events](https://docs.microsoft.com/en-us/microsoft-edge/webview2/concepts/navigation-events) document.

For cases where it doesn't match up:

* **WebView1.UnviewableContentIdentified:** Unlike the legacyWebView, WebView2 supports downloads in the same manner as the Edge browser.  Navigating to a resource that cannot be rendered will result in a download of that resource instead.  Also, the CoreWebView2.DownloadStarting event will be raised.
* **WebView1.UnsafeContentWarningDisplaying:** If smart screen detects an unsafe page, there will be a NavigationCompleted with failure and then a second navigation that displays the smart screen error page.  Contact us if that doesn't suffice.
* **WebView1.UnsupportedUriSchemeIdentified:** If you navigate to an unknown URI scheme you should get a CoreWebView2.NavigationStarting/Completed events saying navigation failed.
* **WebView1.NavigateWithHttpRequesteMessage:** This is replaced by `CoreWebView2.NavigateWithWebResourceRequest`.
* **WebView1.NavigateToLocalStreamUri:** This is how legacyWebView supported custom URI schemes.  See Custom URI schemes above for more information about that in WebView2.
* **PDF:** WebView2 supports PDF in the same manner as the Edge browser.  This is unlike WebView1 which would try to download PDFs instead of rendering them.  (Technically this would fall under the `UnviewableContentIdentified` event, but PDF comes up a lot so calling this out separately.)


<!-- ------------------------------ -->
#### WinRT projection



<!-- ---------- -->
###### Background

The EdgeHtml based WebView implemented WinRT projection in the Chakra JavaScript engine via proxy code generated as needed at runtime based on winmd files in the package or the OS.  WebView2's WinRT projection does not work in this same way.  Instead, it's closer to React Native WinRT projection, or c++/winrt.  You run a tool and provide it a list of winmd files and a list of include and exclude namespace/runtimeclass directives and it produces c++/winrt based source code that you compile into your app.


<!-- ---------- -->
###### References

Please follow the steps mentioned in [Call native-side WinRT code from web-side code - Microsoft Edge Developer documentation | Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-edge/webview2/how-to/winrt-from-js?tabs=winui2%2Cwinrtcsharp) to call native-side WinRT code from JS.


<!-- ------------------------------ -->
#### Make AddHostObjectToScript act more like Chakra WinRT projection

The AddHostObjectToScript feature defaults to using async and verbose proxies (you can read more about that in the [AddHostObjectToScript documentation](https://docs.microsoft.com/en-us/microsoft-edge/webview2/reference/win32/icorewebview2?view=webview2-1.0.1072.54#addhostobjecttoscript)).  To make it act more like the Chakra WinRT projection you'll need to set a few properties:

* `chrome.webview.hostObjects.option.defaultSyncProxy` Proxies may either be async or sync.  Normally we know when calling a method on a sync proxy that the result should also be a sync proxy.  But in some cases, we lose that context, like providing a reference to a function to native code and native code later calling that function.  In these cases, the proxy will be async unless this property is set.
* `chrome.webview.hostObjects.options.forceAsyncMethodMatches` This is an array of regular expressions.  If you call a method on a sync proxy, the method call will be performed asynchronously if the method name matches a string or regular expression in this array.  Setting this to [/Async$/] will make any method ending with Async be an asynchronous method call.  If an async method doesn't match here and isn't forced to be async, it will be invoked synchronously, blocking execution of the calling JavaScript and then returning the resolution of the promise rather than a promise.
* `chrome.webview.hostObjects.options.ignoreMemberNotFoundError` If you attempt to get the value of a property of proxy and the property does not exist on the corresponding native class; you will get an exception.  Unless you set this property to true in which case it will match Chakra WinRT projection behavior (and general JavaScript behavior) and return undefined with no error.

NOTE: More options can be found here - [HostObjectsOptions class - Microsoft Edge Developer documentation | Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-edge/webview2/reference/javascript/hostobjectsoptions)

Chakra WinRT projection put the WinRT namespaces directly on the root object.  AddHostObjectToScript places async root proxies on `chrome.webview.hostObjects` and sync root proxies on `chrome.webview.hostObjects.sync`.  To access them where Chakra WinRT projection code would expect, you can assign them over to the root object.  For example:

`window.Windows = chrome.webview.hostObjects.sync.Windows;`

To ensure the JavaScript that sets all this up is executed before anything else, you can either add it to your JavaScript, or you can tell WebView2 to inject it for you before running any other script using the `CoreWebView2.AddScriptToExecuteOnDocumentCreatedAsync` method.

An all of the above example:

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

Moving to WebView2 means you are using the chromium web platform codebase and not the EdgeHtml based web platform.  If you had previously written and run your JavaScript, HTML, CSS and so on only in the context of EdgeHtml webviews, you may be depending on EdgeHtml only behavior and APIs.  Some prominent examples:

* `Promise.done`  This was implemented by WinJS but didn't end up in the Promise standard and isn't implemented in Chakra.  You might consider adding a shim

```javascript
if (typeof Promise.prototype.done === 'undefined') {
    console.log('Adding Promise.done method');
    Promise.prototype.done = function() {
        const self = arguments.length > 0 ? this.then.apply(this, arguments) : this;
        self.then(null, rejection => { setTimeout(() => { throw rejection; }, 0); });
    }
}
```

* `URL.createObjectURL`  This DOM method takes a Blob or File DOM object and produces a string containing a blob URI that resolves to the bytes in the Blob or File DOM object.  One can put a Blob containing image data into createObjectURL, put the resulting blob URI into an img tag, and the image will render.  This DOM method exists in WebView2 however WebView2 does not support the EdgeHtml specific extension of passing in a WinRT projection of a stream.  That is, in EdgeHtml you can pass in a WinRT stream to createObjectURL and get a blob URI that resolves to the bytes in the WinRT stream.  This is not supported in WebView2.  To use createObjectURL with WinRT objects, you'll need to convert your WinRT objects into a JavaScript File, Blob, MediaSource, or other object supported by the standard createObjectURL method.
* `MSStream`, `MSFile`  These are DOM types that represent WinRT streams and files that do not exist in WebView2.
* Scrollbar customization: The default for `-ms-overflow-style` in EdgeHtml WebView was `-ms-autohiding-scrollbar` which made the scrollbar act like a UWP app's scrollbars when the end user used touch input, and like a Win32 app's scrollbars when the end user used mouse input.  These two things do not exist in chromium.  WebView2 supports the following CSS scrollbar customizations [webkit-scrollbar](https://developer.mozilla.org/en-US/docs/Web/CSS/::-webkit-scrollbar), [scrollbar-color](https://developer.mozilla.org/en-US/docs/Web/CSS/scrollbar-color), and [scrollbar-width](https://developer.mozilla.org/en-US/docs/Web/CSS/scrollbar-width) which do not directly support the same behavior as `-ms-autohiding-scrollbar`.

There is a long tail of other differences between chromium and EdgeHtml that you may run into.  If you find an interesting or common one please let the WebView2 team know.


<!-- ====================================================================== -->
## Storage

WebView2 apps use UDF (User data folder) to store browser data, such as cookies, permissions, and cached resources.  Plan for migration of cookies/localStorage/IndexedDB etc. if you depend on EdgeHTML's store.  Refer [Manage user data folders](https://learn.microsoft.com/en-us/microsoft-edge/webview2/concepts/user-data-folder?tabs=win32) for more details.


<!-- ====================================================================== -->
## Policy and enterprise

Refer [Microsoft Edge WebView2 - Policies](https://learn.microsoft.com/en-us/deployedge/microsoft-edge-webview-policies?utm_source=chatgpt.com) to set up policies to configure how WebView2 runs in your organization.


<!-- ====================================================================== -->
## Diagnosing wv2winrt issues

If you add the --verbose flag to wv2winrt you'll see much more information from wv2winrt about what files its examining, what types its wrapping and why.  You can turn this on by adding the following to your proj file:

`<WV2WinRTAdditionalParameters>--verbose</WV2WinRTAdditionalParameters>`
