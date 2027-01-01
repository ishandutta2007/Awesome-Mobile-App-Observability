![Awesome Mobile App Observability Banner](assets/banner.svg)

<p align="left">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 📱 Awesome Mobile App Observability

## Top Mobile App Observability, Crash Reporting & RUM Ecosystem

**Curated List of Mobile APM SaaS Platforms & Open-Source GitHub Projects**  
*Focused on iOS & Android Crash Reporting, Real User Monitoring (RUM), ANR Detection, Session Replay & OpenTelemetry Mobile Telemetry*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Mobile App Observability** across **iOS, Android, React Native, and Flutter**. These tools help mobile engineering and SRE teams understand what users actually experience on their devices—crashes, ANRs (Application Not Responding), slow renders, frozen frames, network latency, and session flows—so they can resolve stability and performance regressions before they drive uninstalls and poor app store reviews.

**Examples** include Sentry, Embrace, Firebase Crashlytics, Datadog Mobile RUM, New Relic Mobile, Bugsnag, Instabug, Dynatrace Mobile, AppDynamics, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **genuine open-source presence at the OpenTelemetry-native SDK layer**, though **managed crash aggregation and enterprise-scale symbolication remain commercial**. **scout_flutter** is the most complete open-source artifact surfaced—a Flutter package that auto-captures taps, navigation, errors, lifecycle, crashes, ANRs, performance metrics, network requests, and structured logs, exporting everything via OpenTelemetry to any OTLP endpoint. **Embrace** builds its mobile RUM on OpenTelemetry, enabling composable observability where user telemetry flows into backends like Honeycomb as standard enriched data. The gap versus SaaS is **managed crash grouping, symbolication pipelines, and enterprise support**—Sentry, Crashlytics, and Bugsnag provide hosted crash analysis with automatic deobfuscation, while open-source tools require you to operate the collection backend and symbolication service yourself.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## 📑 Table of Contents
- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⚠️ Disclaimer](#️-disclaimer)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)

## 📊 Sector Overview & Market Dynamics

The global mobile application performance monitoring (APM) and observability market is estimated at **$4.5B–$6.0B+ annually** (part of the broader ~$25B+ observability and APM sector), driven by mobile-first commerce, stricter app store vitals, and distributed microservices. The market is **moderately fragmented** with distinct tiers: hyperscalers (Firebase Crashlytics) dominate free crash reporting, enterprise APM suites (Datadog, Dynatrace, New Relic, AppDynamics) bundle mobile RUM into full-stack contracts, and specialized mobile-first platforms (Sentry, Embrace, Instabug, Bugsnag) compete on developer experience, OpenTelemetry composability, and AI-assisted diagnostics.

## ☁️ SaaS/Hosted Platforms

| Platform | Description | Pricing | Free Tier Limit | Company Size (Revenue / Valuation) | Best For |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **[Firebase Crashlytics](https://firebase.google.com/products/crashlytics)** | Lightweight, realtime crash reporter for Apple, Android, Web, Flutter, and Unity—intelligently groups crashes into issues with Google Analytics integration. | $0/mo (100% free product) | Unlimited crash reports and events on Spark & Blaze plans | $350B+ rev (Google / Alphabet) | Mobile teams in the Firebase ecosystem wanting free, realtime crash reporting |
| **[AppDynamics](https://www.appdynamics.com/)** | Mobile RUM with Controller integration—tracks registered mobile applications, health, sessions, crashes, and network request information. | Starts at $6/mo per CPU core (Infrastructure) / ~$33/core (APM) | 15-day free trial, full APM & RUM access | $53.8B rev (Cisco; $3.7B acq.) | AppDynamics customers wanting mobile RUM within their existing APM deployment |
| **[Datadog Mobile RUM](https://docs.datadoghq.com/real_user_monitoring/mobile_and_tv_monitoring/)** | Real User Monitoring with usage and deployment dashboards—tracks application usage, user journeys, crash rates, and mobile vitals by version. | Starts at $1.50 per 1,000 RUM sessions/mo | 14-day free trial (free tier covers up to 5 infra hosts, no RUM) | $2.7B ARR (~$45B market cap) | Datadog customers wanting mobile RUM correlated with backend traces and infrastructure metrics |
| **[Dynatrace Mobile](https://www.dynatrace.com/)** | Mobile RUM with auto-instrumentation via OneAgent (.NET MAUI, iOS, Android)—captures user actions, lifecycle events, and crashes. | Starts at $0.08/hr per 8 GiB host (Full-Stack) | 15-day free trial, full platform access | $1.7B ARR (~$16B market cap) | Dynatrace customers wanting mobile RUM integrated with their broader observability platform |
| **[New Relic Mobile](https://newrelic.com/)** | Mobile monitoring with React Native & Expo support—captures user interactions, session data across iOS and Android, distributed traces, and network latency. | Starts at $49/user/mo (Core) + $0.30–$0.40/GB | 100 GB data ingest/mo, 1 full-platform user, unlimited basic users | $950M+ rev ($6.5B acq. valuation) | Teams wanting mobile crash reporting and performance in the same platform as backend data |
| **[Sentry](https://sentry.io/)** | Error monitoring and performance tracing for mobile apps—captures crashes, non-fatal errors, traces, mobile vitals, Session Replay (Android 8.0+), and Profiling across iOS, Android, React Native, and Flutter. | Starts at $26/mo (Team, billed annually) | 1 user, 5,000 errors/mo, 5M spans/mo, 50 replays/mo (30-day retention) | $3B valuation (~$150M+ ARR) | Mobile teams wanting comprehensive error and performance monitoring with session replay and profiling |
| **[Bugsnag](https://www.bugsnag.com/)** | Error monitoring with deep diagnostic context—captures crashes, memory diagnostics, NDK/JVM thread states, iOS thermal kills, and network breadcrumbs. | Starts at $59/mo (Standard) | 7,500 events/mo, 14-day free trial on paid features | $400M+ rev (SmartBear) | Teams wanting deep diagnostic context for complex mobile errors |
| **[Embrace](https://embrace.io/)** | Mobile-first observability built on OpenTelemetry—combines mobile and web RUM with backend observability through a strategic partnership with Honeycomb. | Starts at ~$250/mo (MAU-based tiers) | 14-day free trial, full platform access upon request | ~$200M est. valuation ($65M+ funding) | Teams wanting mobile RUM connected to backend traces through OpenTelemetry and Honeycomb |
| **[Instabug](https://instabug.com/)** | AI-enabled mobile observability with SmartResolve 2.0—on-device AI detects silent issues and suggests code fixes directly via pull requests. | Starts at $149/mo (Basic) | Free plan for up to 1 app / limited MAU, 14-day trial | ~$100M+ valuation (~$15M+ est. rev) | Teams wanting AI-assisted issue detection and resolution beyond crash reporting |

## 🛠️ Open-Source GitHub Projects

- **[ACRA (Application Crash Reports for Android)](https://github.com/ACRA/acra)** [![GitHub_Stars](https://img.shields.io/github/stars/ACRA/acra?style=social&color=white)](https://github.com/ACRA/acra/stargazers)  
  Mature, open-source Android crash-reporting library that catches uncaught exceptions, gathers rich device/app context, and sends reports to any self-hosted backend (e.g., Acrarium). **Best for**: Android teams wanting full control over crash data without third-party SaaS lock-in.

- **[PLCrashReporter](https://github.com/microsoft/plcrashreporter)** [![GitHub_Stars](https://img.shields.io/github/stars/microsoft/plcrashreporter?style=social&color=white)](https://github.com/microsoft/plcrashreporter/stargazers)  
  Reliable, in-process live crash-reporting framework for iOS, macOS, and tvOS maintained by Microsoft. Uses public APIs and DWARF/compact unwind data for accurate thread backtraces and powers many commercial mobile error-monitoring SDKs. **Best for**: iOS/Apple teams building custom or in-house crash collection pipelines.

- **[Sentry Java / Android SDK](https://github.com/getsentry/sentry-java)** [![GitHub_Stars](https://img.shields.io/github/stars/getsentry/sentry-java?style=social&color=white)](https://github.com/getsentry/sentry-java/stargazers)  
  Official open-source Sentry SDK for Android, Java, and JVM—captures crashes, ANRs, performance traces, and breadcrumbs, and can export to self-hosted Sentry or compatible backends. **Best for**: Android teams using self-hosted Sentry or wanting battle-tested open-source instrumentation.

- **[Sentry Cocoa SDK](https://github.com/getsentry/sentry-cocoa)** [![GitHub_Stars](https://img.shields.io/github/stars/getsentry/sentry-cocoa?style=social&color=white)](https://github.com/getsentry/sentry-cocoa/stargazers)  
  Official open-source Sentry SDK for iOS, iPadOS, macOS, tvOS, watchOS, and visionOS—handles crash reporting, app start tracing, slow/frozen frames, and session replays. **Best for**: Apple platform teams using self-hosted Sentry.

- **[Chromium Crashpad](https://github.com/chromium/crashpad)** [![GitHub_Stars](https://img.shields.io/github/stars/chromium/crashpad?style=social&color=white)](https://github.com/chromium/crashpad/stargazers)  
  Google/Chromium's out-of-process client-side crash-reporting system (successor to Breakpad) for Android, macOS, Windows, and Linux. Captures post-mortem process states, memory, and stack traces with high fidelity. **Best for**: C/C++ and NDK-heavy mobile apps needing native crash dumps.

- **[OpenTelemetry Swift](https://github.com/open-telemetry/opentelemetry-swift)** [![GitHub_Stars](https://img.shields.io/github/stars/open-telemetry/opentelemetry-swift?style=social&color=white)](https://github.com/open-telemetry/opentelemetry-swift/stargazers)  
  Official OpenTelemetry API and SDK implementation for Swift and Apple platforms (iOS, macOS), supporting distributed traces, metrics, and logs via OTLP. **Best for**: iOS teams building vendor-neutral mobile observability on open standards.

- **[OpenTelemetry Android](https://github.com/open-telemetry/opentelemetry-android)** [![GitHub_Stars](https://img.shields.io/github/stars/open-telemetry/opentelemetry-android?style=social&color=white)](https://github.com/open-telemetry/opentelemetry-android/stargazers)  
  Official OpenTelemetry auto-instrumentation and Real User Monitoring (RUM) library for native Android apps—tracks lifecycle, ANRs, and network calls, exporting via OTLP. **Best for**: Android teams adopting vendor-neutral OpenTelemetry RUM.

- **[Embrace Apple SDK](https://github.com/embrace-io/embrace-apple-sdk)** [![GitHub_Stars](https://img.shields.io/github/stars/embrace-io/embrace-apple-sdk?style=social&color=white)](https://github.com/embrace-io/embrace-apple-sdk/stargazers)  
  Embrace's open-source, OpenTelemetry-native mobile SDK for iOS—enables composable observability where user telemetry flows into OTLP-compatible backends like Honeycomb. **Best for**: iOS teams wanting OpenTelemetry-native mobile RUM.

- **[scout_flutter](https://pub.dev/packages/scout_flutter)**  
  OpenTelemetry-native mobile observability for Flutter—auto-captures taps, navigation, errors, lifecycle, crashes, ANRs, performance metrics, network requests, and structured logs, exporting via OTLP to any endpoint. **Best for**: Flutter teams wanting OpenTelemetry-native mobile observability with crash detection and performance metrics (v0.1.6, partial iOS native signal coverage).

**Frameworks for building custom systems**: For **Flutter apps needing OpenTelemetry-native crash detection and performance metrics**, **scout_flutter** provides auto-capture of taps, navigation, crashes, ANRs, and network requests—exporting via OTLP to any endpoint. For **mobile RUM connected to backend traces through OpenTelemetry**, **Embrace** provides mobile-first observability that flows into Honeycomb as standard enriched data. For **teams wanting to build custom mobile observability on open standards**, **OpenTelemetry Mobile SDKs** provide vendor-neutral instrumentation—accepting that crash symbolication and ANR detection require additional tooling. **No open-source project matches Crashlytics' free realtime crash grouping** or **Sentry's Session Replay and Profiling**—those are commercial platform capabilities.

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Crash reporting vs. RUM vs. AI-assisted observability are distinct**: **Firebase Crashlytics** and **Bugsnag** are **crash/error reporting** tools—they group crashes and provide diagnostic context. **Sentry**, **Datadog Mobile RUM**, and **New Relic Mobile** are **full RUM platforms**—they add performance tracing, session data, and user journey analytics. **Instabug** adds **AI-assisted issue detection and resolution**—on-device models detect silent issues and SmartResolve suggests code fixes. These solve different problems and are often combined.
- **Mobile observability has unique constraints**: The OpenTelemetry SDKs for Java and Swift are built for server-side apps—heavy instrumentation on the mobile main UI thread can cause jank, frozen frames, and ANRs. Mobile telemetry also arrives **delayed and out-of-order**—data from minutes or days ago may suddenly appear when devices reconnect. Backend systems not set up for delayed data may need significant changes.
- **scout_flutter is v0.1.6 with partial iOS crash coverage**: It auto-captures Flutter errors, JVM/NSException crashes, and native signal crashes on Android—but iOS crash detection is **partial** (native signal crashes not fully covered). Evaluate against your platform requirements.
- **Dynatrace crash reporting has timing caveats**: Crash details are sent immediately after crash—but in some cases the app must be **reopened within 10 minutes** for the report to send. The **debug option in Visual Studio** catches crashes and prevents reporting to Dynatrace.
- **Instabug's AI features are commercial differentiators**: SmartResolve 2.0 and on-device AI models for silent issue detection are not available in open-source alternatives—they are Instabug's proprietary advantage.
- **Embrace's full value requires Honeycomb**: The strategic partnership connects mobile RUM to backend observability—but the composable observability story depends on Honeycomb as the backend. Without Honeycomb, Embrace still provides mobile RUM, but the cross-signal correlation is not realized.

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Mobile-App-Observability&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Mobile-App-Observability&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome Mobile App Observability**! If you found this curated list helpful, please **star**, **fork**, and **share** the repository with your team.

[![Sponsor](https://img.shields.io/badge/Sponsor-%E2%9D%A4-ea4aaa?style=for-the-badge&logo=github)](https://github.com/sponsors/ishandutta2007) — [Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)

**Made for mobile engineers, SREs, and product teams evaluating mobile app observability and crash reporting infrastructure.**  
Let's make mobile observability choices more open, constraint-aware, and honestly scoped.

## Star History

<a href="https://star-history.com/#ishandutta2007/Awesome-Mobile-App-Observability&Timeline" align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/ishandutta2007_Awesome-Mobile-App-Observability_growth.svg">
    <img alt="Star History Chart" src="assets/ishandutta2007_Awesome-Mobile-App-Observability_growth.svg">
  </picture>
</a>
