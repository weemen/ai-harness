# Step 3: Building the gRPC Interface

## Purpose
Define Protocol Buffers (protobuf) contracts, create the independent library project, and wire gRPC services to the event-sourced domain logic in the main application.

## Condition
Execute this step **only if** `External Incoming Interface` in `spec_app.md` has the value `grpc`. If not, skip this step.

## Inputs
- `spec_app.md` (sections: `Basic Information`, `Domain Information`)
- Domain logic from Step 1

## Process

1. **Read `spec_app.md`**:
   - Extract `Application name` and `Namespace` from **Basic Information**.
   - Read entity definitions and command parameters from **Domain Information**.

2. **Create Library Directory Structure**:
   - In the application root folder, create a library folder named `<Application name>-lib`.
   - Inside `<Application name>-lib`, create an independent project folder named `<Application name>-protobuf`, with its own `build.sbt`, `project/build.properties`, and required plugin configuration in `project/plugins.sbt`.
   - Create protobuf source path:
     `<Application name>-lib/<Application name>-protobuf/src/main/protobuf/`

3. **Define Protocol Buffers (`.proto`)**:
   - For each entity in **Domain Information**, create `<entity_name>.proto` under `<Application name>-lib/<Application name>-protobuf/src/main/protobuf/<entity_name>.proto`.
   - For each command in the entity table, define:
     - Request messages matching the command attributes (e.g., `AddBookRequest { string title = 1; string isbn = 2; string author = 3; }`).
     - Response messages (e.g., `AddBookResponse { string book_id = 1; ... }`).
     - Service definitions declaring RPC methods for each command.

4. **Include Protobuf Library in Main Application**:
   - Configure Pekko gRPC / ScalaPB in the protobuf project's own build to generate and package the service interfaces and message classes, with compatible Scala and JVM versions.
   - Give the library stable artifact coordinates and a version; publish it to the local repository before building the main application, and declare that versioned artifact in the main application's own `build.sbt`. Do not use a shared multi-module build or a source-directory dependency.
   - Document the library-first build and local publishing commands so the application can be built independently after its dependency is published.

5. **Implement gRPC Service & Wire to Domain Logic**:
   - In `<Application name>-main`, implement the generated gRPC service handlers.
   - Forward gRPC requests into the domain command processing logic built in Step 1.
   - Return appropriate gRPC status codes (OK, INVALID_ARGUMENT, NOT_FOUND, ALREADY_EXISTS, INTERNAL) based on command execution and validation outcomes.

6. **Configure and verify server reflection**:
   - Add a boolean application setting `grpc.reflection.enabled`, overridable via `GRPC_REFLECTION_ENABLED`. Default it to `false`; enable it explicitly in the local development Compose configuration.
   - When enabled, register the reflection service on the same gRPC server and port as the application services, using dependencies compatible with the generated Pekko gRPC / ScalaPB stack. When disabled, do not register it. Expose all generated service descriptors through reflection.
   - Document the setting, local default, override, and the security implications of exposing service metadata; do not enable reflection in production by default.
   - Add an integration test that starts the server with reflection enabled and verifies service discovery and descriptors, and another that confirms reflection is unavailable when disabled. Verify normal RPCs work in both configurations.
