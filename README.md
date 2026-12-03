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

_Last scanned: 2026-12-03T00:36:52Z_ · [Full dashboard](https://a962702.github.io/vllm-security/)

| Version | Variant | Before (C/H/M/L/U) | After (C/H/M/L/U) | Status | Patched Image |
|---|---|---|---|---|---|
| nightly | gpu | 26/334/1610/752/0 | 26/327/1575/701/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:nightly-20261203 |
| nightly | cpu | 35/636/2063/1365/0 | 35/633/1975/1363/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:nightly-20261203 |
| nightly | rocm | 35/646/2841/1439/0 | 35/633/2642/1403/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:nightly-20261203 |
| v0.34.0 | gpu | 31/476/2133/1037/0 | 26/327/1596/702/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.34.0-20261203 |
| v0.34.0 | cpu | 37/707/2271/1552/0 | 35/633/1975/1363/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.34.0-20261203 |
| v0.34.0 | rocm | 40/720/2977/1597/0 | 36/634/2642/1403/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.34.0-20261203 |
| v0.33.0 | gpu | 65/1012/2814/2063/0 | 26/327/1596/702/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.33.0-20261203 |
| v0.33.0 | cpu | 39/716/2303/1559/0 | 35/633/1975/1363/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.33.0-20261203 |
| v0.33.0 | rocm | 58/997/1998/2053/0 | 36/634/1365/1392/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.33.0-20261203 |
| v0.32.0 | gpu | 68/1017/2820/2063/0 | 26/327/1596/702/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.32.0-20261203 |
| v0.32.0 | cpu | 59/995/2611/2027/0 | 35/633/1975/1363/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.32.0-20261203 |
| v0.32.0 | rocm | 110/1508/2971/2825/0 | 36/634/1368/1387/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.32.0-20261203 |
| v0.31.0 | gpu | 91/1319/3195/2551/0 | 27/329/1602/703/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.31.0-20261203 |
| v0.31.0 | cpu | 64/1036/2672/2061/0 | 35/635/1981/1364/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.31.0-20261203 |
| v0.31.0 | rocm | 110/1523/2999/2846/0 | 36/636/1374/1388/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.31.0-20261203 |
| v0.30.0 | gpu | 96/1390/3349/2638/0 | 27/331/1602/702/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.30.0-20261203 |
| v0.30.0 | cpu | 7/50/47/13/0 | 0/4/8/2/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.30.0-20261203 |
| v0.30.0 | rocm | 110/1526/3047/2847/0 | 36/638/1375/1389/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.30.0-20261203 |
| v0.29.0 | gpu | 97/1398/3482/2637/0 | 27/331/1609/703/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.29.0-20261203 |
| v0.29.0 | cpu | 87/1308/3060/2443/0 | 35/637/1981/1362/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.29.0-20261203 |
| v0.29.0 | rocm | 111/1534/3099/2846/0 | 36/638/1382/1390/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.29.0-20261203 |
| v0.28.0 | gpu | 100/1423/3605/2686/0 | 27/331/1609/703/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.28.0-20261203 |
| v0.28.0 | cpu | 87/1309/3118/2448/0 | 35/637/1981/1362/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.28.0-20261203 |
| v0.28.0 | rocm | 110/1535/3129/2848/0 | 35/638/1380/1390/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.28.0-20261203 |
| v0.27.1 | gpu | 89/1328/3279/2528/0 | 36/637/2012/1392/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.27.1-20261203 |
| v0.27.1 | cpu | 87/1312/3131/2448/0 | 35/637/1983/1362/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.27.1-20261203 |
| v0.27.1 | rocm | 110/1536/3162/2857/0 | 35/638/1392/1400/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.27.1-20261203 |
| v0.27.0 | gpu | 89/1328/3279/2528/0 | 36/637/2012/1392/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.27.0-20261203 |
| v0.27.0 | cpu | 87/1312/3131/2448/0 | 35/637/1983/1362/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.27.0-20261203 |
| v0.27.0 | rocm | 110/1536/3162/2857/0 | 35/638/1392/1400/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.27.0-20261203 |
| v0.26.0 | gpu | 90/1334/3303/2530/0 | 36/637/2013/1393/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.26.0-20261203 |
| v0.26.0 | cpu | 88/1318/3174/2455/0 | 35/637/1984/1363/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.26.0-20261203 |
| v0.26.0 | rocm | 109/1532/3162/2856/0 | 35/638/1393/1400/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.26.0-20261203 |

<!-- scan-summary:end -->
