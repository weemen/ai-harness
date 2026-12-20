# Step 6: Local Infrastructure

## Purpose
Provide a reproducible local Docker Compose stack for the generated application and its projections, with versioned database migrations and simple Make targets.

## Inputs
- `spec_app.md`, especially `Projections` and the specified JVM version
- The generated application's build, persistence plugin, configuration, bootstrap, and projection implementations

## Process

1. **Determine infrastructure needs**:
   - Always provide Postgres and Flyway. Include Kafka only when at least one Kafka projection is defined; Integration placeholders alone do not require it.
   - Inventory the actual event journal, snapshot store, projection offset store, Postgres read-model tables, and Kafka topics used by the generated code. Select and configure a Postgres-compatible Pekko persistence/query and projection implementation where needed, including its dependencies and supported schema; do not leave an in-memory journal in use for the local stack.

2. **Create versioned migrations**:
   - Add Flyway SQL migrations under a shared directory in the generated project. Include the correct schema for the exact versions of the selected journal, snapshot and offset implementations, plus every Postgres projection table, key, index and constraint required by its repository and event mappings.
   - Ensure migrations run against the same database and schema used by the application and projections. Use ordered, unique Flyway versions and avoid destructive startup initialization or modifying applied migrations.

3. **Generate the local stack**:
   - Add a Compose file at the project root with pinned compatible image versions for Postgres, Flyway, and, when needed, Kafka. Persist Postgres data in a named volume. Supply documented local-development credentials and allow overrides without committing real secrets.
   - Mount the migrations into Flyway and configure it to migrate the Postgres database. Wait for Postgres to become healthy before running Flyway; start the application and projections only after migration succeeds. Migration failure must prevent application startup and be visible to the user.
   - Containerize and start the generated application and any separately running projection processes, using the specified JVM version and the actual generated build and entry points. Use workspace-root build contexts and paths that include `app/` and, for gRPC, `lib/`; build and publish the separate protobuf library before building the application, including inside the container build environment. Register in-process projections once in the application bootstrap; do not start a duplicate projection worker.
   - If Kafka is needed, configure a working single-node local broker with appropriate container-network and host-advertised listeners, readiness checks, and topic creation or explicitly configured topic auto-creation. Ensure producers use the actual topic names and the broker is ready before they start.

4. **Wire configuration**:
   - Configure every application and projection process to use Compose service DNS names and container ports, matching database, schema, credentials, Kafka bootstrap servers, and topic names across Compose, migrations and code. Use environment-variable overrides and document distinct host connection addresses where host access is exposed; never use `localhost` for another container.
   - Expose the generated HTTP or gRPC interface and any documented host-access ports. Avoid port collisions, and document defaults and overrides.

5. **Add a `Makefile` and usage instructions**:
   - Provide `make start` to build and start the stack, including migrations and readiness ordering; `make stop` to stop it without deleting persisted data; and `make logs` to inspect service output. Make repeated starts safe, and document prerequisites, configuration, ports, and any separate explicit data-reset command.
   - Ensure commands work from the generated workspace root, respect independent project directories and library-first build order, and propagate build, migration, and startup failures rather than silently succeeding. Document commands to build and test each project independently.

6. **Verify the generated stack**:
   - Validate Compose configuration and run the relevant application and projection tests. Start the stack using `make start`, confirm Flyway completed and the application and each configured projection are running, and exercise an actual command/event through each applicable Postgres and Kafka projection. Verify the expected database row or Kafka message and confirm persistence across a stop/start.
   - Check the no-projection and non-Kafka configuration does not require Kafka. Report any unavailable Docker runtime, failed check, or unverified behavior explicitly rather than claiming success.