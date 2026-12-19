---
name: validate
description: Validate an event-sourced application specification document (spec_app.md) against schema, naming conventions, and domain rules before building. Use when verifying spec_app.md.
---

# validate

Validates the event-sourced application specification file (`spec_app.md`) in the current working directory to ensure it is complete, consistent, and ready for code generation.

## Purpose

Performs a thorough, multi-step validation of `spec_app.md` before invoking the `build` skill. It validates the entire document across all sections, collects all issues or auto-fixes (renames), and presents a consolidated report to the user.

---

## Process

### Pre-check: File Existence

1. Look for `spec_app.md` in the current working directory where this skill is called (`./spec_app.md`).
2. **If `spec_app.md` does not exist:**
   - Fail immediately.
   - Instruct the user: *"File `spec_app.md` not found in current directory. Please run the `eventsourcing:prepare` skill first to generate `spec_app.md` and fill in the required sections before validating."*
   - Stop execution.
3. **If `spec_app.md` exists:**
   - Proceed to validate the entire file through all validation steps below before reporting back to the user. Collect all errors, warnings, and suggested renames.

---

### Step 1: Validate "Scala / Java Information"

Validate the **Scala / Java Information** table:

1. **Scala version**:
   - Must exist and not be empty.
   - A value of `3.x` means the latest version of Scala 3 (valid).
   - Specific version numbers (e.g., `3.3.4`, `3.4.x`) are also valid.
2. **JVM version**:
   - Must exist and not be empty.
   - A value of `25.x` means the latest version of JVM 25 (valid).
   - Specific version numbers (e.g., `21`, `21.x`, `17`, `25`) are also valid.

---

### Step 2: Validate "Basic Information"

Validate the **Basic Information** table properties:

1. **Application name**:
   - Cannot be empty.
   - Must be all lowercase (e.g., `library-service`, `ordermanager`).
   - *Auto-fix*: If the application name contains uppercase characters, convert it to lowercase and record the proposed rename for user confirmation.
2. **Namespace**:
   - Cannot be empty.
   - Must follow Scala namespace and package naming conventions (all lowercase, dot-separated identifiers).
   - Formal naming convention: `<top-level-domain>.<domain-name>.<project-name>.<module-name>` (e.g., `com.weemen.library.core`).
3. **External Incoming Interface**:
   - Cannot be empty.
   - Must be either `grpc` or `http` (case-insensitive).
4. **Has SDK**:
   - Must be either `yes` or `no` (case-insensitive).
5. **Has SDK languages**:
   - **If `Has SDK` is `yes`**: Value cannot be empty. Must be a comma-separated list of recognized programming languages (e.g., `scala`, `python`, `php`, `typescript`, `go`, `java`) that support the selected `External Incoming Interface` (gRPC or HTTP).
   - **If `Has SDK` is `no`**: This field is ignored and validation passes.

---

### Step 3: Validate "Domain Information"

Validate the **Domain Information** section:

1. **Entity Presence**:
   - If there are no entities defined under `Domain Information`, record a failure for Step 3: *"No entities defined in Domain Information. At least one entity is required."* and proceed to Step 4.
2. **For Each Entity**:
   - **Entity Name (`Entity: <name>`)**:
     - Must not be empty.
     - Must follow Scala 3 class naming conventions (PascalCase / UpperCamelCase, e.g., `Book`, `Order`, `UserProfile`).
     - *Auto-fix*: If not in PascalCase, propose a corrected Scala class name and record the rename for user confirmation.
   - **Entity Hierarchy (`Does this entity belong to another entity (yes/no), if yes which one?:`)**:
     - Cannot be empty.
     - If `no`: Valid root entity.
     - If `yes <EntityName>` or `<EntityName>`: Validate that `<EntityName>` exists as a defined entity within `spec_app.md`.
   - **Entity Commands & Events Table**:
     - **Command**:
       - Must be in present tense action form.
       - Must follow the format: `CommandName(attr1, attr2, ...)` (e.g., `AddBook(title, isbn, author)` or `CreateOrder(orderId, customerId)`).
     - **Requirement to convert to event**:
       - Must describe the validation / business requirements to convert the command to an event (e.g., `"title: cannot be empty, isbn: cannot be empty"`).
     - **Event**:
       - Must be the past-tense event corresponding to the command on the same row (e.g., `BookAdded` for `AddBook`, `OrderCreated` for `CreateOrder`).
     - **Comment**:
       - Informational only; discard and skip validation.

---

### Step 4: Validate "Projections"

Validate the **Projections** section:

1. **Optional Projections**:
   - Projections can be empty or omitted (they may be delivered later). If no projections are specified, Step 4 passes.
2. **If Projections are Specified**:
   - For each projection defined:
     - **Name (`Name: <name>`)**:
       - Cannot be empty.
       - Must follow Scala class naming conventions (PascalCase / UpperCamelCase, e.g., `BookCatalogProjection`).
       - *Auto-fix*: Propose renaming to PascalCase if needed and record for user confirmation.
     - **Type (`Type (Postgres, Kafka, Integration):`)**:
       - Must be one of: `Postgres`, `Kafka`, or `Integration`.
     - **Entity (`Entity: <name>`)**:
       - Cannot be empty.
       - Must reference an entity defined under `Domain Information`.
       - Must follow Scala class naming conventions.
     - **Projection Fields & Event Mapping**:
       - **If `Type` is `Postgres`**:
         - Validate table columns:
           - `Event name`: Cannot be empty. Must match an event defined for the target entity under Domain Information.
           - `Event Property`: Cannot be empty. Must specify the property/attribute from the event.
           - `Table name`: Cannot be empty. Target projection database table name.
           - `Field name`: Cannot be empty. Target column name in the projection table.
           - `Operation`: Must be one of `INSERT`, `UPDATE`, or `DELETE`.
       - **If `Type` is `Kafka` or `Integration`**:
         - Validate table entries:
           - `Event name`: Cannot be empty. Must match an event defined for the target entity under Domain Information.

---

### Step 5: Reporting Results

Validate the entire document first before presenting results.

1. **If Validation Succeeded**:
   - Report that `spec_app.md` is valid and ready for the `build` skill.
   - **If any values were auto-formatted / renamed** (e.g., application name converted to lowercase, entity or projection names converted to PascalCase):
     - Clearly list all proposed changes.
     - **Ask the user for explicit confirmation** before applying updates to `spec_app.md`.
2. **If Validation Failed**:
   - Present a clear, structured list of all failures categorized by validation step:
     - `Step 1: Scala / Java Information`
     - `Step 2: Basic Information`
     - `Step 3: Domain Information`
     - `Step 4: Projections`
   - For each failure, provide actionable instructions on how to fix it in `spec_app.md`.
