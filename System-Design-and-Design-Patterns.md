# System Design and Design Patterns

## Overview

The BlueJ Telemetry Plugin is designed using object-oriented principles and design patterns to promote maintainability, extensibility, and separation of responsibilities.

The system design documentation will include the overall class structure, relationships between classes, design pattern implementations, and the rationale for selecting each pattern.

## Overall class diagram

```mermaid
classDiagram
    class BlueJExtension
    class ObserverSubject
    class Observer
    class ObserverManager
    class CompilationStatistics
    class TelemetryEvent
    class TelemetryEventFactory
    class ExportStrategy
    class EventExporter
    class SessionReport
    class SessionStatistics
    class PdfReportGenerator
    class SessionJsonReportGenerator

    BlueJExtension --> ObserverSubject
    BlueJExtension --> ObserverManager
    BlueJExtension --> TelemetryEventFactory
    BlueJExtension --> SessionReport
    ObserverSubject --> Observer
    ObserverManager ..|> Observer
    CompilationStatistics ..|> Observer
    TelemetryEventFactory ..> TelemetryEvent
    EventExporter --> ExportStrategy
    SessionReport --> SessionStatistics
    PdfReportGenerator --> SessionReport
    SessionJsonReportGenerator --> SessionReport
```

## Implemented Design Patterns

## Observer pattern

**Implementation references:** `Observer.onEvent`; `ObserverSubject.addObserver`, `removeObserver`, and `notifyObservers`; `ObserverManager.onEvent`; and `CompilationStatistics.onEvent`. `BlueJExtension` publishes events through `ObserverSubject`.

**Code contributor(s):** Sean Caruth

```java
telemetrySubject.addObserver(observerManager);
telemetrySubject.addObserver(compilationStatistics);
telemetrySubject.notifyObservers(factory.createEvent());
```


```mermaid
classDiagram
    class Observer {
        <<interface>>
        onEvent(TelemetryEvent)
    }
    class ObserverSubject {
        addObserver(Observer)
        removeObserver(Observer)
        notifyObservers(TelemetryEvent)
    }
    class ObserverManager {
        onEvent(TelemetryEvent)
        getEvents()
    }
    class CompilationStatistics {
        onEvent(TelemetryEvent)
        getErrorFrequency()
    }
    ObserverSubject o--> Observer : notifies
    ObserverManager ..|> Observer
    CompilationStatistics ..|> Observer
```

**Purpose:** Allow telemetry listeners to receive notifications when events occur.

The Observer pattern may be used to separate event generation from event processing. This allows different components to respond to telemetry events without requiring the event source to directly depend on each component.

**Expected benefit:**
- Reduces coupling between event sources and listeners.
- Supports adding new telemetry listeners.
- Separates event detection from event processing.

### Factory Pattern
## Factory Method pattern

**Implementation references:** abstract `TelemetryEventFactory.createEvent`, overridden by `CompilationEventFactory`, `ClassEventFactory`, `EditorEventFactory`, `ExecutionEventFactory`, and `ProjectEventFactory`.

**Code contributor(s):** Sean Caruth

```java
TelemetryEventFactory factory =
    new CompilationEventFactory(false, 350L, "Missing semicolon");
TelemetryEvent event = factory.createEvent();
```

```mermaid
classDiagram
    TelemetryEventFactory <|-- CompilationEventFactory
    TelemetryEventFactory <|-- ClassEventFactory
    TelemetryEventFactory <|-- EditorEventFactory
    TelemetryEventFactory <|-- ExecutionEventFactory
    TelemetryEventFactory <|-- ProjectEventFactory
    TelemetryEventFactory ..> TelemetryEvent : createEvent()
```

**Purpose:** Create telemetry event objects.

A factory may be used to centralize the creation of telemetry events, allowing event objects to be created consistently without requiring the calling code to know the details of their construction.

**Expected benefit:**
- Centralizes object creation.
- Reduces repeated construction logic.
- Supports different telemetry event types.

## Strategy pattern

**Implementation references:** `ExportStrategy.export` and `getFileExtension`; `EventExporter.setStrategy`, `getStrategy`, `export`, and `exportToFile`; `JsonExportStrategy`, `CsvExportStrategy`, and `TextExportStrategy`.

**Code contributor(s):** Elijah Taylor

```java
EventExporter exporter = new EventExporter(new JsonExportStrategy());
String json = exporter.export(events);
exporter.setStrategy(new CsvExportStrategy());
```

```mermaid
classDiagram
    class ExportStrategy {
        <<interface>>
        export(List~TelemetryEvent~)
        getFileExtension()
    }
    class EventExporter
    class JsonExportStrategy
    class CsvExportStrategy
    class TextExportStrategy
    EventExporter --> ExportStrategy : active strategy
    JsonExportStrategy ..|> ExportStrategy
    CsvExportStrategy ..|> ExportStrategy
    TextExportStrategy ..|> ExportStrategy
```

**Purpose:** Support interchangeable approaches to processing or generating reports.

The Strategy pattern may be used to separate different report-generation or telemetry-processing approaches into individual implementations.

**Expected benefit:**
- Makes processing logic easier to extend.
- Allows implementations to be changed without modifying the code that uses them.
- Reduces large conditional statements.

