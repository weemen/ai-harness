# Step 5: Building Projections

## Purpose
Build event projections (read-models, event streaming, integrations) that consume entity events and update target storage or message brokers.

## Condition
Execute this step **only if** there are projections defined in `spec_app.md` under the `Projections` section. If no projections are specified, skip to Step 6.

## Inputs
- `spec_app.md` (section: `Projections`)
- Domain events emitted by entities built in Step 1

## Process

1. **Read `spec_app.md`**:
   - Inspect the `Projections` section.
   - For each projection defined, extract:
     - `Name`: Name of the projection (PascalCase).
     - `Type`: Target storage/streaming type (`Postgres`, `Kafka`, or `Integration`).
     - `Entity`: Target entity emitting events consumed by this projection.
     - Event mapping table / list.

2. **Build Projection Handler**:
   - Create a projection handler class named `<Name>` (or `<Name>Projection`) listening to the event journal/stream for `<Entity>`.
   - Setup Pekko Projection / FS2 consumer stream subscribing to the entity's event tag or persistence ID stream.

3. **Handle by Projection Type**:

   ### A. If Type is `Postgres`:
   - Read the mapping table from `spec_app.md`:
     `| Event name | Event Property | Table name | Field name | Operation |`
   - Create a database repository interface and implementation for `<Table name>` (e.g., using Doobie, Skunk, or Slick).
   - For each mapped event:
     - Create a handler method matching `Operation` (`INSERT`, `UPDATE`, or `DELETE`).
     - Map `Event Property` fields to database column `Field name`.
     - Execute the SQL statement within the projection's transactional envelope / offset tracking.

   ### B. If Type is `Kafka`:
   - Read the mapped event list from `spec_app.md`: `| Event name |`
   - Configure a Kafka producer for the projection (e.g., using Pekko Connectors Kafka or FS2 Kafka).
   - For each listed event:
     - Serialize the event payload into JSON (e.g., using Circe).
     - Publish the JSON message to the designated Kafka topic.
     - Commit offset upon successful broker acknowledgement.

   ### C. If Type is `Integration`:
   - Do nothing for now (stub/placeholder for external integration hooks).

4. **Wrap-up**:
   - Register all created projections in the application bootstrap / supervisor tree.
   - Proceed to Step 6 to configure their infrastructure and migrations.
