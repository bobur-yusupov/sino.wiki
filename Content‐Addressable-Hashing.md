## 1. The First Principle: Identity via Content
In traditional file systems, if you change a file's name, the system treats it as a move. If you change the content but keep the name, the system overwrites it. This is a failure for scientific data.
In **Sino**, the address of a file is a cryptographic digest of its binary content.
- **Algorithm**: SHA-256 (Secure Hash Algorithm 256-bit).
- **Result**: A unique 64-charachter string (e.g., `e3b0c442...`)

## 2. The CAS Workflow in Sino
When a worker in the **Data Plane** generates a new physics result (e.g., calculating acceleration), it follows this strict pipeline:
1. **Buffer**: The result is stored in memory or a temp local file.
2. **Hash Calculation**: The worker streams the bytes through a SHA-256 hasher.
3. **Existence Check**: The worker asks the **Persistence Layer** (MinIO): "Do you already an object with this hash?"
4. **Deduplicated Write**:
   - **If YES**: The worker discards the local file and simply registers the existing hash in the **Lineage Graph**.
   - **If NO**: The worker uploads the file to MinIO using the hash as the `ObjectKey`.

## 3. Engineering Benefits for a SaaS Platform

<html>
<body>
<!--StartFragment--><html><head></head><body>
Benefit | Impact on Sino
-- | --
Global Deduplication | If two different research groups upload the same 5GB dataset, Sino only stores it once. This drastically reduces your storage costs as a SaaS provider.
Tamper Evidence | If a file is corrupted on the disk, its hash will no longer match its ID. The system can immediately detect "Bit Rot" and alert the researcher.
Zero-Collision Risk | The probability of two different datasets having the same SHA-256 hash is lower than the probability of a meteor hitting your server cluster.
Simplified Sync | When moving data between clusters (e.g., from an ELTE server to a backup node), the system only needs to compare hashes to see what needs to be moved.

Benefit | Impact on Sino
-- | --
Global Deduplication | If two different research groups upload the same 5GB dataset, Sino only stores it once. This drastically reduces your storage costs as a SaaS provider.
Tamper Evidence | If a file is corrupted on the disk, its hash will no longer match its ID. The system can immediately detect "Bit Rot" and alert the researcher.
Zero-Collision Risk | The probability of two different datasets having the same SHA-256 hash is lower than the probability of a meteor hitting your server cluster.
Simplified Sync | When moving data between clusters (e.g., from an ELTE server to a backup node), the system only needs to compare hashes to see what needs to be moved.

## 4. Integrating CAS with the Lineage Graph

The `object_hash` is the "Foreign Key" that bridges our Relational Database (Postgres) and our Object Store (MinIO).
   
   The System "Aha!" Moment: Because the hash is based on content, our **Lineage Graph** becomes a **Merkle Tree**. If you know the hash of a final plot, you can mathematically prove that it was built from the specific hashes of the raw data.

## 5. Summary of System Design Progress
We have now defined the entire **Sino Logic and Data Model**:
1. **Architecture**: Service-Oriented, Pull-based (NATS).
2. **Protocol**: JSON DSL with versioning and **Dimension Vectors**.
3. **Communication**: Secure, Traceable **Message Envelopes**.
4. **Persistence**: Immutable, **Content-Addressed Storage**.


