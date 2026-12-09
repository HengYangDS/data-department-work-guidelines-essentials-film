# toolchain Specification

## Purpose

Declares the supported Python range once, so the manifest, the toolchain pin and every command agree
on the interpreter.

## Requirements

### Requirement: The repository declares one supported interpreter range

`pyproject.toml` SHALL declare the supported Python range once as `>=3.14,<3.15`, the Mise
toolchain SHALL pin one release inside it, and every task and gate SHALL run that interpreter. The
repository SHALL NOT support 3.15.

#### Scenario: The range and the pin agree

- **WHEN** the manifest's `requires-python` and the Mise `python` pin are read
- **THEN** the pin lies inside the range, and the range names 3.14 as its floor and excludes 3.15

#### Scenario: A task names another interpreter

- **WHEN** a task or a gate asks uv for an interpreter outside the declared range
- **THEN** the command fails instead of running on it
