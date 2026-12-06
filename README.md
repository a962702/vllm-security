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

_Last scanned: 2026-12-06T00:43:13Z_ · [Full dashboard](https://a962702.github.io/vllm-security/)

| Version | Variant | Before (C/H/M/L/U) | After (C/H/M/L/U) | Status | Patched Image |
|---|---|---|---|---|---|
| nightly | gpu | 30/385/1963/879/0 | 30/378/1910/828/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:nightly-20261206 |
| nightly | cpu | 39/677/2218/1463/0 | 39/674/2144/1461/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:nightly-20261206 |
| nightly | rocm | 39/687/2881/1507/0 | 39/674/2795/1501/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:nightly-20261206 |
| v0.34.0 | gpu | 35/527/2499/1163/0 | 30/378/1931/828/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.34.0-20261206 |
| v0.34.0 | cpu | 41/748/2478/1649/0 | 39/674/2144/1460/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.34.0-20261206 |
| v0.34.0 | rocm | 44/761/3185/1694/0 | 40/675/2795/1500/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.34.0-20261206 |
| v0.33.0 | gpu | 69/1063/3180/2189/0 | 30/378/1931/828/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.33.0-20261206 |
| v0.33.0 | cpu | 43/757/2510/1656/0 | 39/674/2144/1460/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.33.0-20261206 |
| v0.33.0 | rocm | 62/1038/2206/2150/0 | 40/675/1518/1489/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.33.0-20261206 |
| v0.32.0 | gpu | 72/1068/3186/2189/0 | 30/378/1931/828/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.32.0-20261206 |
| v0.32.0 | cpu | 63/1036/2818/2124/0 | 39/674/2144/1460/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.32.0-20261206 |
| v0.32.0 | rocm | 114/1549/3179/2922/0 | 40/675/1524/1484/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.32.0-20261206 |
| v0.31.0 | gpu | 95/1370/3561/2677/0 | 31/380/1937/829/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.31.0-20261206 |
| v0.31.0 | cpu | 68/1077/2879/2158/0 | 39/676/2150/1461/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.31.0-20261206 |
| v0.31.0 | rocm | 114/1564/3207/2943/0 | 40/677/1530/1485/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.31.0-20261206 |
| v0.30.0 | gpu | 100/1441/3715/2764/0 | 31/382/1938/828/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.30.0-20261206 |
| v0.30.0 | cpu | 7/50/49/13/0 | 0/4/10/2/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.30.0-20261206 |
| v0.30.0 | rocm | 114/1567/3255/2944/0 | 40/679/1531/1486/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.30.0-20261206 |
| v0.29.0 | gpu | 101/1449/3848/2763/0 | 31/382/1945/829/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.29.0-20261206 |
| v0.29.0 | cpu | 91/1349/3267/2540/0 | 39/678/2158/1459/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.29.0-20261206 |
| v0.29.0 | rocm | 115/1575/3307/2943/0 | 40/679/1538/1487/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.29.0-20261206 |
| v0.28.0 | gpu | 104/1474/3971/2812/0 | 31/382/1945/829/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.28.0-20261206 |
| v0.28.0 | cpu | 91/1350/3325/2545/0 | 39/678/2158/1459/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.28.0-20261206 |
| v0.28.0 | rocm | 114/1576/3337/2945/0 | 39/679/1536/1487/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.28.0-20261206 |
| v0.27.1 | gpu | 93/1369/3487/2625/0 | 40/678/2182/1489/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.27.1-20261206 |
| v0.27.1 | cpu | 91/1353/3338/2545/0 | 39/678/2160/1459/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.27.1-20261206 |
| v0.27.1 | rocm | 114/1577/3370/2954/0 | 39/679/1548/1497/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.27.1-20261206 |
| v0.27.0 | gpu | 93/1369/3487/2625/0 | 40/678/2182/1489/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.27.0-20261206 |
| v0.27.0 | cpu | 91/1353/3338/2545/0 | 39/678/2160/1459/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.27.0-20261206 |
| v0.27.0 | rocm | 114/1577/3370/2954/0 | 39/679/1548/1497/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.27.0-20261206 |
| v0.26.0 | gpu | 94/1375/3511/2627/0 | 40/678/2183/1490/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.26.0-20261206 |
| v0.26.0 | cpu | 92/1359/3381/2552/0 | 39/678/2161/1460/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.26.0-20261206 |
| v0.26.0 | rocm | 113/1573/3370/2953/0 | 39/679/1549/1497/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.26.0-20261206 |

<!-- scan-summary:end -->
