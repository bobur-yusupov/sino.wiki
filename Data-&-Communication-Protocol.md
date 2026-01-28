# Pipeline DSL (Domain Specific Language)

## 1. First Principles of Sino DSL

To build scientific data analytics platform, the DSL must satisfy three core requirements:
1. **Determinism**: The same DSL input must always produce the same scientific output.
2. **Acyclicity**: It must represent a **Directed Acyclic Graph (DAG)** to prevent infinite loops in calculations.
3. **Portability**: It must be a simple JSON structure that can travel across the network (NATS) without losing its meaning.

## 2. Node Schema Definition

### High-Level Manifest Structure

| Field | Type | First Principle Purpose |
| -- | -- | -- |
| `apiVersion` | String | Ensures backward compatibility as the system evolves. |
| `kind` | String | Defines the resource type (e.g., `AnalysisPipeline`) |
| `metadata` | Object | Stores the "Lineage" (Project ID, Researcher ID, Timestamp). |
| `spec` | Object | The "Source of Truth" for the computational logic. |

### The `spec` Layer: Primitives and Topology

The `spec` contains the two components required to build a Directed Acyclic Graph (DAG):
**Nodes** (The Workers) and **Edges** (The Data Flow).

#### Node Definitions (Computational Primitives)

Every node is a discrete unit of work. We categorize them to optimize worker resource allocation.

```json
{
  "id": "node_uuid_001",
  "primitive": "TRANSFORM",
  "operation": "physics_math",
  "params": {
    "formula": "m * a",
    "units": { "output": "Newtons" }
  },
  "inputs": [
    { "key": "m", "from_node": "mass_loader", "output_key": "data" },
    { "key": "a", "from_node": "accel_loader", "output_key": "data" }
  ]
}
```

#### Edge Definitions (The Directed Graph)
Edges define the order of execution. The Orchestrator uses these to build a **Dependency Tree**.
- **Logic**: A node cannot enter the `READY` state until all nodes in its `inputs` array are in the `COMPLETED` state.
- **Engineering Safety**: If the Orchestrator detects a "Cycle" (e.g. Node A -> Node B -> Node A), the manifest is rejected during validation.