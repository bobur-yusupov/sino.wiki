## 1. The Idempotency Key (The "Fingerprint")
In **Sino**, the idempotency key is not a random string. It is a **Deterministic Hash** derived from the "DNA" of the task.

- **The Formula**: *H(DSL_NODE_ID + INPUT_HASHES + PARAMETERS + API_VERSION)*
- **The Logic**: If a researcher hasn't changed the formula, the data, or the constants, the key will be identical every time.

## 2. The "Check-Set" Workflow (The Guardrail)
When a **Compute Worker** pulls a **Message Envelope** from NATS, it follows a strict "look before you leap" protocol using a high-speed, in-memory store (Redis) or the Metadata Database (PostgreSQL)

### The Execution Flow:
1. **Extract**: Worker pulls the `idempotency_key` from the message header.
2. **Lookup**: Worker queries the status store: *"Has this key been processed?"*
3. **Branching Logic**:
   - **Case: COMPLETED**: The worker skips the math and sends the existing `Result_Hash` back to the Orchestrator.
   - **Case: IN_PROGRESS**: The worker discards the message (another pod is already handling it).
   - **Case: NOT_FOUND**: The worker marks the key as `IN_PROGRESS` with a TTL (Time-to-Live) and starts the calculation.

## 3. Engineering for "Classical Mechanics" Edge Cases
- **The Challenge**: Different CPU architectures might calculate $9.81 \times 1.000000001$ slightly differently.
- **Sino's Solution**: We don't just store the result; we store the intent. The idempotency check happens before the math starts. If the task is identical, we reuse the previous output hash from MinIO. This ensures 100% scientific reproducibility across different hardware nodes.

## 4. The "Sino" Idempotency Table
To manage this in a "No-PaaS" environment, we maintain a small, high-index table in our PostgreSQL instance:

Field | Type | Role
-- | -- | --
idemp_key | String (PK) | The SHA-256 hash of the task DNA.
status | Enum | STARTED, SUCCESS, ERROR.
result_hash | String | Pointer to the output in MinIO.
locked_at | Timestamp | Prevents "Zombie Tasks" if a worker crashes.
