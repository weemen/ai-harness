# Step 1: Building Main Application

## Purpose
Build the base event-sourced main application using Apache Pekko, Scala, JVM, FS2, Cats, and Cats Effect.

## Inputs
- `spec_app.md` (sections: `Basic Information`, `Scala / Java Information`, `Domain Information`)

## Process

1. **Read `spec_app.md`**:
   - Extract `Application name` from **Basic Information**.
   - Extract `Namespace` from **Basic Information**.
   - Extract target `Scala version` and `JVM version` from **Scala / Java Information** (e.g., Scala 3.x, JVM 25.x).
   - Extract entities, commands, events, and validation requirements from **Domain Information**.

2. **Directory Structure**:
   - Create the root project folder named `<Application name>` (in lowercase).
   - Treat this root as a workspace, not a shared sbt build. Create the independent main application project at `app/<Application name>-main`, relative to the workspace root.
   - Inside `app/<Application name>-main`, set up its own standard Scala build structure (`build.sbt`, `project/build.properties`, any required `project/plugins.sbt`, `src/main/scala/...`, and `src/test/scala/...`). Do not place the application's build files or sources at the workspace root or directly under `app/`.
   - Place the protobuf library under `lib/` and all SDK projects under `sdk/`, each with its own build and project files, rather than subprojects in the main application's build. Create those projects only when applicable.

3. **Build Configuration & Toolchain**:
   - Configure Scala version and JVM compatibility per `Scala / Java Information`.
   - Add dependencies for:
     - Apache Pekko / Pekko Persistence for Event Sourcing
     - Cats & Cats Effect (e.g., `cats-core`, `cats-effect`)
     - FS2 (Functional Streams for Scala)
     - Test framework (e.g., MUnit, ScalaTest, or Weaver-test with Cats Effect support)

4. **Domain Logic Implementation**:
   - Implement domain models, commands, events, state, and domain errors inside the configured `Namespace`.
   - Use **Cats and Cats Effect** (`IO` or generic `F[_]: Async`) and **FS2** for pure functional domain workflows and stream processing.
   - **Entity Hierarchy & Aggregate Roots**:
     - Check `Does this entity belong to another entity (yes/no), if yes which one?` for each entity.
     - Root entities (where answer is `no`) act as Aggregate Roots and manage their own lifecycle and event streams.
     - Child entities (where answer is `yes <ParentEntity>`): all commands targeting a child entity must be routed through the parent entity (aggregate root) it belongs to. The child entity is **not** an aggregate root.
   - Implement command validation logic matching `Requirement to convert to event` before emitting corresponding events.
   - Implement event handlers updating entity state in response to emitted events.

5. **Unit Testing**:
   - Write comprehensive unit tests for all domain logic, commands, event transitions, validation rules, and error conditions.
   - Ensure 100% of domain validation rules and entity command-to-event conversions are covered by unit tests.
