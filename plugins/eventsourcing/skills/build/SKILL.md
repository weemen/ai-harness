---
name: build
description: Build an event-sourced application based on spec_app.md specification using Pekko, Cats Effect, FS2, and gRPC/HTTP interfaces. Use when building or generating an event-sourced application from spec_app.md.
---

# build

Builds an event-sourced application from the specification document (`spec_app.md`) located in the current working directory.

## Purpose

Transforms an event-sourced application specification (`spec_app.md`) into a fully implemented, functional event-sourcing codebase with Pekko, Cats Effect, FS2, incoming interfaces (HTTP/gRPC), optional client SDKs, and read-model projections.

---

## Pre-conditions

### 1. Specification File Check
- Check if `spec_app.md` exists in the current working directory (`./spec_app.md`).
- **If `spec_app.md` does not exist:**
  - **Stop immediately.**
  - Inform the user: *"File `spec_app.md` not found in current directory. Please run `eventsourcing:prepare` first and complete the specification before building."*
  - Do not proceed further.

### 2. Specification Validation
- **If `spec_app.md` exists:**
  - Run the `eventsourcing:validate` skill (or perform the validation checks defined in `validate`).
  - **If validation fails:**
    - **Stop immediately.**
    - Report all validation errors categorized by step to the user.
    - Instruct the user to fix the errors in `spec_app.md` before re-running `build`.
    - Do not proceed further.
  - **If validation succeeds:**
    - If any automatic renamings or formatting adjustments were proposed, ensure user confirmation before proceeding.
    - Begin the build process below.

---

## Build Execution Flow

Detailed guidelines for each build step are maintained in dedicated reference files under `${CLAUDE_PLUGIN_ROOT}/skills/build/references/`. Load and apply each reference file at its respective step.

```
spec_app.md (validated)
       │
       ▼
[Step 1: Main Application (Pekko + Cats Effect + FS2)]
       │
       ├─────────────────────────────────┐
       ▼ (if Interface == "http")         ▼ (if Interface == "grpc")
[Step 2: HTTP Interface (Pekko HTTP)]   [Step 3: gRPC Interface (Protobuf Lib)]
       │                                  │
       │                                  ▼ (if Has SDK == "yes")
       │                                [Step 4: Client SDKs]
       │                                  │
       └────────────────┬─────────────────┘
                        │
                        ▼ (if Projections defined; otherwise skip)
[Step 5: Projections (Postgres / Kafka / Integration)]
                        │
                        ▼
[Step 6: Local Infrastructure (Postgres / Flyway / optional Kafka)]
                        │
                        ▼
               Build Complete
```

---

### Step 1: Building Main Application
- **Reference**: Read `${CLAUDE_PLUGIN_ROOT}/skills/build/references/step1-main-app.md`
- **Summary**:
  - Read `spec_app.md` to extract application name, namespace, Scala/JVM versions, and domain information.
  - Create a root workspace folder `<Application name>` and the independent main application project `app/<Application name>-main` with its own `build.sbt` and `project/` files; do not put the application build in the workspace root.
  - Keep the main application, protobuf library, and each SDK in separate project folders with their own build and project files; do not make them modules of a shared root build.
  - Configure Scala & JVM versions per `Scala / Java Information`.
  - Implement domain logic using **FS2, Cats, and Cats Effect**:
    - Define models, commands, events, state, and errors.
    - Root entities (`Does this entity belong to another entity: no`) act as Aggregate Roots.
    - Child entities (`Does this entity belong to another entity: yes <Parent>`): all commands must route through the parent entity (the child is not an aggregate root).
    - Implement command validation per `Requirement to convert to event`.
  - Write comprehensive unit tests for all domain logic and event transitions.

---

### Step 2: Building the HTTP Interface
- **Reference**: Read `${CLAUDE_PLUGIN_ROOT}/skills/build/references/step2-http-interface.md`
- **Condition**: Execute **only if** `External Incoming Interface` in `spec_app.md` is `http`. Otherwise, skip.
- **Summary**:
  - Build RESTful HTTP endpoints using Pekko HTTP mapped to entity commands (e.g., `POST /api/1/<entity>/<command>` or `POST /api/1/<entity>/:id/<command>`).
  - Wire HTTP request handlers to the domain command processing logic from Step 1.
  - **Transition**: When Step 2 is finished, **proceed directly to Step 5 (Projections)**, skipping Steps 3 and 4.

---

### Step 3: Building the gRPC Interface
- **Reference**: Read `${CLAUDE_PLUGIN_ROOT}/skills/build/references/step3-grpc-interface.md`
- **Condition**: Execute **only if** `External Incoming Interface` in `spec_app.md` is `grpc`. Otherwise, skip.
- **Summary**:
  - Create the independent protobuf library project `lib/<Application name>-protobuf` with its own `build.sbt` and `project/` files.
  - Create protobuf contracts: `lib/<Application name>-protobuf/src/main/protobuf/<entity>.proto` with request messages matching entity commands.
  - Publish the library locally and include it as a versioned dependency in `app/<Application name>-main`, building the library first.
  - Implement gRPC service handlers in the main application, wired to domain logic from Step 1.
  - Make gRPC server reflection configurable, enabled for local development and disabled by default otherwise.

---

### Step 4: Building the SDK
- **Reference**: Read `${CLAUDE_PLUGIN_ROOT}/skills/build/references/step4-sdk.md`
- **Condition**: Execute **only if** `Has SDK` in `spec_app.md` is `yes`. If `no`, skip and proceed to Step 5.
- **Summary**:
  - For each language listed in `Has SDK languages`, create an independent project folder `sdk/<application-name>-<programming-language>-SDK` with its own language-appropriate build and project files (including `build.sbt` and `project/` for Scala).
  - Use protobuf files created in Step 3 to generate client SDK stubs, typed client wrappers, and build configurations.

---

### Step 5: Building Projections
- **Reference**: Read `${CLAUDE_PLUGIN_ROOT}/skills/build/references/step5-projections.md`
- **Condition**: Execute **only if** projections are defined under `Projections` in `spec_app.md`. If none are defined, skip to Step 6.
- **Summary**:
  - For each projection defined:
    - Create a projection handler listening to events from the designated entity.
    - **Postgres**: Create repository and methods per event to `INSERT`, `UPDATE`, or `DELETE` mapped fields in the Postgres table.
    - **Kafka**: Create a Kafka producer, serialize listed events to JSON, and publish to Kafka topics.
    - **Integration**: Placeholder / no-op for now.

---

### Step 6: Local Infrastructure
- **Reference**: Read `${CLAUDE_PLUGIN_ROOT}/skills/build/references/step6-local-infrastructure.md`
- **Condition**: Always execute, including when there are no projections.
- **Summary**:
  - Generate Docker Compose services for Postgres and Flyway, and Kafka when a Kafka projection requires it.
  - Create versioned migrations for the selected persistence and projection storage, and configure all application and projection connections consistently.
  - Provide a `Makefile` to start and stop the local stack and verify migrations, application startup, and configured projections.