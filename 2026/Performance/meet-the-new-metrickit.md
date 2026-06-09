# WWDC2026 — Meet the new MetricKit

**URL:** https://developer.apple.com/videos/play/wwdc2026/222/
**Topic:** Performance

---

## TL;DR
iOS 27 rebuilds MetricKit with a Swift-first async/await API, adds Metal frame rate metrics, memory exception diagnostics, and a new State Reporting framework that lets you segment performance data by app configuration.

---

## Key Takeaways
- MetricKit now uses `AsyncSequence` — iterate reports with `for await report in manager.metricReports`
- Reports contain `intervalEntries` with a `fullDayEntry` plus granular sub-day entries
- Metrics are grouped by `.memory`, `.cpu`, `.launch`, `.hang`, etc. and accessed via enum cases
- Diagnostic reports now include a `terminationCategory` field for crash triage
- iOS 27 adds **memory exception diagnostics** — a new diagnostic report type
- **State Reporting** framework lets you declare named domains/states so MetricKit aggregates data separately per configuration (e.g. "Reports" tab vs "Settings" tab)
- `@ReportableMetadata` macro enables structured, typed metadata attached to state transitions
- Reports can be JSON-encoded with `MetricReport.EncodingFormat.byStateReportingDomain` to split data server-side by state

---

## When to Use
- Use MetricKit in any production app to monitor real-world launch time, hangs, CPU, and memory — data you can't get from Instruments alone
- Add State Reporting when your app has distinct modes or configurations (e.g. different list sizes, feature flags, A/B variants) and you want per-state performance data rather than blended averages
- Use diagnostic reports whenever you need symbolicated crash/hang backtraces without requiring a user to file a report
- Use `terminationCategory` to quickly classify crash types in your backend pipeline

---

## Code-Level Details
- `MetricManager()` is the entry point; pass `enabledStateReportingDomains:` to opt into state-segmented reporting
- `manager.metricReports` and `manager.diagnosticReports` are `AsyncSequence` — no delegate pattern anymore
- `report.intervalEntries.fullDayEntry` gives the aggregated full-day snapshot
- `MetricReport.encodingFormatKey` is a `CodingUserInfoKey` set on `JSONEncoder.userInfo` to control output format
- `@ReportableMetadata` is a macro applied to a struct; its properties become the metadata schema
- `StateReporter.reporter(for:stableMetadata:)` takes the domain string and a metatype for typed metadata
- `reporter.reportTransition(to:stableMetadata:)` records a state change with associated metadata

---

## Swift Code Snippets

### Receiving Metric Reports with async/await
The new API replaces the delegate with an `AsyncSequence` — iterate daily metric reports in a `for await` loop.

```swift
import MetricKit

let manager = MetricManager()

for await report in manager.metricReports {
    processReport(report)
}
```

### Accessing Granular Memory Metrics
Reports expose `intervalEntries` for sub-day granularity; use `fullDayEntry` for the daily aggregate, or loop entries for finer slices.

```swift
for await report in manager.metricReports {
    for entry in report.intervalEntries {
        let memoryMetrics = entry.values.filter { $0.metricGroup == .memory }
        for metric in memoryMetrics {
            switch metric {
            case .peakMemory(let peak):
                processPeakMemory(peak)
            default:
                break
            }
        }
    }
}
```

### Receiving Diagnostic Reports
Diagnostic reports (crashes, hangs, memory exceptions) use the same `AsyncSequence` pattern as metric reports.

```swift
for await report in manager.diagnosticReports {
    switch report.result {
    case .crash(let crash):
        let backtrace = crash.callStackTree
        let category  = crash.terminationCategory  // new in iOS 27
        processCrash(backtrace: backtrace, category: category)
    case .hang(let hang):
        processHangDiagnostic(hang)
    default:
        break
    }
}
```

### State Reporting — Differentiating Tabs (Home vs Profile)
Declare one domain for the active tab dimension, then call `reportTransition` whenever the user switches tabs. MetricKit will bucket all metrics (memory, hangs, CPU) separately per tab instead of blending them.

```swift
import MetricKit
import StateReporting

// 1. One domain = one dimension to track (active tab)
let tabDomain = StateReportingDomain("com.myapp.activeTab")
let manager   = MetricManager(enabledStateReportingDomains: [tabDomain])
let tabReporter = StateReporter.reporter(for: tabDomain.rawValue)

// 2. In your SwiftUI TabView, report on every tab change
TabView(selection: $selectedTab) {
    HomeView().tabItem { Label("Home", systemImage: "house") }.tag("Home")
    ProfileView().tabItem { Label("Profile", systemImage: "person") }.tag("Profile")
}
.onChange(of: selectedTab) { newTab in
    tabReporter.reportTransition(to: newTab)
}
// Now a memory spike in Profile won't pollute Home's metrics
```

### Typed Metadata with @ReportableMetadata
Attach structured, type-safe metadata to a state transition using the `@ReportableMetadata` macro on a plain struct.

```swift
import StateReporting

@ReportableMetadata
struct ViewConfiguration {
    let listSize: String
    let isSorted: Bool
}

let reporter = StateReporter.reporter(
    for: domain.rawValue,
    stableMetadata: ViewConfiguration.self
)

reporter.reportTransition(
    to: "Reports",
    stableMetadata: ViewConfiguration(listSize: "large", isSorted: false)
)
```

### Encoding Reports Split by State Domain
Set `MetricReport.EncodingFormat.byStateReportingDomain` on the encoder to produce JSON segmented per state for server-side analysis.

```swift
for await report in manager.metricReports {
    let encoder = JSONEncoder()
    encoder.userInfo[MetricReport.encodingFormatKey] = MetricReport.EncodingFormat.byStateReportingDomain
    let jsonData = try encoder.encode(report)
    sendToServer(jsonData)
}
```
