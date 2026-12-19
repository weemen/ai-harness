# Step 3: Building the gRPC Interface

## Purpose
Define Protocol Buffers (protobuf) contracts, create the library module, and wire gRPC services to the event-sourced domain logic in the main application.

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
   - Inside `<Application name>-lib`, create a subfolder named `<Application name>-protobuf`.
   - Create protobuf source path:
     `<Application name>-lib/<Application name>-protobuf/src/main/protobuf/`

3. **Define Protocol Buffers (`.proto`)**:
   - For each entity in **Domain Information**, create `<entity_name>.proto` under `<Application name>-lib/<Application name>-protobuf/src/main/protobuf/<entity_name>.proto`.
   - For each command in the entity table, define:
     - Request messages matching the command attributes (e.g., `AddBookRequest { string title = 1; string isbn = 2; string author = 3; }`).
     - Response messages (e.g., `AddBookResponse { string book_id = 1; ... }`).
     - Service definitions declaring RPC methods for each command.

4. **Include Protobuf Library in Main Application**:
   - Configure project dependencies (e.g., in `build.sbt` or multi-module build) so that `<Application name>-main` depends on `<Application name>-lib` / `<Application name>-protobuf`.
   - Configure Pekko gRPC / ScalaPB plugin to generate gRPC service interfaces and message classes.

5. **Implement gRPC Service & Wire to Domain Logic**:
   - In `<Application name>-main`, implement the generated gRPC service handlers.
   - Forward gRPC requests into the domain command processing logic built in Step 1.
   - Return appropriate gRPC status codes (OK, INVALID_ARGUMENT, NOT_FOUND, ALREADY_EXISTS, INTERNAL) based on command execution and validation outcomes.
