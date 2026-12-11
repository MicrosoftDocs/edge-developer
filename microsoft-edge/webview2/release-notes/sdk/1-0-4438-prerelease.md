---
title: Prerelease SDK 1.0.4438-prerelease, for Runtime 160 (Dec. 2, 2026)
description: Release notes for Microsoft Edge WebView2 SDK 1.0.4438-prerelease.
author: MSEdgeTeam
ms.author: msedgedevrel
ms.topic: article
ms.service: microsoft-edge
ms.subservice: webview
ms.date: 12/02/2026
---
# Prerelease SDK 1.0.4438-prerelease, for Runtime 160 (Dec. 2, 2026)

Release notes for Microsoft Edge WebView2 Prerelease SDK, release date: Dec. 2, 2026.

[NuGet package for WebView2 SDK 1.0.4438-prerelease](https://www.nuget.org/packages/Microsoft.Web.WebView2/1.0.4438-prerelease)

For full API compatibility, this Prerelease version of the WebView2 SDK requires the WebView2 Runtime that ships with Microsoft Edge version 160.0.4438.0 or later; see [Preview Runtime 160.0.4443.8 (Dec. 10, 2026)](../runtime/160.md).

**Detailed contents:**
* [Promotions to Phase 2 (Stable in Prerelease)](#promotions-to-phase-2-stable-in-prerelease)
   * [Diagnostic Monitor API](#diagnostic-monitor-api)
* [Bug fixes](#bug-fixes)
* [See also](#see-also)


<!-- ====================================================================== -->
## Promotions to Phase 2 (Stable in Prerelease)

The following APIs have been promoted from Phase 1: Experimental in Prerelease, to Phase 2: Stable in Prerelease, and are included in this Prerelease SDK.


<!-- ------------------------------ -->
#### Diagnostic Monitor API

The `DiagnosticMonitor` API provides an observation-only logging surface that lets a host application collect detailed diagnostic signals from WebView2.  A monitor observes signals from all WebViews, profiles, and the environment through a single `DiagnosticReceived` event.

The event is for offline analysis or telemetry forwarding; it cannot be intercepted, modified, or deferred.

A host app creates a monitor by calling `CoreWebView2Environment.CreateDiagnosticMonitor`.  A newly created monitor is inert and delivers no events until the app opts in per category by calling `SetDiagnosticFilter` with a diagnostic category (such as `NetworkRequest`) and a JSON filter string.

Passing `"{}"` to `SetDiagnosticFilter` receives all events in that category.  A non-empty JSON object applies field-level matching (such as for filtering network requests) to specific `errorCode` or `httpMethod` values.

Calling `SetDiagnosticFilter` again for the same category replaces the previous filter.

Each `DiagnosticReceived` event exposes the `Category`, `Scope`, `Timestamp`, and a `DetailsAsJson` payload whose schema is defined per category with a set of guaranteed fields.  The API is JSON-in/JSON-out by design, so new categories and fields can ship without breaking the API contract; consumers must ignore unknown keys.

Releasing or closing the monitor stops all events and clears all filters.

Previous phase: [Diagnostic Monitor API](./1-0-4181-prerelease.md#diagnostic-monitor-api) in _Prerelease SDK 1.0.4181-prerelease, for Runtime 152 (Aug. 3, 2026)_.

##### [.NET/C#](#tab/dotnetcsharp)

* [CoreWebView2DiagnosticCategory Enum](/dotnet/api/microsoft.web.webview2.core.corewebview2diagnosticcategory?view=webview2-dotnet-1.0.4438-prerelease&preserve-view=true)
   * `NetworkRequest`

* [CoreWebView2DiagnosticMonitor Class](/dotnet/api/microsoft.web.webview2.core.corewebview2diagnosticmonitor?view=webview2-dotnet-1.0.4438-prerelease&preserve-view=true)
   * [CoreWebView2DiagnosticMonitor.Close Method](/dotnet/api/microsoft.web.webview2.core.corewebview2diagnosticmonitor.close?view=webview2-dotnet-1.0.4438-prerelease&preserve-view=true)
   * [CoreWebView2DiagnosticMonitor.DiagnosticReceived Event](/dotnet/api/microsoft.web.webview2.core.corewebview2diagnosticmonitor.diagnosticreceived?view=webview2-dotnet-1.0.4438-prerelease&preserve-view=true)
   * [CoreWebView2DiagnosticMonitor.RemoveDiagnosticFilter Method](/dotnet/api/microsoft.web.webview2.core.corewebview2diagnosticmonitor.removediagnosticfilter?view=webview2-dotnet-1.0.4438-prerelease&preserve-view=true)
   * [CoreWebView2DiagnosticMonitor.SetDiagnosticFilter Method](/dotnet/api/microsoft.web.webview2.core.corewebview2diagnosticmonitor.setdiagnosticfilter?view=webview2-dotnet-1.0.4438-prerelease&preserve-view=true)

* [CoreWebView2DiagnosticReceivedEventArgs Class](/dotnet/api/microsoft.web.webview2.core.corewebview2diagnosticreceivedeventargs?view=webview2-dotnet-1.0.4438-prerelease&preserve-view=true)
   * [CoreWebView2DiagnosticReceivedEventArgs.Category Property](/dotnet/api/microsoft.web.webview2.core.corewebview2diagnosticreceivedeventargs.category?view=webview2-dotnet-1.0.4438-prerelease&preserve-view=true)
   * [CoreWebView2DiagnosticReceivedEventArgs.DetailsAsJson Property](/dotnet/api/microsoft.web.webview2.core.corewebview2diagnosticreceivedeventargs.detailsasjson?view=webview2-dotnet-1.0.4438-prerelease&preserve-view=true)
   * [CoreWebView2DiagnosticReceivedEventArgs.Scope Property](/dotnet/api/microsoft.web.webview2.core.corewebview2diagnosticreceivedeventargs.scope?view=webview2-dotnet-1.0.4438-prerelease&preserve-view=true)
   * [CoreWebView2DiagnosticReceivedEventArgs.Timestamp Property](/dotnet/api/microsoft.web.webview2.core.corewebview2diagnosticreceivedeventargs.timestamp?view=webview2-dotnet-1.0.4438-prerelease&preserve-view=true)

* [CoreWebView2DiagnosticScope Enum](/dotnet/api/microsoft.web.webview2.core.corewebview2diagnosticscope?view=webview2-dotnet-1.0.4438-prerelease&preserve-view=true)
   * `Webview`
   * `Profile`
   * `Environment`

* `CoreWebView2Environment` Class:
   * [CoreWebView2Environment.CreateDiagnosticMonitor Method](/dotnet/api/microsoft.web.webview2.core.corewebview2environment.creatediagnosticmonitor?view=webview2-dotnet-1.0.4438-prerelease&preserve-view=true)

##### [WinRT/C#](#tab/winrtcsharp)

* [CoreWebView2DiagnosticCategory Enum](/microsoft-edge/webview2/reference/winrt/microsoft_web_webview2_core/corewebview2diagnosticcategory?view=webview2-winrt-1.0.4438-prerelease&preserve-view=true)
   * `NetworkRequest`

* [CoreWebView2DiagnosticMonitor Class](/microsoft-edge/webview2/reference/winrt/microsoft_web_webview2_core/corewebview2diagnosticmonitor?view=webview2-winrt-1.0.4438-prerelease&preserve-view=true)
   * [CoreWebView2DiagnosticMonitor.Close Method](/microsoft-edge/webview2/reference/winrt/microsoft_web_webview2_core/corewebview2diagnosticmonitor?view=webview2-winrt-1.0.4438-prerelease&preserve-view=true#close)
   * [CoreWebView2DiagnosticMonitor.RemoveDiagnosticFilter Method](/microsoft-edge/webview2/reference/winrt/microsoft_web_webview2_core/corewebview2diagnosticmonitor?view=webview2-winrt-1.0.4438-prerelease&preserve-view=true#removediagnosticfilter)
   * [CoreWebView2DiagnosticMonitor.SetDiagnosticFilter Method](/microsoft-edge/webview2/reference/winrt/microsoft_web_webview2_core/corewebview2diagnosticmonitor?view=webview2-winrt-1.0.4438-prerelease&preserve-view=true#setdiagnosticfilter)
   * [CoreWebView2DiagnosticMonitor.DiagnosticReceived Event](/microsoft-edge/webview2/reference/winrt/microsoft_web_webview2_core/corewebview2diagnosticmonitor?view=webview2-winrt-1.0.4438-prerelease&preserve-view=true#diagnosticreceived)

* [CoreWebView2DiagnosticReceivedEventArgs Class](/microsoft-edge/webview2/reference/winrt/microsoft_web_webview2_core/corewebview2diagnosticreceivedeventargs?view=webview2-winrt-1.0.4438-prerelease&preserve-view=true)
   * [CoreWebView2DiagnosticReceivedEventArgs.Category Property](/microsoft-edge/webview2/reference/winrt/microsoft_web_webview2_core/corewebview2diagnosticreceivedeventargs?view=webview2-winrt-1.0.4438-prerelease&preserve-view=true#category)
   * [CoreWebView2DiagnosticReceivedEventArgs.DetailsAsJson Property](/microsoft-edge/webview2/reference/winrt/microsoft_web_webview2_core/corewebview2diagnosticreceivedeventargs?view=webview2-winrt-1.0.4438-prerelease&preserve-view=true#detailsasjson)
   * [CoreWebView2DiagnosticReceivedEventArgs.Scope Property](/microsoft-edge/webview2/reference/winrt/microsoft_web_webview2_core/corewebview2diagnosticreceivedeventargs?view=webview2-winrt-1.0.4438-prerelease&preserve-view=true#scope)
   * [CoreWebView2DiagnosticReceivedEventArgs.Timestamp Property](/microsoft-edge/webview2/reference/winrt/microsoft_web_webview2_core/corewebview2diagnosticreceivedeventargs?view=webview2-winrt-1.0.4438-prerelease&preserve-view=true#timestamp)

* [CoreWebView2DiagnosticScope Enum](/microsoft-edge/webview2/reference/winrt/microsoft_web_webview2_core/corewebview2diagnosticscope?view=webview2-winrt-1.0.4438-prerelease&preserve-view=true)
   * `Webview`
   * `Profile`
   * `Environment`

* `CoreWebView2Environment` Class:
   * [CoreWebView2Environment.CreateDiagnosticMonitor Method](/microsoft-edge/webview2/reference/winrt/microsoft_web_webview2_core/corewebview2environment?view=webview2-winrt-1.0.4438-prerelease&preserve-view=true#creatediagnosticmonitor)

##### [Win32/C++](#tab/win32cpp)

* [ICoreWebView2DiagnosticMonitor](/microsoft-edge/webview2/reference/win32/icorewebview2diagnosticmonitor?view=webview2-1.0.4438-prerelease&preserve-view=true)
  * [ICoreWebView2DiagnosticMonitor::add_DiagnosticReceived](/microsoft-edge/webview2/reference/win32/icorewebview2diagnosticmonitor?view=webview2-1.0.4438-prerelease&preserve-view=true#add_diagnosticreceived)
  * [ICoreWebView2DiagnosticMonitor::Close](/microsoft-edge/webview2/reference/win32/icorewebview2diagnosticmonitor?view=webview2-1.0.4438-prerelease&preserve-view=true#close)
  * [ICoreWebView2DiagnosticMonitor::remove_DiagnosticReceived](/microsoft-edge/webview2/reference/win32/icorewebview2diagnosticmonitor?view=webview2-1.0.4438-prerelease&preserve-view=true#remove_diagnosticreceived)
  * [ICoreWebView2DiagnosticMonitor::RemoveDiagnosticFilter](/microsoft-edge/webview2/reference/win32/icorewebview2diagnosticmonitor?view=webview2-1.0.4438-prerelease&preserve-view=true#removediagnosticfilter)
  * [ICoreWebView2DiagnosticMonitor::SetDiagnosticFilter](/microsoft-edge/webview2/reference/win32/icorewebview2diagnosticmonitor?view=webview2-1.0.4438-prerelease&preserve-view=true#setdiagnosticfilter)

* [ICoreWebView2DiagnosticReceivedEventArgs](/microsoft-edge/webview2/reference/win32/icorewebview2diagnosticreceivedeventargs?view=webview2-1.0.4438-prerelease&preserve-view=true)
  * [ICoreWebView2DiagnosticReceivedEventArgs::get_Category](/microsoft-edge/webview2/reference/win32/icorewebview2diagnosticreceivedeventargs?view=webview2-1.0.4438-prerelease&preserve-view=true#get_category)
  * [ICoreWebView2DiagnosticReceivedEventArgs::get_DetailsAsJson](/microsoft-edge/webview2/reference/win32/icorewebview2diagnosticreceivedeventargs?view=webview2-1.0.4438-prerelease&preserve-view=true#get_detailsasjson)
  * [ICoreWebView2DiagnosticReceivedEventArgs::get_Scope](/microsoft-edge/webview2/reference/win32/icorewebview2diagnosticreceivedeventargs?view=webview2-1.0.4438-prerelease&preserve-view=true#get_scope)
  * [ICoreWebView2DiagnosticReceivedEventArgs::get_Timestamp](/microsoft-edge/webview2/reference/win32/icorewebview2diagnosticreceivedeventargs?view=webview2-1.0.4438-prerelease&preserve-view=true#get_timestamp)

* [ICoreWebView2DiagnosticReceivedEventHandler](/microsoft-edge/webview2/reference/win32/icorewebview2diagnosticreceivedeventhandler?view=webview2-1.0.4438-prerelease&preserve-view=true)<!-- win32 only -->

* [ICoreWebView2Environment16](/microsoft-edge/webview2/reference/win32/icorewebview2environment16?view=webview2-1.0.4438-prerelease&preserve-view=true)
  * [ICoreWebView2Environment16::CreateDiagnosticMonitor](/microsoft-edge/webview2/reference/win32/icorewebview2environment16?view=webview2-1.0.4438-prerelease&preserve-view=true#creatediagnosticmonitor)

* [COREWEBVIEW2_DIAGNOSTIC_CATEGORY enum](/microsoft-edge/webview2/reference/win32/webview2-idl?view=webview2-1.0.4438-prerelease&preserve-view=true#corewebview2_diagnostic_category)
  * `COREWEBVIEW2_DIAGNOSTIC_CATEGORY_NETWORK_REQUEST`

* [COREWEBVIEW2_DIAGNOSTIC_SCOPE enum](/microsoft-edge/webview2/reference/win32/webview2-idl?view=webview2-1.0.4438-prerelease&preserve-view=true#corewebview2_diagnostic_scope)
  * `COREWEBVIEW2_DIAGNOSTIC_SCOPE_WEBVIEW`
  * `COREWEBVIEW2_DIAGNOSTIC_SCOPE_PROFILE`
  * `COREWEBVIEW2_DIAGNOSTIC_SCOPE_ENVIRONMENT`

---


<!-- ====================================================================== -->
## Bug fixes

* Fixed an issue where joining or recreating a shared WebView2 cluster environment could fail across runtime updates or browser shutdown.<!-- runtime & sdk -->
* Disabled `FileSystemAccessDeserializeBlocklistCheck` for WebView2.  _todo: delete?  script output categorized this as "other" rather than sdk|runtime_<!-- runtime & sdk -->


<!-- ====================================================================== -->
## See also

* [Preview Runtime 160.0.4443.8 (Dec. 10, 2026)](../runtime/160.md)
* [Release notes for WebView2](../index.md)
   * [Release notes for the WebView2 Runtime](../runtime/index.md)
   * [Release notes for WebView2 SDKs](./index.md)
