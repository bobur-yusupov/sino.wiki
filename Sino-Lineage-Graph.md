## The Design Philosophy: "Chain of Custody"
In system engineering, **Lineage** is the ability to trace a data point back to its origin. For **Sino**, this means knowing:
- Which version of the raw sensor data was used?
- Which mathematical formula (Primitive) was applied?
- Which specific version of the system (API Version) processed it?

## 2. The Lineage Database Schema (PostgreSQL)
We use a relational structure to represent the Directed Acyclic Graph (DAG). This allows us to perform "Recursive Queries" to find the entire history of a pendulum experiment in a single call.

### A. The Core Tables
#### `tenants` (Multi-tenant Root)
- `id`: UUID (PK)
- `org_name`: String (e.g., "ELTE Physics")
- `created_at`: Timestamp

#### `projects` (The Playground)
- `id`: UUID (PK)
- `tenant_id`: UUID (FK)
- `name`: String
- `state_json`: JSONB (Stores the current layout of the nodes in the UI)

#### `executions` (The Record of Work)
Every time a user hits "Run", a new execution record is born.
- `id`: UUID (PK)
- `project_id`: UUID (FK)
- `dsl_snapshot`: JSONB (The exact version of the Pipeline DSL used for this run)
- `status`: Enum (PENDING, RUNNING, COMPLETED, FAILED)

#### `data_nodes` (The Lineage Heart)
This table maps the physical files in MinIO to the logical nodes in the DSL.
- `id`: UUID (Primary Key)
- `execution_id`: UUID (FK)
- `node_id`: String (The ID of the node in the UI/DSL)
- `object_hash`: String (The SHA-256 key in MinIO)
- `parent_hashes`: Array[String] (The hashes of the input files used for this calculation)
- `dimensions`: IntArray (The Dimension Vector [L, M, T...])

###  3. Engineering the "Lineage Link"
The "Magic" happens in the relationship between `object_hash` and `parent_hashes`.
1. **Input**: A student uploads `raw_data_01.csv` (Hash: `AAA`).
2. **Processing**: The worker calculates Velocity. The result is `velocity.parquet` (Hash: `BBB`).
3. **The Record**: A row is created in `data_nodes` where `object_hash = BBB` and `parent_hashes = [AAA]`.

**The Result**: If you want to know if a result is valid, you perform a Traceback. The system looks at BBB, sees its parent is AAA, and checks if AAA has ever been modified or corrupted. Because our storage is Immutable, the answer is always "No."

## 4. SaaS Isolation: Row-Level Security (RLS)
To prevent "Tenant Leaking", we apply a global filter.
**The Engineering Rule**: Every query to the Lineage Graph must include the `tenant_id`.

