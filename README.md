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

_Last scanned: 2026-12-20T00:45:48Z_ · [Full dashboard](https://a962702.github.io/vllm-security/)

| Version | Variant | Before (C/H/M/L/U) | After (C/H/M/L/U) | Status | Patched Image |
|---|---|---|---|---|---|
| nightly | gpu | 43/611/1972/1218/0 | 43/595/1913/1167/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:nightly-20261220 |
| nightly | cpu | 50/840/2158/1695/0 | 50/837/2156/1693/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:nightly-20261220 |
| nightly | rocm | 50/863/3086/1781/0 | 50/837/2811/1731/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:nightly-20261220 |
| v0.35.0 | gpu | 43/611/2139/1248/0 | 43/595/1918/1191/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.35.0-20261220 |
| v0.35.0 | cpu | 50/846/2330/1708/0 | 50/837/2156/1692/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.35.0-20261220 |
| v0.35.0 | rocm | 50/863/3102/1782/0 | 50/837/2811/1730/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.35.0-20261220 |
| v0.34.0 | gpu | 48/764/2802/1539/0 | 43/595/1928/1168/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.34.0-20261220 |
| v0.34.0 | cpu | 52/923/2633/1925/0 | 50/837/2156/1692/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.34.0-20261220 |
| v0.34.0 | rocm | 55/937/3406/1970/0 | 51/838/2811/1730/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.34.0-20261220 |
| v0.33.0 | gpu | 82/1297/3482/2564/0 | 43/595/1928/1168/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.33.0-20261220 |
| v0.33.0 | cpu | 54/932/2665/1932/0 | 50/837/2156/1692/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.33.0-20261220 |
| v0.33.0 | rocm | 73/1213/2396/2425/0 | 51/838/1518/1718/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.33.0-20261220 |
| v0.32.0 | gpu | 85/1302/3488/2564/0 | 43/595/1928/1168/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.32.0-20261220 |
| v0.32.0 | cpu | 74/1210/2973/2400/0 | 50/837/2156/1692/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.32.0-20261220 |
| v0.32.0 | rocm | 125/1723/3375/3198/0 | 51/838/1540/1712/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.32.0-20261220 |
| v0.31.0 | gpu | 108/1604/3862/3050/0 | 43/597/1934/1169/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.31.0-20261220 |
| v0.31.0 | cpu | 79/1251/3033/2432/0 | 50/839/2162/1693/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.31.0-20261220 |
| v0.31.0 | rocm | 125/1738/3402/3217/0 | 51/840/1546/1713/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.31.0-20261220 |
| v0.30.0 | gpu | 113/1675/4016/3137/0 | 43/599/1935/1169/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.30.0-20261220 |
| v0.30.0 | cpu | 7/50/53/36/0 | 0/4/10/2/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.30.0-20261220 |
| v0.30.0 | rocm | 125/1741/3450/3218/0 | 51/842/1547/1714/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.30.0-20261220 |
| v0.29.0 | gpu | 114/1683/4149/3136/0 | 43/599/1942/1170/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.29.0-20261220 |
| v0.29.0 | cpu | 102/1522/3400/2814/0 | 50/841/2150/1692/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.29.0-20261220 |
| v0.29.0 | rocm | 126/1749/3502/3217/0 | 51/842/1554/1715/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.29.0-20261220 |
| v0.28.0 | gpu | 117/1708/4272/3185/0 | 43/599/1942/1170/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.28.0-20261220 |
| v0.28.0 | cpu | 102/1523/3458/2819/0 | 50/841/2150/1692/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.28.0-20261220 |
| v0.28.0 | rocm | 125/1750/3532/3219/0 | 50/842/1552/1715/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.28.0-20261220 |
| v0.27.1 | gpu | 104/1543/3663/2898/0 | 50/841/2179/1722/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.27.1-20261220 |
| v0.27.1 | cpu | 102/1526/3471/2819/0 | 50/841/2152/1692/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.27.1-20261220 |
| v0.27.1 | rocm | 125/1751/3574/3228/0 | 50/842/1554/1725/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.27.1-20261220 |
| v0.27.0 | gpu | 104/1543/3663/2898/0 | 50/841/2179/1722/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.27.0-20261220 |
| v0.27.0 | cpu | 102/1526/3471/2819/0 | 50/841/2152/1692/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.27.0-20261220 |
| v0.27.0 | rocm | 125/1751/3574/3228/0 | 50/842/1554/1725/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.27.0-20261220 |

<!-- scan-summary:end -->
