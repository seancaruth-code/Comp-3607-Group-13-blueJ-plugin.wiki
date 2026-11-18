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

The test results, including the number of tests executed, passed tests, failed tests, and coverage percentage, will be documented here.

## Evaluation

The plugin will be evaluated through automated unit testing and practical testing within BlueJ.

Testing will verify that telemetry information is collected correctly and that the expected outputs are generated.
