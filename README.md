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

_Last scanned: 2026-12-24T00:49:47Z_ · [Full dashboard](https://a962702.github.io/vllm-security/)

| Version | Variant | Before (C/H/M/L/U) | After (C/H/M/L/U) | Status | Patched Image |
|---|---|---|---|---|---|
| nightly | gpu | 43/611/1949/1218/0 | 43/595/1890/1167/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:nightly-20261224 |
| nightly | cpu | 50/840/2158/1696/0 | 50/837/2132/1694/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:nightly-20261224 |
| nightly | rocm | 50/863/3086/1780/0 | 50/837/2787/1732/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:nightly-20261224 |
| v0.35.0 | gpu | 44/613/2144/1248/0 | 44/597/1896/1191/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.35.0-20261224 |
| v0.35.0 | cpu | 51/848/2335/1709/0 | 51/839/2133/1693/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.35.0-20261224 |
| v0.35.0 | rocm | 51/864/3107/1783/0 | 51/838/2788/1731/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.35.0-20261224 |
| v0.34.0 | gpu | 49/767/2807/1539/0 | 44/598/1906/1168/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.34.0-20261224 |
| v0.34.0 | cpu | 53/926/2638/1926/0 | 51/840/2133/1693/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.34.0-20261224 |
| v0.34.0 | rocm | 56/939/3411/1971/0 | 52/840/2788/1731/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.34.0-20261224 |
| v0.33.0 | gpu | 83/1300/3487/2564/0 | 44/598/1906/1168/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.33.0-20261224 |
| v0.33.0 | cpu | 55/935/2670/1933/0 | 51/840/2133/1693/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.33.0-20261224 |
| v0.33.0 | rocm | 74/1216/2398/2426/0 | 52/841/1495/1719/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.33.0-20261224 |
| v0.32.0 | gpu | 85/1303/3492/2564/0 | 43/596/1905/1168/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.32.0-20261224 |
| v0.32.0 | cpu | 74/1211/2977/2401/0 | 50/838/2132/1693/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.32.0-20261224 |
| v0.32.0 | rocm | 125/1724/3376/3199/0 | 51/839/1516/1713/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.32.0-20261224 |
| v0.31.0 | gpu | 108/1605/3866/3050/0 | 43/598/1911/1169/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.31.0-20261224 |
| v0.31.0 | cpu | 79/1252/3037/2433/0 | 50/840/2138/1694/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.31.0-20261224 |
| v0.31.0 | rocm | 125/1739/3403/3218/0 | 51/841/1522/1714/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.31.0-20261224 |
| v0.30.0 | gpu | 113/1676/4020/3137/0 | 43/600/1912/1169/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.30.0-20261224 |
| v0.30.0 | cpu | 7/51/54/36/0 | 0/5/11/2/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.30.0-20261224 |
| v0.30.0 | rocm | 125/1742/3451/3219/0 | 51/843/1523/1715/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.30.0-20261224 |
| v0.29.0 | gpu | 114/1684/4153/3136/0 | 43/600/1919/1170/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.29.0-20261224 |
| v0.29.0 | cpu | 102/1523/3404/2815/0 | 50/842/2126/1693/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.29.0-20261224 |
| v0.29.0 | rocm | 126/1750/3503/3218/0 | 51/843/1530/1716/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.29.0-20261224 |
| v0.28.0 | gpu | 117/1709/4276/3185/0 | 43/600/1919/1170/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.28.0-20261224 |
| v0.28.0 | cpu | 102/1524/3462/2820/0 | 50/842/2126/1693/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.28.0-20261224 |
| v0.28.0 | rocm | 125/1751/3533/3220/0 | 50/843/1528/1716/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.28.0-20261224 |
| v0.27.1 | gpu | 104/1544/3667/2899/0 | 50/842/2156/1723/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.27.1-20261224 |
| v0.27.1 | cpu | 102/1527/3475/2820/0 | 50/842/2128/1693/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.27.1-20261224 |
| v0.27.1 | rocm | 125/1752/3575/3229/0 | 50/843/1530/1726/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.27.1-20261224 |
| v0.27.0 | gpu | 104/1544/3667/2899/0 | 50/842/2156/1723/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.27.0-20261224 |
| v0.27.0 | cpu | 102/1527/3475/2820/0 | 50/842/2128/1693/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.27.0-20261224 |
| v0.27.0 | rocm | 125/1752/3575/3229/0 | 50/843/1530/1726/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.27.0-20261224 |

<!-- scan-summary:end -->
