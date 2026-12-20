# Step 4: Building the SDK

## Purpose
Generate client SDK libraries in target programming languages using protobuf contracts defined in Step 3 for external consumption.

## Condition
Execute this step **only if** `Has SDK` in `spec_app.md` has the value `yes`. If `Has SDK` is `no`, skip this step and proceed to Step 5.

## Inputs
- `spec_app.md` (sections: `Basic Information` -> `Application name`, `Has SDK`, `Has SDK languages`)
- Protobuf files generated in Step 3 (`<Application name>-lib/<Application name>-protobuf/src/main/protobuf/*.proto`)

## Process

1. **Read `spec_app.md`**:
   - Extract `Application name` from **Basic Information**.
   - Extract the list of target languages from `Has SDK languages` (e.g., `scala`, `python`, `php`, `typescript`, `go`).

2. **For Each Target Language in `Has SDK languages`**:
   - Create a dedicated, independently buildable SDK project in the workspace root, separate from the main application and library builds:
     `<application-name>-<programming-language>-SDK` (e.g., `library-service-scala-SDK`, `library-service-python-SDK`).
   - Use the `.proto` files created in Step 3 (`<Application name>-lib/<Application name>-protobuf/src/main/protobuf/<entity_name>.proto`, relative to the workspace root) as the contract source. Configure generation paths explicitly and document the prerequisite; do not make the SDK a subproject of the library.
   - Set up the package / project manifest for the target language:
     - **Scala**: its own `build.sbt`, `project/build.properties`, and required `project/plugins.sbt`, with ScalaPB and gRPC runtime dependencies.
     - **Python**: `pyproject.toml` / `setup.py` with `grpcio` and `protobuf` tools.
     - **TypeScript / Node**: `package.json` with `@grpc/grpc-js` and `protobufjs` or `@protobuf-ts`.
     - **PHP**: `composer.json` with `grpc/grpc` and `google/protobuf`.
     - **Go**: `go.mod` with `google.golang.org/grpc` and `google.golang.org/protobuf`.
   - Compile/generate client stub classes and type definitions from the `.proto` files.
   - Provide a convenient client wrapper class providing ergonomic, typed methods for all service commands.
   - Include a README with independent build and installation instructions, any contract or locally published library prerequisites, and client usage examples.
