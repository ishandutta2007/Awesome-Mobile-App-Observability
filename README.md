# Awesome-Mobile-App-Observability

## Top Mobile App Observability Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Crash Reporting, Real User Monitoring & Self-Hosted Mobile Telemetry*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Mobile App Observability**. These tools help mobile teams understand what users actually experience on their devices—crashes, ANRs, slow renders, frozen frames, network latency, and session flows—so they can fix stability and performance issues before they drive uninstalls and poor reviews.

**Examples** include Sentry, Embrace, Firebase Crashlytics, Datadog Mobile RUM, New Relic Mobile, Bugsnag, Instabug, Dynatrace Mobile, AppDynamics, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **genuine open-source presence at the OpenTelemetry-native SDK layer**, though **managed crash aggregation and enterprise-scale symbolication remain commercial**. **scout_flutter** is the most complete open-source artifact surfaced—a Flutter package that auto-captures taps, navigation, errors, lifecycle, crashes, ANRs, performance metrics, network requests, and structured logs, exporting everything via OpenTelemetry to any OTLP endpoint. **Embrace** builds its mobile RUM on OpenTelemetry, enabling composable observability where user telemetry flows into backends like Honeycomb as standard enriched data. The gap versus SaaS is **managed crash grouping, symbolication pipelines, and enterprise support**—Sentry, Crashlytics, and Bugsnag provide hosted crash analysis with automatic deobfuscation, while open-source tools require you to operate the collection backend and symbolication service yourself.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Sentry](https://sentry.io/)**  
  **Error monitoring and performance tracing for mobile apps**—captures crashes, non-fatal errors, traces, and mobile vitals across iOS, Android, React Native, Flutter, and more. **iOS capabilities**: automatic app start tracing, slow and frozen frame detection (Mobile Vitals), network request spans for NSURLSession, file I/O spans, and UIUpdateLink frames tracking that avoids waking idle apps. **Android capabilities**: Session Replay for video-like reproduction of user sessions before/during/after errors, Profiling for slowest functions and flame graphs, automatic tracing instrumentation via Gradle plugin, and ProGuard/R8 mapping upload. **Best for**: mobile teams wanting comprehensive error and performance monitoring with session replay and profiling—accepting that Session Replay requires Android 8.0+ and profiling on Android 15+ uses Perfetto.

- **[Embrace](https://embrace.io/)**  
  **Mobile-first observability built on OpenTelemetry**—combines mobile and web RUM with backend observability through a strategic partnership with Honeycomb. **Key differentiator**: user telemetry flows into Honeycomb as standard, enriched, composable data with the same format and dimensions—no proprietary schema, no translation layer. **Workflow**: when a checkout flow freezes, Embrace shows whether the problem is on-device or upstream; one click opens the matching backend trace in Honeycomb, enabling evidence-backed handoff instead of hunches. **Philosophy**: mobile performance and reliability are not separate from observability—they are the part legacy platforms didn't reach. **Best for**: teams wanting mobile RUM connected to backend traces through OpenTelemetry—accepting that full value requires Honeycomb as the backend.

- **[Firebase Crashlytics](https://firebase.google.com/products/crashlytics)**  
  **Lightweight, realtime crash reporter for Apple, Android, Web, Flutter, and Unity**—intelligently groups crashes into issues and highlights circumstances leading up to them. **Key capabilities**: curated crash reports with severity and prevalence; Crash Insights for common stability problems; integration with Google Analytics (app_exception events); realtime alerts for new, regressed, and growing issues. **Analysis engine**: groups related events into issues based on stack trace frames, exception message, error code, and platform characteristics; creates variants within issues for different root causes. **Customization**: custom keys, log messages, user identifiers, non-fatal exception reporting, breadcrumb logs, opt-in reporting, and GWP-ASan reports for memory corruption debugging. **Best for**: mobile teams already in the Firebase ecosystem wanting free, realtime crash reporting with Google Analytics integration—accepting that it is crash-focused, not full RUM.

- **[Datadog Mobile RUM](https://docs.datadoghq.com/real_user_monitoring/mobile_and_tv_monitoring/)**  
  **Real User Monitoring with usage and deployment dashboards**—tracks application usage, user journeys, engagement matrix, and demographics. **Mobile App Usage dashboard**: application version, SDK version, device breakdown, session comparisons, bounce rate, screen time, session start/end points, and actions performed per user segment. **Deployment Tracking dashboard**: crash count and rate by version, error count and rate by version, and mobile vitals by version (slow renders, frozen frames, application start time, memory usage). **Best for**: Datadog customers wanting mobile RUM correlated with backend traces and infrastructure metrics—accepting that it is part of the broader Datadog platform.

- **[New Relic Mobile](https://newrelic.com/)**  
  **Mobile monitoring with React Native support**—captures user interactions, session data across iOS and Android, and network latency. **React Native capabilities**: JavaScript console logs, warnings, and errors; distributed tracing for backend cause analysis; promise rejection tracking; Expo support (Bare and Managed workflows). **Retrofit workflow**: add mobile agent to live app, initialize at startup, ship in next regular release—telemetry flows to New Relic where you can query and alert. **Best for**: teams wanting mobile crash reporting and performance in the same platform as backend and infrastructure data—accepting that full value requires New Relic as the backend.

- **[Bugsnag](https://www.bugsnag.com/)**  
  **Error monitoring with deep diagnostic context**—captures crashes and errors with memory diagnostics, thread states, thermal kills, and network breadcrumbs. **Android diagnostics**: total/free/used memory, memory limit, low memory flag, memory trim level; NDK thread states in addition to JVM threads. **iOS diagnostics**: thermal kills (OS shutting down app due to overheating), thermal state metadata, UIScene lifecycle breadcrumbs. **Network breadcrumbs**: automatically captured for requests made in the run-up to an error, including duration. **Stability tracking**: daily/weekly summary emails with app stability score and target indicators; Project Overview Dashboard with actionable insights. **Best for**: teams wanting deep diagnostic context for complex errors—accepting that it is error-focused, not full RUM.

- **[Instabug](https://instabug.com/)**  
  **AI-enabled mobile observability with SmartResolve 2.0**—AI-driven issue resolution that identifies root causes and suggests code changes. **See the Unseen**: on-device AI models detect silent issues that don't trigger traditional error reports—loading incorrect content, unresponsive buttons, inconsistent swipe gestures, navigation flow breaks. **SmartResolve 2.0**: leverages production data and source code analysis to identify root causes and suggest fixes; developers review and create pull requests directly. **Privacy**: on-device AI models reduce data exposure; GDPR and CCPA compliant. **Best for**: teams wanting AI-assisted issue detection and resolution beyond crash reporting—accepting that it is a commercial platform with AI features as differentiators.

- **[Dynatrace Mobile](https://www.dynatrace.com/)**  
  **Mobile RUM with auto-instrumentation**—.NET MAUI NuGet package provides auto-instrumentation for Android and iOS with OneAgent. **Auto-instrumentation**: user actions, lifecycle events, errors. **Manual instrumentation**: custom actions, web request timing, report values/events/crashes, user tagging, and privacy options (opt-in mode). **Critical note**: crash details are sent immediately after crash, but in some cases the app must be reopened within 10 minutes for the report to send; debug option in Visual Studio catches crashes and prevents reporting. **Best for**: Dynatrace customers wanting mobile RUM integrated with their broader observability platform—accepting that crash reporting has timing caveats.

- **[AppDynamics](https://www.appdynamics.com/)**  
  **Mobile RUM with Controller integration**—mobile agent connects to Controller; verification via User Experience > Mobile Apps shows registered applications, health, sessions, crashes, network request information, and monitoring status. **Best for**: AppDynamics customers wanting mobile RUM within their existing APM deployment—accepting that it is part of the broader AppDynamics platform.

## Open-Source GitHub Projects

- **[scout_flutter](https://pub.dev/packages/scout_flutter)**  
  **OpenTelemetry-native mobile observability for Flutter**—auto-captures taps, navigation, errors, lifecycle, crashes, performance metrics, network requests, and structured logs, exporting via OTLP to any endpoint. **Crash detection**: session marker crashes (OOM kills, exit() calls, SIGKILL—emits crash span on next launch with previous session's breadcrumbs); JVM/NSException crashes (native_crash span); native signal crashes (SIGSEGV, SIGABRT, SIGBUS, SIGFPE, SIGILL, SIGTRAP on Android via C signal handler). **Performance**: long task detection (main isolate jank), ANR detection (native watchdog thread for unresponsive main thread), frame time/memory/CPU histograms. **Network**: HTTP request spans with method, URL, status, duration, response size; W3C traceparent injection for first-party hosts. **Sampling**: session sample rate (0.0–100.0) enforced at OpenTelemetry layer; errors and crashes bypass sample rate by default. **Resilience**: every telemetry callback wrapped in try/catch—failures silently degrade, app continues running. **Best for**: Flutter teams wanting OpenTelemetry-native mobile observability with crash detection and performance metrics—accepting that it is a newer package (v0.1.6) with partial iOS crash coverage.

### Additional Strong Open-Source Options

- **OpenTelemetry Mobile SDKs** — Vendor-neutral instrumentation for mobile apps—captures traces, metrics, and logs, exporting via OTLP to any backend. **Best for**: teams wanting to build custom mobile observability on open standards—accepting that mobile-specific features (crash symbolication, ANR detection) require additional tooling.
- **Embrace OpenTelemetry SDK** — Embrace's mobile SDK is built on OpenTelemetry, enabling composable observability where user telemetry flows into backends like Honeycomb as standard enriched data. **Best for**: teams wanting OpenTelemetry-native mobile RUM with the option to connect to Honeycomb or other OTLP-compatible backends.

**Frameworks for building custom systems**: For **Flutter apps needing OpenTelemetry-native crash detection and performance metrics**, **scout_flutter** provides auto-capture of taps, navigation, crashes, ANRs, and network requests—exporting via OTLP to any endpoint. For **mobile RUM connected to backend traces through OpenTelemetry**, **Embrace** provides mobile-first observability that flows into Honeycomb as standard enriched data. For **teams wanting to build custom mobile observability on open standards**, **OpenTelemetry Mobile SDKs** provide vendor-neutral instrumentation—accepting that crash symbolication and ANR detection require additional tooling. **No open-source project matches Crashlytics' free realtime crash grouping** or **Sentry's Session Replay and Profiling**—those are commercial platform capabilities.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Crash reporting vs. RUM vs. AI-assisted observability are distinct**: **Firebase Crashlytics** and **Bugsnag** are **crash/error reporting** tools—they group crashes and provide diagnostic context. **Sentry**, **Datadog Mobile RUM**, and **New Relic Mobile** are **full RUM platforms**—they add performance tracing, session data, and user journey analytics. **Instabug** adds **AI-assisted issue detection and resolution**—on-device models detect silent issues and SmartResolve suggests code fixes. These solve different problems and are often combined.
- **Mobile observability has unique constraints**: The OpenTelemetry SDKs for Java and Swift are built for server-side apps—heavy instrumentation on the mobile main UI thread can cause jank, frozen frames, and ANRs. Mobile telemetry also arrives **delayed and out-of-order**—data from minutes or days ago may suddenly appear when devices reconnect. Backend systems not set up for delayed data may need significant changes.
- **scout_flutter is v0.1.6 with partial iOS crash coverage**: It auto-captures Flutter errors, JVM/NSException crashes, and native signal crashes on Android—but iOS crash detection is **partial** (native signal crashes not fully covered). Evaluate against your platform requirements.
- **Dynatrace crash reporting has timing caveats**: Crash details are sent immediately after crash—but in some cases the app must be **reopened within 10 minutes** for the report to send. The **debug option in Visual Studio** catches crashes and prevents reporting to Dynatrace.
- **Instabug's AI features are commercial differentiators**: SmartResolve 2.0 and on-device AI models for silent issue detection are not available in open-source alternatives—they are Instabug's proprietary advantage.
- **Embrace's full value requires Honeycomb**: The strategic partnership connects mobile RUM to backend observability—but the composable observability story depends on Honeycomb as the backend. Without Honeycomb, Embrace still provides mobile RUM, but the cross-signal correlation is not realized.

---

**Made for mobile engineers, SREs, and product teams evaluating mobile app observability and crash reporting infrastructure.**  
Let's make mobile observability choices more open, constraint-aware, and honestly scoped.
