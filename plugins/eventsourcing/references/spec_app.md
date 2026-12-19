# Eventsourcing Spec Document
This is a specification document for building eventsourced applications.

# Scala / Java Information
| Property  |  Value |
|-----------|--------|
|Scala version   | 3.x|
|JVM version   | 25.x  |

# Basic Information
| Property  |  Value | Comment | 
|-----------|--------|--------|
|Application name   |   | Name of the application |
|Namespace   | com.weemen  ||
|External Incoming Interface   | grpc  | Does your application accept incoming requests via gRPC or http? |
|Has SDK   | yes  | If yes proto files will be stored externally and SDK will be created |
|Has SDK languages  | scala  | comma separated list of languages, has SDK must have value yes|


# Domain Information
## Entity 1:
Entity: <your entity name here>
Does this entity belong to another entity (yes/no), if yes which one?: no
| Command  |  Requirement to convert to event | Event | Comment | 
| ---------|----------------------------------|-------|---------|

### Unique Data types for the properties of the Entity
| Property  |  Type |
| ---------|--------|

# Projections
Name: <Name of the projection here>
Type (Postgres, Kafka, Integration): Postgres
Entity: <your entity name here>

if type is Postgres:
| Event name | Event Property | Table name | Field name | Operation |
| ----------|----------------|------------|------------|-----------|

if type is Kafka or Integration:
| Event name |
| ----------|
