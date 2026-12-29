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

_Last scanned: 2026-12-29T00:51:50Z_ · [Full dashboard](https://a962702.github.io/vllm-security/)

| Version | Variant | Before (C/H/M/L/U) | After (C/H/M/L/U) | Status | Patched Image |
|---|---|---|---|---|---|
| nightly | gpu | 18/399/1693/790/0 | 18/383/1634/739/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:nightly-20261229 |
| nightly | cpu | 28/654/1950/1390/0 | 28/651/1921/1388/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:nightly-20261229 |
| nightly | rocm | 53/918/3212/1907/0 | 28/651/2582/1426/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:nightly-20261229 |
| v0.36.0 | gpu | 18/399/1696/815/0 | 18/388/1640/764/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.36.0-20261229 |
| v0.36.0 | cpu | 28/654/1950/1390/0 | 28/651/1921/1388/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.36.0-20261229 |
| v0.36.0 | rocm | 53/918/3212/1907/0 | 28/651/2582/1426/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.36.0-20261229 |
| v0.35.0 | gpu | 48/686/2308/1425/0 | 19/385/1640/763/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.35.0-20261229 |
| v0.35.0 | cpu | 54/903/2454/1836/0 | 29/653/1922/1387/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.35.0-20261229 |
| v0.35.0 | rocm | 54/919/3236/1910/0 | 29/652/2583/1425/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.35.0-20261229 |
| v0.34.0 | gpu | 53/840/2971/1716/0 | 19/386/1650/740/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.34.0-20261229 |
| v0.34.0 | cpu | 56/981/2757/2053/0 | 29/654/1922/1387/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.34.0-20261229 |
| v0.34.0 | rocm | 59/994/3540/2098/0 | 30/654/2583/1425/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.34.0-20261229 |
| v0.33.0 | gpu | 87/1373/3652/2740/0 | 19/386/1650/740/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.33.0-20261229 |
| v0.33.0 | cpu | 58/990/2789/2060/0 | 29/654/1922/1387/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.33.0-20261229 |
| v0.33.0 | rocm | 77/1271/2528/2553/0 | 30/655/1290/1413/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.33.0-20261229 |
| v0.32.0 | gpu | 89/1376/3657/2740/0 | 18/384/1649/740/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.32.0-20261229 |
| v0.32.0 | cpu | 77/1266/3097/2528/0 | 28/652/1921/1387/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.32.0-20261229 |
| v0.32.0 | rocm | 128/1779/3505/3326/0 | 29/653/1313/1407/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.32.0-20261229 |
| v0.31.0 | gpu | 112/1678/4031/3226/0 | 18/386/1655/741/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.31.0-20261229 |
| v0.31.0 | cpu | 82/1307/3157/2560/0 | 28/654/1927/1388/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.31.0-20261229 |
| v0.31.0 | rocm | 128/1794/3532/3345/0 | 29/655/1319/1408/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.31.0-20261229 |
| v0.30.0 | gpu | 117/1749/4185/3313/0 | 18/388/1656/741/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.30.0-20261229 |
| v0.30.0 | cpu | 7/51/54/36/0 | 0/5/11/2/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.30.0-20261229 |
| v0.30.0 | rocm | 128/1797/3580/3346/0 | 29/657/1320/1409/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.30.0-20261229 |
| v0.29.0 | gpu | 118/1757/4318/3312/0 | 18/388/1663/742/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.29.0-20261229 |
| v0.29.0 | cpu | 105/1578/3522/2942/0 | 28/656/1913/1387/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.29.0-20261229 |
| v0.29.0 | rocm | 129/1805/3632/3345/0 | 29/657/1327/1410/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.29.0-20261229 |
| v0.28.0 | gpu | 121/1782/4441/3361/0 | 18/388/1663/742/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.28.0-20261229 |
| v0.28.0 | cpu | 105/1579/3580/2947/0 | 28/656/1913/1387/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.28.0-20261229 |
| v0.28.0 | rocm | 128/1806/3662/3347/0 | 28/657/1325/1410/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.28.0-20261229 |
| v0.27.1 | gpu | 107/1599/3788/3026/0 | 28/656/1945/1417/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.27.1-20261229 |
| v0.27.1 | cpu | 105/1582/3593/2947/0 | 28/656/1915/1387/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.27.1-20261229 |
| v0.27.1 | rocm | 128/1807/3704/3356/0 | 28/657/1327/1420/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.27.1-20261229 |

<!-- scan-summary:end -->
