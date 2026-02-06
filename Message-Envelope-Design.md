## 1. Design Philosophy
From a First Principles perspective, the envelope must contain every piece of metadata required for a Worker to execute its task without querying an external database. This decoupling ensures that our Data Plane (Workers) can scale infinitely, independent of the Control Plane (Orchestrator).

## 2. Envelope Specification (JSON)
We use a structured JSON schema divided into logical blocks: **Header**, **Context**, and **Instruction**.
```json
{
  "apiVersion": "sino.io/v1beta1",
  "header": {
    "messageId": "uuid-v4-string",
    "correlationId": "trace-uuid-from-gateway",
    "timestamp": "2026-02-06T11:51:54Z",
    "idempotencyKey": "hash(node_id + input_hashes)"
  },
  "context": {
    "domain": "classical_mechanics",
    "unit_system": "SI",
    "dimensions": {
      "inputs": [[1, 0, 0, 0, 0, 0, 0], [0, 0, 1, 0, 0, 0, 0]],
      "expected_output": [1, 0, -1, 0, 0, 0, 0]
    }
  },
  "instruction": {
    "op": "DERIVE_VELOCITY",
    "params": {
      "algorithm": "finite_difference",
      "step_size": 0.01
    },
    "input_ref": {
      "store": "minio",
      "bucket": "raw-data",
      "key": "experiment_042/position.parquet"
    }
  }
}
```

## 3. Field Definitions & Engineering Roles
Block | Field | Engineering Role
-- | -- | --
Header | correlationId | Observability: Used by OpenTelemetry to link logs across NATS and K8s pods.
Header | idempotencyKey | Reliability: Prevents double-processing if NATS redelivers a message.
Context | dimensions | Integrity: The Dimension Vectors ($L, M, T...$) used for pre-computation unit validation.
Instruction | op | Execution: The specific "Primitive" function the worker must trigger.
Instruction | input_ref | Efficiency: A pointer to MinIO. We move the pointer, not the data, to keep NATS fast.

## 4. The Lifecycle of an Envelope
To verify the design, we trace the envelope's journey through our Sino infrastructure:
1. **Creation**: The **Orchestrator** generates the envelope after validating the user's Node Map.
2. **Transportation**: The envelope is serialized and published to a NATS JetStream subject (e.g., `sino.jobs.mechanics`).
3. **Acquisition**: A **Compute Worker** pulls the message. It first checks the `idempotencyKey` against its local cache.
4. **Validation**: The Worker compares the `dimensions` of the incoming data with the `expected_output` vector.
5. **Execution**: The Worker uses `input_ref` to stream data from **MinIO**, performs the `op`, and writes a new object.
6. **Acknowledge**: The Worker tells NATS the job is done. The envelope is deleted from the queue.

## 5. Failure Engineering (The Edge Case)
- **The "Slow Worker"**: If a worker takes too long, the envelope stays in NATS. Another worker will eventually pull it.
- **The "Invalid Math"** if a worker finds a `NaN` (Not a Number) in a physics result, it rejects the envelope and sends it to the **Dead Letter Queue (DLQ)** with an error header.
- **The "Version Mismatch**: If a `v1beta` worker receives a `v2` envelope, it logs a "Protocol Error" and refuses to touch the payload.