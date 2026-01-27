# Welcome to the System Design Page

## 1. The Core Architectural Pillars

We divide the system into three different "Planes":

| Plane | Responsibility | First Principle |
|-------|----------------|-----------------|
| Control Plane | Management & Logic | The "Brain" that knows the what and how, but does not do the work |
| Data Plane | Execution & Math | The "Muscle" that performs heavy computation in isolation |
| Persistence Plane | Truth & History | The "Memory" that stores immutable raw data and its lineage |

***

## 2. High-Level Blueprint (CNCF Native)

This design ensures that **Sino** is entirely cloud-agnostic and can run on any private server using standard CNCF components.

### A. The Entry Point (API Gateway & Ingress)

- **Role**: The "Air Traffic Controller". It validates incoming requests from the No-Code UI.
- **Design**: It translates user-drawn "nodes" into a **Directed Acyclic Graph (DAG)**.

### B. The Orchestrator (The Brain)

- **Role**: It receives the DAG and calculates the **Execution Path**.
- **Logic**: If the user connects "Filter A" -> "Math B" -> "Graph C," the Orchestrator determines that "Filter A" must finish before "Math B" starts.
- **Engineering Goal**: It manages the state of every project without ever touching the actual data files.

### C. The Message Bus (The Nervous System)
- **Role**: Decouples the Brain from the Muscle using **NATS**
- **Logic**: The Orchestrator pishes a "Tasl" (e.g., Run FFT on File X) into a queue. Any available worker can pick it up. This prevents the system from crashing if one service is slow.

### D. The Worker Pool (The Scalable Muscle)
- **Role**: Ephemeral Kubernetes Pods that wake up, do the math, and die.
- **Design**: Each worker is a specialized microservice (e.g., a "Physics-Worker"). It pulls data from storage, applies the logic, and writes the result back.
- **Scalability**: If a user uploads a 50GB dataset, Kubernetes automatically spins up 20 workers to process it in parallel.

### E. Storage (The Immutable Vault)
- **Role**: MinIO
- **Deign**: We treat data as Objects, not files. Once an object is written (like `experiment_raw.csv`) it is never changed. Every analysis creates a new object. This ensures 100% scientific reproducibility.

## 3. Observability

- **Distributed Tracing**: Every "Request" through Sino is tagged with a unique Trace ID. We can see exactly how long the data spent in the queue versus how long the actual physics math took.
- **Health Probes**: Kubernetes constantly asks every service: *"Are you alive? Are you ready to work?"* If a worker hangs on a complex calculation, Sino kills it and restarts it.

## 4. The "Sino" System Interaction Map

Here is how the components interact in a high-level flow:

1. UI -> Sends DAG to Orchestrator
2. Orchestrator -> Breaks DAG into Tasks and sends to NATS
3. Workers -> Pull Tasks from NATS, pull Data from MinIO.
4. Workers -> Run Physics Logic, write Results to MinIO.
5. Persistence Layer -> Records the Lineage (Input -> Function -> Output).


## Architectural Decomposition

### 1. The Gateway Service (The Sentinel)
- **Boundary**: The edge between the public internet and the internal cluster.
- **Responsibilities**:
  - **Authentication/Authorization**: Is the user allowed to access the "Biophysics" dataset?
  - **Rate Limiting**: Protect the system from a rogue script or a massive file upload.
  - **Schema Validation**: Ensure the incoming "Node Map" from the UI is syntactically correct before it even hits the "Brain"
- **First Principle**: Trust Nothing. This is the only service that touches the outside world.

### 2. The Orchestrator
- **Boundary**: The "Brain" of the system.
- **Responsibilities**:
  - **DAG Resolution** It takes the "Node Map" and converts it into a sequence of executable tasks
  - **Job Lifecycle Management**: It tracks if a job is `PENDING`, `RUNNING` or `FAILED`.
  - **Lineage Mapping**: It records that "Result B" came from "Input A".
This service must be highly available. If it dies the memory of what the system is currently doing dies with it.

### 3. The Compute Worker Pool (The Function Plane)
- **Boundary**: The "Stateless" processing units.
- **Responsibilities**:
  - **Data Ingestion**: Pulling specific blobs from MinIO
  - **Transformation**: Executing the physics math (NumPy/SciPy).
  - **Result Export**: Writing the new blob back to MinIO.
- Design Constraint: Isolation. One worker's crash must never affect another.

### 4. The Persistence Plane (The Truth)
- **Blob Storage**: Holds the heavy CSV/Parquet files.
- **Metadata Store (PostgreSQL/Etcd)**: Holds the "State" - the graph layouts, the user profiles, and the job statuses.
- **Event Bus (NATS)**: The "Log of Intent". It stores the messages that haven't been processed yet.

| Service Pillar | Its "Secret" (Internal Logic) | What it Exposes (Public Interface) |
| -- | -- | -- |
Sino-Gateway | Auth logic, API rate limits, request sanitization. | A clean, authenticated REST/GraphQL API.
Sino-Brain | The DAG solver, the state of the "Playground," Job ID generation. | The "Source of Truth" for current project states.
Sino-Compute | The specific math libraries (NumPy, SciPy), local temp file handling. | A "Task Receiver" that accepts data and returns results.
Sino-Persistence | Object hashing logic, database schema, disk cleanup policies. | A "Key-Value" style interface for data and metadata.
