# emc-bench-task-assets

Read-only, de-identified candidate input bundles for EMC / PCB Harbor benchmarks running on the shared EnterpriseWorld Windows Main Sandbox (`VolcengineWindowsEnvironment`).

## Directory Layout

Assets are organized by `<project>/<version>/`:

```text
dut-auto-power-02/
  v2.1/
    dut-auto-power-02-v21-inputs.zip   # 11 candidate-visible read-only files (317,872 B)
    manifest.json                      # Archive size, SHA-256, and per-file checksums
```

## Policy

- Stores **only** de-identified, candidate-visible input files (zero `tests/`, zero `solution/`, zero ground truth, zero credentials).
- Benchmark tasks must pin an immutable commit SHA URL (`https://raw.githubusercontent.com/MolikaOst/emc-bench-task-assets/<commit-sha>/...`) and verify the archive SHA-256 after download.
- On clean Windows cloud sandboxes, use system `curl.exe -fsSL` (Schannel) rather than legacy Python TLS stores.
