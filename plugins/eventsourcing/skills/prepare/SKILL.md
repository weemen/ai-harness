---
name: prepare
description: Prepare an event-sourced application specification by copying the spec_app.md template to the current working directory and instructing the user to fill it in before proceeding. Use when preparing or starting a new event-sourced application.
---

# prepare

Prepares a new event-sourced application specification by copying the `spec_app.md` template into the user's current working directory.

## Purpose

Sets up the specification document (`spec_app.md`) required to define the architecture, domain entities, commands, events, and projections for an event-sourced application before building.

## Process

1. **Locate the template**:
   - Locate `spec_app.md` from the plugin references at `${CLAUDE_PLUGIN_ROOT}/skills/prepare/references/spec_app.md` (or `${CLAUDE_PLUGIN_ROOT}/references/spec_app.md`).

2. **Copy to current working directory**:
   - Check if `spec_app.md` already exists in the user's current working directory (`./spec_app.md`).
   - If it already exists, warn the user and ask for confirmation before overwriting, or preserve existing content if requested.
   - If it does not exist, copy `spec_app.md` into the current working directory (`./spec_app.md`).

3. **Instruct the user**:
   - Inform the user that `spec_app.md` has been placed in their current directory.
   - Instruct the user that they must fill in `spec_app.md` before continuing to the build step.
   - Guide the user through the sections to complete in `spec_app.md`:
     - **Scala / Java Information**: Target Scala (e.g., 3.x) and JVM versions.
     - **Basic Information**: Application name, namespace, incoming interface (gRPC / HTTP), SDK generation settings.
     - **Domain Information**: Entity definitions, commands, conversion requirements, and corresponding events.
     - **Projections**: Projection names, storage types (Postgres, Kafka, Integration), and field/event mappings.

4. **Next Steps**:
   - Once the user has completed filling in `spec_app.md`, they can proceed to the `validate` skill to verify the specification, followed by the `build` skill to generate the application.
