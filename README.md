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

_Last scanned: 2026-12-26T00:42:17Z_ · [Full dashboard](https://a962702.github.io/vllm-security/)

| Version | Variant | Before (C/H/M/L/U) | After (C/H/M/L/U) | Status | Patched Image |
|---|---|---|---|---|---|
| nightly | gpu | 18/367/1783/729/0 | 18/351/1724/678/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:nightly-20261226 |
| nightly | cpu | 28/632/2010/1347/0 | 28/629/1981/1345/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:nightly-20261226 |
| nightly | rocm | 53/895/3271/1862/0 | 28/629/2638/1383/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:nightly-20261226 |
| v0.36.0 | gpu | 18/367/1786/754/0 | 18/356/1730/703/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.36.0-20261226 |
| v0.36.0 | cpu | 28/632/2010/1347/0 | 28/629/1981/1345/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.36.0-20261226 |
| v0.36.0 | rocm | 53/895/3271/1862/0 | 28/629/2638/1383/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.36.0-20261226 |
| v0.35.0 | gpu | 48/653/2401/1362/0 | 19/353/1730/702/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.35.0-20261226 |
| v0.35.0 | cpu | 54/880/2517/1791/0 | 29/631/1982/1344/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.35.0-20261226 |
| v0.35.0 | rocm | 54/896/3295/1865/0 | 29/630/2639/1382/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.35.0-20261226 |
| v0.34.0 | gpu | 53/807/3064/1653/0 | 19/354/1740/679/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.34.0-20261226 |
| v0.34.0 | cpu | 56/958/2820/2008/0 | 29/632/1982/1344/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.34.0-20261226 |
| v0.34.0 | rocm | 59/971/3599/2053/0 | 30/632/2639/1382/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.34.0-20261226 |
| v0.33.0 | gpu | 87/1340/3744/2677/0 | 19/354/1740/679/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.33.0-20261226 |
| v0.33.0 | cpu | 58/967/2852/2015/0 | 29/632/1982/1344/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.33.0-20261226 |
| v0.33.0 | rocm | 77/1248/2586/2508/0 | 30/633/1346/1370/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.33.0-20261226 |
| v0.32.0 | gpu | 89/1343/3749/2677/0 | 18/352/1739/679/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.32.0-20261226 |
| v0.32.0 | cpu | 77/1243/3159/2483/0 | 28/630/1981/1344/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.32.0-20261226 |
| v0.32.0 | rocm | 128/1756/3563/3281/0 | 29/631/1369/1364/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.32.0-20261226 |
| v0.31.0 | gpu | 112/1645/4123/3163/0 | 18/354/1745/680/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.31.0-20261226 |
| v0.31.0 | cpu | 82/1284/3219/2515/0 | 28/632/1987/1345/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.31.0-20261226 |
| v0.31.0 | rocm | 128/1771/3590/3300/0 | 29/633/1375/1365/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.31.0-20261226 |
| v0.30.0 | gpu | 117/1716/4277/3250/0 | 18/356/1746/680/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.30.0-20261226 |
| v0.30.0 | cpu | 7/51/54/36/0 | 0/5/11/2/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.30.0-20261226 |
| v0.30.0 | rocm | 128/1774/3638/3301/0 | 29/635/1376/1366/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.30.0-20261226 |
| v0.29.0 | gpu | 118/1724/4410/3249/0 | 18/356/1753/681/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.29.0-20261226 |
| v0.29.0 | cpu | 105/1555/3584/2897/0 | 28/634/1973/1344/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.29.0-20261226 |
| v0.29.0 | rocm | 129/1782/3690/3300/0 | 29/635/1383/1367/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.29.0-20261226 |
| v0.28.0 | gpu | 121/1749/4533/3298/0 | 18/356/1753/681/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.28.0-20261226 |
| v0.28.0 | cpu | 105/1556/3642/2902/0 | 28/634/1973/1344/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.28.0-20261226 |
| v0.28.0 | rocm | 128/1783/3720/3302/0 | 28/635/1381/1367/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.28.0-20261226 |
| v0.27.1 | gpu | 107/1576/3850/2981/0 | 28/634/2005/1374/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.27.1-20261226 |
| v0.27.1 | cpu | 105/1559/3655/2902/0 | 28/634/1975/1344/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.27.1-20261226 |
| v0.27.1 | rocm | 128/1784/3762/3311/0 | 28/635/1383/1377/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.27.1-20261226 |

<!-- scan-summary:end -->
