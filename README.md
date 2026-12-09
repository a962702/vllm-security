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

_Last scanned: 2026-12-09T00:51:14Z_ · [Full dashboard](https://a962702.github.io/vllm-security/)

| Version | Variant | Before (C/H/M/L/U) | After (C/H/M/L/U) | Status | Patched Image |
|---|---|---|---|---|---|
| nightly | gpu | 39/476/1758/1019/0 | 39/469/1704/968/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:nightly-20261209 |
| nightly | cpu | 46/743/2077/1561/0 | 46/740/2003/1557/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:nightly-20261209 |
| nightly | rocm | 46/753/2791/1632/0 | 46/740/2657/1597/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:nightly-20261209 |
| v0.35.0 | gpu | 39/476/1758/1018/0 | 39/469/1704/967/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.35.0-20261209 |
| v0.35.0 | cpu | 46/743/2077/1560/0 | 46/740/2003/1556/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.35.0-20261209 |
| v0.35.0 | rocm | 46/753/2792/1631/0 | 46/740/2657/1596/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.35.0-20261209 |
| v0.34.0 | gpu | 44/618/2304/1329/0 | 39/469/1723/969/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.34.0-20261209 |
| v0.34.0 | cpu | 48/814/2375/1774/0 | 46/740/2003/1556/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.34.0-20261209 |
| v0.34.0 | rocm | 51/827/3096/1819/0 | 47/741/2657/1596/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.34.0-20261209 |
| v0.33.0 | gpu | 78/1154/2985/2355/0 | 39/469/1723/969/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.33.0-20261209 |
| v0.33.0 | cpu | 50/823/2407/1781/0 | 46/740/2003/1556/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.33.0-20261209 |
| v0.33.0 | rocm | 69/1104/2115/2275/0 | 47/741/1379/1585/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.33.0-20261209 |
| v0.32.0 | gpu | 81/1159/2991/2355/0 | 39/469/1723/969/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.32.0-20261209 |
| v0.32.0 | cpu | 70/1102/2715/2249/0 | 46/740/2003/1556/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.32.0-20261209 |
| v0.32.0 | rocm | 121/1615/3103/3048/0 | 47/741/1386/1581/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.32.0-20261209 |
| v0.31.0 | gpu | 104/1461/3365/2841/0 | 39/471/1729/970/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.31.0-20261209 |
| v0.31.0 | cpu | 75/1143/2775/2281/0 | 46/742/2009/1557/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.31.0-20261209 |
| v0.31.0 | rocm | 121/1630/3130/3067/0 | 47/743/1392/1582/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.31.0-20261209 |
| v0.30.0 | gpu | 109/1532/3519/2928/0 | 39/473/1730/969/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.30.0-20261209 |
| v0.30.0 | cpu | 7/50/53/36/0 | 0/4/10/2/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.30.0-20261209 |
| v0.30.0 | rocm | 121/1633/3178/3068/0 | 47/745/1393/1583/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.30.0-20261209 |
| v0.29.0 | gpu | 110/1540/3652/2927/0 | 39/473/1737/970/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.29.0-20261209 |
| v0.29.0 | cpu | 98/1415/3134/2663/0 | 46/744/2016/1556/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.29.0-20261209 |
| v0.29.0 | rocm | 122/1641/3230/3067/0 | 47/745/1400/1584/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.29.0-20261209 |
| v0.28.0 | gpu | 113/1565/3775/2976/0 | 39/473/1737/970/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.28.0-20261209 |
| v0.28.0 | cpu | 98/1416/3192/2668/0 | 46/744/2016/1556/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.28.0-20261209 |
| v0.28.0 | rocm | 121/1642/3260/3069/0 | 46/745/1398/1584/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.28.0-20261209 |
| v0.27.1 | gpu | 100/1435/3382/2747/0 | 46/744/2034/1584/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.27.1-20261209 |
| v0.27.1 | cpu | 98/1419/3205/2668/0 | 46/744/2018/1556/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.27.1-20261209 |
| v0.27.1 | rocm | 121/1643/3293/3078/0 | 46/745/1410/1594/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.27.1-20261209 |
| v0.27.0 | gpu | 100/1435/3382/2747/0 | 46/744/2034/1584/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.27.0-20261209 |
| v0.27.0 | cpu | 98/1419/3205/2668/0 | 46/744/2018/1556/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.27.0-20261209 |
| v0.27.0 | rocm | 121/1643/3293/3078/0 | 46/745/1410/1594/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.27.0-20261209 |

<!-- scan-summary:end -->
