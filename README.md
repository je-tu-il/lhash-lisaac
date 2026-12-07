# lhash — Multi-GB/s Parallel File Hasher in LisaacΩ

**lhash** hashes a **58.0 MB file (60,816,028 bytes)** in **3.24 ms (17.48 GB/s)** using **LisaacΩ**'s **COP (`-cop`)** actor model (8 active workers, 4-lane unrolled 64-bit hashing, zero manual locks).

---

## Visual Performance Comparison (58.0 MB File)

```text
Throughput (GB/s) — Higher is better
──────────────────────────────────────────────────────────────────────
lhash (LisaacΩ -cop, 8 workers)  ████████████████████████████████████  17.48 GB/s (3.24 ms)
Python hashlib.sha256 (OpenSSL)  █                                      0.39 GB/s (144.50 ms)
```

*(Note: `lhash` computes a 64-bit 4-lane non-cryptographic hash, whereas `sha256` is cryptographic.)*

---

## Build & Run

From `Lisaac/`:

```powershell
.\bin\lisaac.exe projects\lhash\lhash.li -cop -hyper_boost -cc_option "-march=native" -q
.\projects\lhash\lhash.exe path\to\file
```
