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

_Last scanned: 2026-12-05T00:52:59Z_ · [Full dashboard](https://a962702.github.io/vllm-security/)

| Version | Variant | Before (C/H/M/L/U) | After (C/H/M/L/U) | Status | Patched Image |
|---|---|---|---|---|---|
| nightly | gpu | 30/385/1880/879/0 | 30/378/1827/828/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:nightly-20261205 |
| nightly | cpu | 39/677/2219/1463/0 | 39/674/2145/1461/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:nightly-20261205 |
| nightly | rocm | 39/687/3026/1536/0 | 39/674/2796/1501/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:nightly-20261205 |
| v0.34.0 | gpu | 35/527/2416/1163/0 | 30/378/1848/828/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.34.0-20261205 |
| v0.34.0 | cpu | 41/748/2479/1649/0 | 39/674/2145/1460/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.34.0-20261205 |
| v0.34.0 | rocm | 44/761/3186/1694/0 | 40/675/2796/1500/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.34.0-20261205 |
| v0.33.0 | gpu | 69/1063/3097/2189/0 | 30/378/1848/828/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.33.0-20261205 |
| v0.33.0 | cpu | 43/757/2511/1656/0 | 39/674/2145/1460/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.33.0-20261205 |
| v0.33.0 | rocm | 62/1038/2207/2150/0 | 40/675/1519/1489/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.33.0-20261205 |
| v0.32.0 | gpu | 72/1068/3103/2189/0 | 30/378/1848/828/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.32.0-20261205 |
| v0.32.0 | cpu | 63/1036/2819/2124/0 | 39/674/2145/1460/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.32.0-20261205 |
| v0.32.0 | rocm | 114/1549/3180/2922/0 | 40/675/1525/1484/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.32.0-20261205 |
| v0.31.0 | gpu | 95/1370/3478/2677/0 | 31/380/1854/829/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.31.0-20261205 |
| v0.31.0 | cpu | 68/1077/2880/2158/0 | 39/676/2151/1461/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.31.0-20261205 |
| v0.31.0 | rocm | 114/1564/3208/2943/0 | 40/677/1531/1485/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.31.0-20261205 |
| v0.30.0 | gpu | 100/1441/3632/2764/0 | 31/382/1855/828/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.30.0-20261205 |
| v0.30.0 | cpu | 7/50/49/13/0 | 0/4/10/2/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.30.0-20261205 |
| v0.30.0 | rocm | 114/1567/3256/2944/0 | 40/679/1532/1486/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.30.0-20261205 |
| v0.29.0 | gpu | 101/1449/3765/2763/0 | 31/382/1862/829/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.29.0-20261205 |
| v0.29.0 | cpu | 91/1349/3268/2540/0 | 39/678/2159/1459/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.29.0-20261205 |
| v0.29.0 | rocm | 115/1575/3308/2943/0 | 40/679/1539/1487/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.29.0-20261205 |
| v0.28.0 | gpu | 104/1474/3888/2812/0 | 31/382/1862/829/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.28.0-20261205 |
| v0.28.0 | cpu | 91/1350/3326/2545/0 | 39/678/2159/1459/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.28.0-20261205 |
| v0.28.0 | rocm | 114/1576/3338/2945/0 | 39/679/1537/1487/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.28.0-20261205 |
| v0.27.1 | gpu | 93/1369/3488/2625/0 | 40/678/2183/1489/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.27.1-20261205 |
| v0.27.1 | cpu | 91/1353/3339/2545/0 | 39/678/2161/1459/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.27.1-20261205 |
| v0.27.1 | rocm | 114/1577/3371/2954/0 | 39/679/1549/1497/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.27.1-20261205 |
| v0.27.0 | gpu | 93/1369/3488/2625/0 | 40/678/2183/1489/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.27.0-20261205 |
| v0.27.0 | cpu | 91/1353/3339/2545/0 | 39/678/2161/1459/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.27.0-20261205 |
| v0.27.0 | rocm | 114/1577/3371/2954/0 | 39/679/1549/1497/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.27.0-20261205 |
| v0.26.0 | gpu | 94/1375/3512/2627/0 | 40/678/2184/1490/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.26.0-20261205 |
| v0.26.0 | cpu | 92/1359/3382/2552/0 | 39/678/2162/1460/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.26.0-20261205 |
| v0.26.0 | rocm | 113/1573/3371/2953/0 | 39/679/1550/1497/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.26.0-20261205 |

<!-- scan-summary:end -->
