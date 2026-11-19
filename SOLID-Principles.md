# SOLID Principles

## Overview

The BlueJ Telemetry Plugin follows SOLID principles to improve the maintainability, flexibility, and organization of the codebase.

## Single Responsibility Principle (SRP)

Each class should have one primary responsibility.

For example, telemetry collection, JSON serialization, and PDF report generation should be handled by separate components rather than placing all functionality in a single class.

## Open/Closed Principle (OCP)

Classes should be designed to allow new functionality to be added without requiring unnecessary modifications to existing code.

For example, additional telemetry event types should be supported without requiring extensive changes to existing event-processing logic.

## Liskov Substitution Principle (LSP)

Implementations of interfaces or parent classes should be usable wherever the parent type is expected without breaking the system's behavior.

For example, Concrete export strategies implement the same ExportStrategy interface and can be substituted where that interface is expected

## Interface Segregation Principle (ISP)

Interfaces should be designed around the functionality required by their users.

Components should not be required to implement methods they do not need.

For example, Observer and ExportStrategy are small interfaces with focused responsibilities.

## Dependency Inversion Principle (DIP)

High-level components should depend on abstractions rather than directly depending on low-level implementations.

For example, telemetry-processing components may depend on event-processing interfaces rather than specific concrete classes.

