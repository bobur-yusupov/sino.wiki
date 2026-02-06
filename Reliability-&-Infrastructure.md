## 1. Resource Quota Strategy (The "Fair-Share" Principle)
To ensure that one researcher’s $10^6$ particle simulation doesn't starve the cluster, we implement a tiered resource quota strategy using Kubernetes native primitives.

### A. Hierarchical Scoping
We apply quotas at the Tenant level rather than the user level to ensure SaaS profitability and cluster stability.

Resource | Scope | Enforcement Mechanism
-- | -- | --
CPU/RAM | Tenant Namespace | K8s ResourceQuotas: Limits the aggregate sum of all active Worker pods for a specific university or lab.
Object Storage | Tenant ID | MinIO Quotas: Restricts the total TBs stored per tenant_id prefix.
Job Concurrency | Project ID | NATS JetStream Limits: Restricts the number of "In-Flight" messages allowed per project subject.

### B. The "Burst" Policy
- **Guaranteed**: Each Compute Pod is assigned a `request` (e.g., 500m CPU) to ensure baseline math performance.

- **Burst**: Pods can scale up to a `limit` (e.g., 2 CPUs) if the node has idle capacity. If the node is under pressure, the "Sino-Brain" (Orchestrator) uses **PriorityClasses** to ensure simple pendulum calculations are prioritized over low-priority background data cleanup.

## 2. Distributed Tracing Map (The "Scientific Audit")
In a distributed mechanics engine, knowing _why_ a calculation failed is as important as the calculation itself. We use **OpenTelemetry (OTel)** to map the lifecycle of every request.

### A. The Trace Path
1. **Gateway**: Generates the trace_id and starts the root span.
2. **Orchestrator**: Injects the trace_id into the Message Envelope.
3. **NATS**: Propagates the context via message headers.
4. **Worker**: Creates sub-spans for "Data Fetching (MinIO)," "Physics Calculation (NumPy)," and "Persistence."

## 3. Circuit Breaker Patterns (The "Self-Preservation" Logic)
We prevent cascading failures using a state-based circuit breaker sitting between the Orchestrator and the Data Plane.

### A. The State Machine
- **Closed**: Normal operations. Error rate < 10%.
- **Open**: Trip-wire activated. Error rate > 50% over a 30-second window. The Orchestrator immediately rejects new "Run" requests.
- **Half-Open**: Testing recovery. After a 60-second cooldown, allow 5% of traffic to verify Worker health.

### B. Multi-Level Implementation
1. **Network Level**: Handled by the **Linkerd Service Mesh** to manage gRPC/HTTP timeouts.
2. **Application Level**: The Orchestrator monitors the **NATS Dead Letter Queue (DLQ)**. If "Poison Messages" (corrupted physics tasks) are detected frequently, the circuit trips for that specific `project_id` to prevent wasting further compute credits.

## 4. Reliability Guardrails (Final Summary)
Pattern | Goal | First Principle Applied
-- | -- | --
Idempotency | Prevent duplicate math. | Determinism: Same input = Same output.
CAS Hashing | Ensure data integrity. | Immutability: The address is the data.
Resource Quotas | Prevent cluster starvation. | Isolation: Tenant A cannot kill Tenant B.
Distributed Tracing | Debugging and audit. | Observability: If you can't see it, you can't fix it.
