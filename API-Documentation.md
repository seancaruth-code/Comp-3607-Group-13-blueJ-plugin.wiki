# API Documentation

## Overview

The plugin is implemented using Java and the BlueJ Extensions API. The application is organized into classes responsible for telemetry collection, event processing, data storage, and report generation.

## Package Structure

Package | Responsibility |
|---|---|
| `bluej` | BlueJ extension integration |
| `events` | Telemetry event models |
| `factory` | Creation of telemetry event objects  |
| `observer` | Event distribution and history |
| `editor` | Active/idle interval estimation |
| `statistics` | Compilation statistics, success rates and error frequency |
| `report` | Session snapshots, report calculations and JSON/PDF generation |
| `strategy` | Interchangeable event export formats

## Session collection

`BlueJExtension` starts the telemetry session during `startup`, handles BlueJ callbacks, and publishes available telemetry events through `ObserverSubject`. `ObserverManager` stores event history. `buildSessionSnapshot` creates a `SessionReport`, which contains the event snapshot and derived `SessionStatistics`.

## Automatic JSON and PDF reports

On normal extension termination, `exportSessionReport` writes JSON and PDF reports when the session contains events. The default output directory is:

```text
<user-home>/bluej-telemetry
```

The `bluej.telemetry.output` system property can override this directory. Output names include the project name and a timestamp, for example:

```text
telemetry-My_Project-YYYYMMDD-HHmmss-SSS.json
telemetry-My_Project-YYYYMMDD-HHmmss-SSS.pdf
```

Abrupt termination can prevent automatic reports from being written. Manual menu exports are generated asynchronously.

## JSON session report

`SessionJsonReportGenerator.generate` writes session metadata, summary metrics, event counts, error frequency, class and method timelines, and the complete event list. The separate event-level `JsonExportStrategy` serializes telemetry events and escapes JSON control characters.

## PDF session report

`PdfReportGenerator.generate` uses PDFBox to create a multi-page report. The report can include:

- session overview and duration;
- active, idle, unclassified, and unavailable-away-time information;
- compilation totals, average compilation time, success rate, and error frequency;
- execution totals and failed runs;
- event counts;
- class progression and method progression.
