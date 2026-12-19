# Step 2: Building the HTTP Interface

## Purpose
Build RESTful HTTP endpoints using Pekko HTTP based on entity commands, and connect them to the event-sourced domain logic.

## Condition
Execute this step **only if** `External Incoming Interface` in `spec_app.md` has the value `http`. If not, skip this step.

## Inputs
- `spec_app.md` (sections: `Basic Information`, `Domain Information`)
- Domain logic from Step 1

## Process

1. **Read `spec_app.md`**:
   - Verify `External Incoming Interface` is `http`.
   - Read entity definitions, entity hierarchy, and commands from **Domain Information**.

2. **HTTP Routes with Pekko HTTP**:
   - Design RESTful HTTP routes mapped to domain commands for each entity:
     - Root resource collections: `POST /api/1/<entity-name>/<command>` (e.g., `POST /api/1/books/add` or `POST /api/1/books`)
     - Individual entity instance actions: `POST /api/1/<entity-name>/:id/<command>` (e.g., `POST /api/1/books/123/checkout`)
   - Handle payload serialization/deserialization (JSON) with appropriate validation and error responses.

3. **Wire Endpoints to Domain Logic**:
   - Connect incoming HTTP requests to the command processing pipeline built in Step 1.
   - Map domain success/failure responses (e.g., validation errors, event emission confirmations) to corresponding HTTP status codes (200 OK, 201 Created, 400 Bad Request, 404 Not Found, 422 Unprocessable Entity).

4. **Next Step**:
   - Once Step 2 is completed, **proceed directly to Step 5 (Projections)**, skipping Step 3 (gRPC) and Step 4 (SDK).
