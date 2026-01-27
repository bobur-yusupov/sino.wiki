# State Management Design

We address the memory of the system. In a distributed environment like Sino, state is dangerous. If a service dies, does it take the project's progress with it? To prevent this, we must categorize state based on its **lifespan and importance**.

## 1. Persistent State (The "History")

This type of data should survive full system reboot. It is the "Source of Truth" for the user's work.
- **What it is**: User Profiles, the "Node Map" (the layout of their playground), and the **Lineage** (the record of which inputs led to which outputs).
- **Where it lives**: A **Relational Database** (like PostgreSQL, managed via CNCF-native operators).
- **First Principle**: **Relational Integrity**. Because the "Node Map" is a graph, we need to ensure that if a "Node" is deleted, its "Edges" (connections) are also handled correctly.

## 2. Ephemeral State (The "Now")
- **What it is**: "Job in Progress" percentages, active worker heartbeats, and temporary calculation caches.
- **Where it lives**: An **In-Memory Store** (like Redis) or the **Message Bus (NATS JetStream)**
- **First Principle**: Speed over Durability. We need to be able to read/write this thousands of times per second as a physics calculation progresses.

## 3. The "Blob" State (The "Heavy Lift")
This is the scientific data itself. It is too big for a database and too important to be ephemeral.
- **What it is**: Raw CSVs, processed Parquet files, and generated plots.
- **Where it lives**: **Object Storage (MinIO)**.
- **First Principle**: **Immutability**. We never update a file. We save `experiment_v1.csv` and then save the result as `experiment_v1_results.csv`.

## State Map

| Service | State it Owns | Storage Technology |
| -- | -- | -- |
| **Gateway**| Session tokens, User Auth. | Redis (Ephemeral) |
| **Orchestrator** | The "Graph" (Nodes/Edges), Job Statuses. | PostgreSQL (Persistent) |
| **Compute Worker** | Local data chunks during calculation. | Local Pod Storage (Disposable) |
| **MinIO** | The actual scientific datasets. | Distributed Disk (Persistent) |
