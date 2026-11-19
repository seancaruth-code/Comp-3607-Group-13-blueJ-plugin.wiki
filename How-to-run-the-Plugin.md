# How to Run the Plugin

## Build the Project

Open a terminal in the project directory and execute:

```bash
mvn clean package
```

The generated JAR will be located in the `target` directory.

## Run Unit Tests

Execute:

```bash
mvn test
```

This runs the project's automated JUnit tests.

## Load the Extension in BlueJ

Once the plugin JAR has been generated:

1. Locate the generated JAR in the `target` directory.
2. Locate the appropriate BlueJ extension installation directory.
3. Copy the plugin JAR into the extension directory.
4. Restart BlueJ.
5. Open a BlueJ project and verify that the extension is loaded.

## Verify Functionality

Once the extension is loaded, verify that the telemetry functionality is operating correctly.

The expected functionality includes telemetry collection, JSON output generation, and report generation.

*Note: The final installation directory and loading instructions will be confirmed after the plugin has been successfully tested in BlueJ.*

## Manual export from BlueJ

Use **Tools > Telemetry Reports > Export JSON Report** or **Export PDF Report**. The file chooser appends `.json` or `.pdf` when the chosen filename does not already have the matching extension and reports success or failure through a dialog.
