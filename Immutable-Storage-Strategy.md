In a traditional apps, we "Update" a file. In **Sino**, we **Version** the universe. We never overwrite we only append.

## 1. Content-Addressable Storage (CAS)
Instead of identifying a file by a name like `pendulum_data.csv`, we identify it by its **Content Hash** (e.g., SHA-256).
- **The Principle**: The address is the data.
- **Engineering Logic**: If the data changes by a single bit, its address changes. This automatically prevents accidental overwrites and provides a "fingerprint" for scientific integrity.
- **Implementation**: When a file is uploaded to MinIO, Sino calculates its hash. This hash becomes the **Object Key**.

## 2. Multi-Tenant WORM Architecture (Write Once, Read Many)
We use the Write Once, Read Many (WORM) principle but enforce it through Logical Tiers. Each tier serves a specific stage in the Classical Mechanics pipeline.

Layer | SaaS Path Structure | Purpose | Constraint
-- | -- | -- | --
sino-raw | /{tenant_id}/raw/{hash} | Original sensor/lab data. | Immutable. No delete/update allowed.
sino-proc | /{tenant_id}/proc/{hash} | Processed state (e.g., Position $\to$ Velocity). | Derived. Can be re-calculated if lost.
sino-out | /{tenant_id}/out/{hash} | Final plots, PDFs, and LaTeX reports. | Presentation. Publicly shareable via pre-signed URLs.

## 3. Structural Hierarchy & Namespacing
To avoid "Provider Lock-in", we use a **Flat Storage Structure with a Relational Index**. We do not rely on "folders" in MinIO; we use Prefixes to simulate a hierarchy that K8s can manage.

### The SaaS Isolation Model:
We use a `TenantID` (UUID) to create a virtual wall.
- **Namespace-based Isolation**: Every request to MinIO is intercepted by a "Sino-Storage-Proxy" (part of our Gateway) that injects the `tenant_id` into the path.
- **The Path**: `s3://sino-vault/tnt-9988/prj-123/obj-sha256...`
  **System Engineering Note**: This design allows us to migrate a single `tenant_id` to a different physical disk or a different country (for GDPR compliance) without changing a single line of code.

***

## 4. The "Sino Snapshot" (Data Lineage)
Since we are focused on **Classical Mechanics**, we need to link the math to the storage. We don't just store the file; we store the **Recipe**.
- **The Recipe Concept**: Instead of storing a new 1GB file for every "what-if" scenario (e.g., changing the mass of a pendulum), we store a **Metadata Snapshot**.
- **The Link**: A Snapshot is a tiny JSON file that says:
*"This result was created using Input_Hash_A + Physics_Primitive_B + Gravity_Constant_G".*
- **The Benefit**: This is the ultimate form of Scientific Reproducibility. You can recreate any result in the history of the project by simply re-running the recipe. 

## 5. Security & Garbage Collection
- **Pre-signed URLs**: Our Workers and Frontend never get permanent access to MinIO. The **Sino-Brain** generates a **Time-Limited URL** (e.g., valid for 15 minutes) for every read/write operation.
