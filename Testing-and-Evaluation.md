# Testing and Evaluation

## Overview

JUnit 5 is used to perform automated testing of the BlueJ Telemetry Plugin.

Testing is intended to verify that the application's components operate correctly and that telemetry data is processed accurately.

## Testing Objectives

Testing will cover:

- Telemetry event creation.
- Event listener behavior.
- Telemetry data processing.
- JSON serialization.
- Report generation.
- Error handling.
- Integration with BlueJ where applicable.

## Running Tests

To execute the automated tests, run:

```bash
mvn test
```

To clean the project, execute the tests, and package the application:

```bash
mvn clean package
```

## Test Coverage

The project aims to achieve at least 75% code coverage, as specified by the project requirements.

Coverage results will be documented once the testing and coverage tools have been configured.

## Test Results

| Item | Verified value |
|---|---|
| Date of run | `2026-11-19` |
| Java version | `21.0.13` |
| Maven version | `3.10.0` |
| Command | `mvn '-Dbluej.installation=C:/Program Files/BlueJ' clean verify` |
| Tests run | `97` |
| Failures | `0` |
| Errors | `0` |
| Skipped | `0` |
| Build result | `BUILD SUCCESS` |
| Instruction coverage | `88.0%` |



