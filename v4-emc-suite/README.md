# v4-emc-suite

Read-only, de-identified candidate input bundles for the v4 EMC / PCB Harbor benchmark suite (EnterpriseWorld Windows Main Sandbox).

## Directory Layout

- `01-ce-co-design/dut-auto-ce-01/` — Direction 1: Conducted Emissions (CE) field-circuit co-design (`DUT-AUTO-CE-01`, single-board integrated CM/DM filter + multi-layer PCB coupling remediation)
  - `dut-auto-ce-01-v4-inputs.zip` (11 candidate-visible files, 585,084 B)
  - `SHA256SUMS.txt`
- `02-ce-hetero-debias/` — Direction 2 (reserved): Heterogeneous CE debiasing
- `03-safety-re-isolation/` — Direction 3 (reserved): Safety creepage/clearance & RE isolation

## Policy

- Contains **only** pure de-identified candidate-visible input files (zero `tests/`, zero `solution/`, zero ground truth, zero credentials).
- Benchmark tasks pin an immutable commit SHA raw URL and verify archive SHA-256 after downloading via `curl.exe -fsSL --ssl-no-revoke`.
