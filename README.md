# vLLM Image Security Scanner

Automated daily security scanning of the official [vLLM](https://github.com/vllm-project/vllm)
Docker images. Each day this pipeline:

1. Finds the last 10 non-prerelease vLLM releases.
2. Scans every published image variant (`gpu`, `cpu`, `rocm`) with
   [Trivy](https://github.com/aquasecurity/trivy) — OS packages and Python
   packages.
3. Patches the image in two layers and rescans the result:
   - OS: `apt-get upgrade`.
   - Python (`scripts/gen_patch.py` → `scripts/patch/apply_python.py`): each
     package Trivy reports with a fixed version is upgraded to the smallest
     fixed version, one package at a time, with every other installed package
     pinned to its current version (so torch & co. never move). CVEs in
     vendored copies are fixed through the parent (setuptools → 80.10.2;
     pip is removed when the image has uv). Known exceptions — packages built
     from source (ROCm `lmcache`) and fixes past setuptools 81 (drops
     `pkg_resources`) — are skipped and reported. Standalone `uv`/`uvx`
     binaries with findings (bundled rustls, uv itself) are replaced with the
     current uv release; other fixable non-OS, non-Python binaries are
     reported as `unhandled_binaries`.
   - If the Python layer fails to build, or the patched image can no longer
     import `vllm` / `pkg_resources`, the OS-only image is published instead
     (`python_upgrade_ok: false`). What was changed is recorded in the image at
     `/usr/share/vllm-security/patch-result.json`.
4. Publishes the before/after vulnerability counts and pushes patched
   images to `ghcr.io/<owner>/vllm-security/<image-name>:<version>-<scan-date>`
   (e.g. `vllm-openai`, `vllm-openai-cpu`, `vllm-openai-rocm`; scan-date is a
   UTC `YYYYMMDD` stamp).

Full dashboard with historical trends: see the GitHub Pages site linked
below once the first scan has run. The dashboard lists every patched image
with a copyable `docker pull` command, lets you pick any of the last 7
scanned days and drill into the complete per-image vulnerability report
(not just counts), and builds a prompt you can paste into an LLM to draft an
impact assessment for your security team.

Patched images are best-effort security-metrics artifacts, not supported
vLLM builds — functional correctness is not guaranteed.

## Latest Scan Summary

<!-- scan-summary:start -->

_Last scanned: 2026-12-25T00:37:36Z_ · [Full dashboard](https://a962702.github.io/vllm-security/)

| Version | Variant | Before (C/H/M/L/U) | After (C/H/M/L/U) | Status | Patched Image |
|---|---|---|---|---|---|
| nightly | gpu | 14/327/1539/615/0 | 14/311/1480/564/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:nightly-20261225 |
| nightly | cpu | 25/600/1840/1264/0 | 25/597/1811/1262/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:nightly-20261225 |
| nightly | rocm | 50/863/3099/1779/0 | 25/597/2468/1300/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:nightly-20261225 |
| v0.35.0 | gpu | 44/613/2152/1248/0 | 15/313/1486/588/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.35.0-20261225 |
| v0.35.0 | cpu | 51/848/2343/1708/0 | 26/599/1812/1261/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.35.0-20261225 |
| v0.35.0 | rocm | 51/864/3120/1782/0 | 26/598/2469/1299/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.35.0-20261225 |
| v0.34.0 | gpu | 49/767/2815/1539/0 | 15/314/1496/565/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.34.0-20261225 |
| v0.34.0 | cpu | 53/926/2646/1925/0 | 26/600/1812/1261/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.34.0-20261225 |
| v0.34.0 | rocm | 56/939/3424/1970/0 | 27/600/2469/1299/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.34.0-20261225 |
| v0.33.0 | gpu | 83/1300/3495/2563/0 | 15/314/1496/565/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.33.0-20261225 |
| v0.33.0 | cpu | 55/935/2678/1932/0 | 26/600/1812/1261/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.33.0-20261225 |
| v0.33.0 | rocm | 74/1216/2411/2425/0 | 27/601/1176/1287/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.33.0-20261225 |
| v0.32.0 | gpu | 85/1303/3500/2563/0 | 14/312/1495/565/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.32.0-20261225 |
| v0.32.0 | cpu | 74/1211/2985/2400/0 | 25/598/1811/1261/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.32.0-20261225 |
| v0.32.0 | rocm | 125/1724/3388/3198/0 | 26/599/1199/1281/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.32.0-20261225 |
| v0.31.0 | gpu | 108/1605/3874/3049/0 | 14/314/1501/566/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.31.0-20261225 |
| v0.31.0 | cpu | 79/1252/3045/2432/0 | 25/600/1817/1262/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.31.0-20261225 |
| v0.31.0 | rocm | 125/1739/3415/3217/0 | 26/601/1205/1282/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.31.0-20261225 |
| v0.30.0 | gpu | 113/1676/4028/3136/0 | 14/316/1502/566/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.30.0-20261225 |
| v0.30.0 | cpu | 7/51/54/36/0 | 0/5/11/2/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.30.0-20261225 |
| v0.30.0 | rocm | 125/1742/3463/3218/0 | 26/603/1206/1283/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.30.0-20261225 |
| v0.29.0 | gpu | 114/1684/4161/3135/0 | 14/316/1509/567/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.29.0-20261225 |
| v0.29.0 | cpu | 102/1523/3410/2814/0 | 25/602/1803/1261/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.29.0-20261225 |
| v0.29.0 | rocm | 126/1750/3515/3217/0 | 26/603/1213/1284/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.29.0-20261225 |
| v0.28.0 | gpu | 117/1709/4284/3184/0 | 14/316/1509/567/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.28.0-20261225 |
| v0.28.0 | cpu | 102/1524/3468/2819/0 | 25/602/1803/1261/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.28.0-20261225 |
| v0.28.0 | rocm | 125/1751/3545/3219/0 | 25/603/1211/1284/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.28.0-20261225 |
| v0.27.1 | gpu | 104/1544/3675/2898/0 | 25/602/1835/1291/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.27.1-20261225 |
| v0.27.1 | cpu | 102/1527/3481/2819/0 | 25/602/1805/1261/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.27.1-20261225 |
| v0.27.1 | rocm | 125/1752/3587/3228/0 | 25/603/1213/1294/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.27.1-20261225 |
| v0.27.0 | gpu | 104/1544/3675/2898/0 | 25/602/1835/1291/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.27.0-20261225 |
| v0.27.0 | cpu | 102/1527/3481/2819/0 | 25/602/1805/1261/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.27.0-20261225 |
| v0.27.0 | rocm | 125/1752/3587/3228/0 | 25/603/1213/1294/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.27.0-20261225 |

<!-- scan-summary:end -->
