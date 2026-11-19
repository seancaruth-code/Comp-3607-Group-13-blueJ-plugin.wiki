## Project purpose

The BlueJ Telemetry Plugin observes supported events during a BlueJ programming session and turns the available event metadata into session reports. It is intended to make project, class, compilation, editor, method-signature, and method-invocation activity easier to review.

The plugin records event metadata and estimated editor intervals. It does not capture source-code contents, physical keystrokes, mouse movement, or keyboard focus. Measurements that BlueJ does not provide are reported as unavailable rather than invented.

## Project Scope

The plugin will track project and class activities, including opening, closing, discovery, modification, renaming and removal where supported. It will record compilation results, compilation times, syntax errors and their frequency, as well as available program execution information. The plugin will monitor document-edit activity and the time between edits to estimate active and idle periods using a 30-second inactivity threshold. Events will be collected through BlueJ's Extensions API and document listeners. Individual keystrokes, mouse activity and time spent away from BlueJ will not be measured. Execution duration and exception messages will also remain unavailable where they cannot be reliably obtained through the supported API.
The plugin will generate JSON and PDF reports containing session information, compilation statistics, average compilation time, syntax error frequency, execution results, editing activity and class and method progression. The PDF report will include visual and tabular summaries showing active versus idle time, compilation error frequency, and the chronological progression of class and method activities. The report will also identify unclassified or unavailable measurements rather than presenting them as confirmed activity. There is no fixed page-count requirement; the report length will depend on the available session data.The plugin will integrate with BlueJ using its Extensions API and collect telemetry events as they occur to minimise disruption to the user's coding experience. Events will be stored in memory during each session and processed to calculate relevant statistics. The plugin will support automatic JSON and PDF report generation when a session ends, as well as manual export options that allow users to generate either report while a session is active. The implementation will use the Observer, Factory Method and Strategy design patterns to support event collection, event creation and interchangeable export operations.

## Project objectives

1. Integrate with BlueJ 6.0.1 through its extension and listener APIs.
2. Collect timestamped project, class, compilation, editor, execution, and method-signature events where supported.
3. Separate event creation, notification, storage, statistics, and report generation.
4. Estimate active and idle editor intervals using document-replacement timing and a configurable idle threshold.
5. Generate automatic JSON and PDF session reports when the extension terminates normally and session events have been collected.
6. Provide manual JSON and PDF report export commands in the BlueJ Tools menu.