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

_Last scanned: 2026-12-10T00:43:13Z_ · [Full dashboard](https://a962702.github.io/vllm-security/)

| Version | Variant | Before (C/H/M/L/U) | After (C/H/M/L/U) | Status | Patched Image |
|---|---|---|---|---|---|
| nightly | gpu | 39/483/1727/1041/0 | 39/469/1670/990/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:nightly-20261210 |
| nightly | cpu | 46/744/2067/1561/0 | 46/740/1988/1552/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:nightly-20261210 |
| nightly | rocm | 46/758/2802/1632/0 | 46/740/2639/1592/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:nightly-20261210 |
| v0.35.0 | gpu | 39/483/1727/1040/0 | 39/469/1670/989/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.35.0-20261210 |
| v0.35.0 | cpu | 46/747/2086/1560/0 | 46/740/1988/1551/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.35.0-20261210 |
| v0.35.0 | rocm | 46/758/2803/1631/0 | 46/740/2639/1591/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.35.0-20261210 |
| v0.34.0 | gpu | 44/628/2314/1329/0 | 39/469/1685/966/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.34.0-20261210 |
| v0.34.0 | cpu | 48/818/2384/1774/0 | 46/740/1988/1551/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.34.0-20261210 |
| v0.34.0 | rocm | 51/832/3107/1819/0 | 47/741/2639/1591/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.34.0-20261210 |
| v0.33.0 | gpu | 78/1164/2995/2355/0 | 39/469/1685/966/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.33.0-20261210 |
| v0.33.0 | cpu | 50/827/2416/1781/0 | 46/740/1988/1551/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.33.0-20261210 |
| v0.33.0 | rocm | 69/1109/2124/2275/0 | 47/741/1359/1580/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.33.0-20261210 |
| v0.32.0 | gpu | 81/1169/3001/2355/0 | 39/469/1685/966/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.32.0-20261210 |
| v0.32.0 | cpu | 70/1106/2724/2249/0 | 46/740/1988/1551/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.32.0-20261210 |
| v0.32.0 | rocm | 121/1619/3112/3048/0 | 47/741/1371/1574/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.32.0-20261210 |
| v0.31.0 | gpu | 104/1471/3375/2841/0 | 39/471/1691/967/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.31.0-20261210 |
| v0.31.0 | cpu | 75/1147/2784/2281/0 | 46/742/1994/1552/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.31.0-20261210 |
| v0.31.0 | rocm | 121/1634/3139/3067/0 | 47/743/1377/1575/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.31.0-20261210 |
| v0.30.0 | gpu | 109/1542/3529/2928/0 | 39/473/1692/966/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.30.0-20261210 |
| v0.30.0 | cpu | 7/50/53/36/0 | 0/4/10/2/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.30.0-20261210 |
| v0.30.0 | rocm | 121/1637/3187/3068/0 | 47/745/1378/1576/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.30.0-20261210 |
| v0.29.0 | gpu | 110/1550/3662/2927/0 | 39/473/1699/967/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.29.0-20261210 |
| v0.29.0 | cpu | 98/1419/3143/2663/0 | 46/744/2001/1551/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.29.0-20261210 |
| v0.29.0 | rocm | 122/1645/3239/3067/0 | 47/745/1385/1577/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.29.0-20261210 |
| v0.28.0 | gpu | 113/1575/3785/2976/0 | 39/473/1699/967/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.28.0-20261210 |
| v0.28.0 | cpu | 98/1420/3201/2668/0 | 46/744/2001/1551/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.28.0-20261210 |
| v0.28.0 | rocm | 121/1646/3269/3069/0 | 46/745/1383/1577/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.28.0-20261210 |
| v0.27.1 | gpu | 100/1439/3391/2747/0 | 46/744/2019/1579/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.27.1-20261210 |
| v0.27.1 | cpu | 98/1423/3214/2668/0 | 46/744/2003/1551/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.27.1-20261210 |
| v0.27.1 | rocm | 121/1647/3302/3078/0 | 46/745/1395/1587/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.27.1-20261210 |
| v0.27.0 | gpu | 100/1439/3391/2747/0 | 46/744/2019/1579/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.27.0-20261210 |
| v0.27.0 | cpu | 98/1423/3214/2668/0 | 46/744/2003/1551/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.27.0-20261210 |
| v0.27.0 | rocm | 121/1647/3302/3078/0 | 46/745/1395/1587/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.27.0-20261210 |

<!-- scan-summary:end -->
