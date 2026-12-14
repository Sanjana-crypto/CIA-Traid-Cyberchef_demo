---

## 🔐 Demo 1: Integrity (SHA-256 hashing)

**Goal:** show that any change to data, even one character, produces a completely different hash, so tampering can be detected.

### What is a hash?
A hash is a fixed-length **fingerprint** of data. The same data always gives the same hash. A tiny change gives a totally different one, and you cannot work backward from the hash to the data. **SHA-256** gives a 64-character hash.

### Steps (CyberChef)
1. Open [CyberChef](https://gchq.github.io/CyberChef/).
2. In **Input**, type: `Student A, Marks: 85`
3. Add the **SHA2** operation and set **Size = 256**.
4. Note the hash (the original fingerprint).
5. Change `85` to `95` and compare the new hash.

### Screenshots
| Original data | Tampered data |
|---|---|
| ![Original hash](screenshots/01-sha256-original.png) | ![Tampered hash](screenshots/02-sha256-tampered.png) |

### Key takeaways
- One changed digit gives a completely different hash.
- The original hash must be stored **separately and safely** (another server, audit log, backup). If it sits next to the data, an attacker can change both.
- A hash **detects** tampering. It doesn't prevent it.
- Real systems use this for update verification, HDFS block checksums, file integrity monitoring and forensic evidence.
