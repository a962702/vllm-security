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

_Last scanned: 2026-12-04T00:48:04Z_ · [Full dashboard](https://a962702.github.io/vllm-security/)

| Version | Variant | Before (C/H/M/L/U) | After (C/H/M/L/U) | Status | Patched Image |
|---|---|---|---|---|---|
| nightly | gpu | 30/372/1502/810/0 | 30/365/1449/759/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:nightly-20261204 |
| nightly | cpu | 39/669/1956/1410/0 | 39/666/1882/1408/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:nightly-20261204 |
| nightly | rocm | 39/679/2760/1484/0 | 39/666/2548/1448/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:nightly-20261204 |
| v0.34.0 | gpu | 35/514/2036/1095/0 | 30/365/1470/760/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.34.0-20261204 |
| v0.34.0 | cpu | 41/740/2190/1597/0 | 39/666/1882/1408/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.34.0-20261204 |
| v0.34.0 | rocm | 44/753/2896/1642/0 | 40/667/2548/1448/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.34.0-20261204 |
| v0.33.0 | gpu | 69/1050/2717/2121/0 | 30/365/1470/760/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.33.0-20261204 |
| v0.33.0 | cpu | 43/749/2222/1604/0 | 39/666/1882/1408/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.33.0-20261204 |
| v0.33.0 | rocm | 62/1030/1917/2098/0 | 40/667/1271/1437/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.33.0-20261204 |
| v0.32.0 | gpu | 72/1055/2723/2121/0 | 30/365/1470/760/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.32.0-20261204 |
| v0.32.0 | cpu | 63/1028/2530/2072/0 | 39/666/1882/1408/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.32.0-20261204 |
| v0.32.0 | rocm | 114/1541/2890/2870/0 | 40/667/1275/1432/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.32.0-20261204 |
| v0.31.0 | gpu | 95/1357/3098/2609/0 | 31/367/1476/761/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.31.0-20261204 |
| v0.31.0 | cpu | 68/1069/2591/2106/0 | 39/668/1888/1409/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.31.0-20261204 |
| v0.31.0 | rocm | 114/1556/2918/2891/0 | 40/669/1281/1433/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.31.0-20261204 |
| v0.30.0 | gpu | 100/1428/3252/2696/0 | 31/369/1477/760/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.30.0-20261204 |
| v0.30.0 | cpu | 7/50/47/13/0 | 0/4/8/2/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.30.0-20261204 |
| v0.30.0 | rocm | 114/1559/2966/2892/0 | 40/671/1282/1434/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.30.0-20261204 |
| v0.29.0 | gpu | 101/1436/3385/2695/0 | 31/369/1484/761/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.29.0-20261204 |
| v0.29.0 | cpu | 91/1341/2979/2488/0 | 39/670/1888/1407/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.29.0-20261204 |
| v0.29.0 | rocm | 115/1567/3018/2891/0 | 40/671/1289/1435/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.29.0-20261204 |
| v0.28.0 | gpu | 104/1461/3508/2744/0 | 31/369/1484/761/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.28.0-20261204 |
| v0.28.0 | cpu | 91/1342/3037/2493/0 | 39/670/1888/1407/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.28.0-20261204 |
| v0.28.0 | rocm | 114/1568/3048/2893/0 | 39/671/1287/1435/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.28.0-20261204 |
| v0.27.1 | gpu | 93/1361/3198/2573/0 | 40/670/1919/1437/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.27.1-20261204 |
| v0.27.1 | cpu | 91/1345/3050/2493/0 | 39/670/1890/1407/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.27.1-20261204 |
| v0.27.1 | rocm | 114/1569/3081/2902/0 | 39/671/1299/1445/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.27.1-20261204 |
| v0.27.0 | gpu | 93/1361/3198/2573/0 | 40/670/1919/1437/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.27.0-20261204 |
| v0.27.0 | cpu | 91/1345/3050/2493/0 | 39/670/1890/1407/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.27.0-20261204 |
| v0.27.0 | rocm | 114/1569/3081/2902/0 | 39/671/1299/1445/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.27.0-20261204 |
| v0.26.0 | gpu | 94/1367/3222/2575/0 | 40/670/1920/1438/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.26.0-20261204 |
| v0.26.0 | cpu | 92/1351/3093/2500/0 | 39/670/1891/1408/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.26.0-20261204 |
| v0.26.0 | rocm | 113/1565/3081/2901/0 | 39/671/1300/1445/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.26.0-20261204 |

<!-- scan-summary:end -->
