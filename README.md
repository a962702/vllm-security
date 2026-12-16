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

_Last scanned: 2026-12-16T00:48:18Z_ · [Full dashboard](https://a962702.github.io/vllm-security/)

| Version | Variant | Before (C/H/M/L/U) | After (C/H/M/L/U) | Status | Patched Image |
|---|---|---|---|---|---|
| nightly | gpu | 42/558/1947/1159/0 | 42/544/1888/1108/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:nightly-20261216 |
| nightly | cpu | 49/804/2155/1643/0 | 49/800/2075/1634/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:nightly-20261216 |
| nightly | rocm | 49/824/2958/1719/0 | 49/800/2728/1672/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:nightly-20261216 |
| v0.35.0 | gpu | 42/558/1989/1160/0 | 42/544/1888/1107/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.35.0-20261216 |
| v0.35.0 | cpu | 49/809/2203/1644/0 | 49/800/2075/1633/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.35.0-20261216 |
| v0.35.0 | rocm | 49/824/2959/1718/0 | 49/800/2728/1671/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.35.0-20261216 |
| v0.34.0 | gpu | 47/709/2644/1451/0 | 42/544/1968/1084/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.34.0-20261216 |
| v0.34.0 | cpu | 51/884/2505/1861/0 | 49/800/2075/1633/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.34.0-20261216 |
| v0.34.0 | rocm | 54/898/3263/1906/0 | 50/801/2728/1671/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.34.0-20261216 |
| v0.33.0 | gpu | 81/1242/3324/2476/0 | 42/544/1968/1084/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.33.0-20261216 |
| v0.33.0 | cpu | 53/893/2537/1868/0 | 49/800/2075/1633/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.33.0-20261216 |
| v0.33.0 | rocm | 72/1174/2272/2362/0 | 50/801/1451/1660/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.33.0-20261216 |
| v0.32.0 | gpu | 84/1247/3330/2476/0 | 42/544/1968/1084/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.32.0-20261216 |
| v0.32.0 | cpu | 73/1171/2845/2336/0 | 49/800/2075/1633/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.32.0-20261216 |
| v0.32.0 | rocm | 124/1684/3255/3134/0 | 50/801/1477/1653/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.32.0-20261216 |
| v0.31.0 | gpu | 107/1549/3704/2962/0 | 42/546/1974/1085/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.31.0-20261216 |
| v0.31.0 | cpu | 78/1212/2905/2368/0 | 49/802/2081/1634/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.31.0-20261216 |
| v0.31.0 | rocm | 124/1699/3282/3153/0 | 50/803/1483/1654/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.31.0-20261216 |
| v0.30.0 | gpu | 112/1620/3858/3049/0 | 42/548/1975/1084/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.30.0-20261216 |
| v0.30.0 | cpu | 7/50/53/36/0 | 0/4/10/2/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.30.0-20261216 |
| v0.30.0 | rocm | 124/1702/3330/3154/0 | 50/805/1484/1655/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.30.0-20261216 |
| v0.29.0 | gpu | 113/1628/3991/3048/0 | 42/548/1982/1085/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.29.0-20261216 |
| v0.29.0 | cpu | 101/1483/3271/2750/0 | 49/804/2066/1633/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.29.0-20261216 |
| v0.29.0 | rocm | 125/1710/3382/3153/0 | 50/805/1491/1656/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.29.0-20261216 |
| v0.28.0 | gpu | 116/1653/4114/3097/0 | 42/548/1982/1085/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.28.0-20261216 |
| v0.28.0 | cpu | 101/1484/3329/2755/0 | 49/804/2066/1633/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.28.0-20261216 |
| v0.28.0 | rocm | 124/1711/3412/3155/0 | 49/805/1489/1656/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.28.0-20261216 |
| v0.27.1 | gpu | 103/1504/3536/2834/0 | 49/804/2101/1661/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.27.1-20261216 |
| v0.27.1 | cpu | 101/1487/3342/2755/0 | 49/804/2068/1633/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.27.1-20261216 |
| v0.27.1 | rocm | 124/1712/3454/3164/0 | 49/805/1491/1666/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.27.1-20261216 |
| v0.27.0 | gpu | 103/1504/3536/2834/0 | 49/804/2101/1661/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.27.0-20261216 |
| v0.27.0 | cpu | 101/1487/3342/2755/0 | 49/804/2068/1633/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.27.0-20261216 |
| v0.27.0 | rocm | 124/1712/3454/3164/0 | 49/805/1491/1666/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.27.0-20261216 |

<!-- scan-summary:end -->
