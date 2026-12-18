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

_Last scanned: 2026-12-18T00:37:49Z_ · [Full dashboard](https://a962702.github.io/vllm-security/)

| Version | Variant | Before (C/H/M/L/U) | After (C/H/M/L/U) | Status | Patched Image |
|---|---|---|---|---|---|
| nightly | gpu | 43/607/1962/1221/0 | 43/591/1903/1170/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:nightly-20261218 |
| nightly | cpu | 50/838/2140/1697/0 | 50/835/2138/1695/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:nightly-20261218 |
| nightly | rocm | 50/859/3053/1782/0 | 50/835/2794/1733/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:nightly-20261218 |
| v0.35.0 | gpu | 43/607/2099/1248/0 | 43/591/1908/1194/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.35.0-20261218 |
| v0.35.0 | cpu | 50/844/2282/1707/0 | 50/835/2138/1694/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.35.0-20261218 |
| v0.35.0 | rocm | 50/859/3054/1781/0 | 50/835/2794/1732/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.35.0-20261218 |
| v0.34.0 | gpu | 48/758/2757/1539/0 | 43/591/1918/1171/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.34.0-20261218 |
| v0.34.0 | cpu | 52/919/2584/1924/0 | 50/835/2138/1694/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.34.0-20261218 |
| v0.34.0 | rocm | 55/933/3358/1969/0 | 51/836/2794/1732/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.34.0-20261218 |
| v0.33.0 | gpu | 82/1291/3437/2564/0 | 43/591/1918/1171/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.33.0-20261218 |
| v0.33.0 | cpu | 54/928/2616/1931/0 | 50/835/2138/1694/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.33.0-20261218 |
| v0.33.0 | rocm | 73/1209/2348/2425/0 | 51/836/1501/1721/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.33.0-20261218 |
| v0.32.0 | gpu | 85/1296/3443/2564/0 | 43/591/1918/1171/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.32.0-20261218 |
| v0.32.0 | cpu | 74/1206/2924/2399/0 | 50/835/2138/1694/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.32.0-20261218 |
| v0.32.0 | rocm | 125/1719/3329/3197/0 | 51/836/1525/1714/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.32.0-20261218 |
| v0.31.0 | gpu | 108/1598/3817/3050/0 | 43/593/1924/1172/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.31.0-20261218 |
| v0.31.0 | cpu | 79/1247/2984/2431/0 | 50/837/2144/1695/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.31.0-20261218 |
| v0.31.0 | rocm | 125/1734/3356/3216/0 | 51/838/1531/1715/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.31.0-20261218 |
| v0.30.0 | gpu | 113/1669/3971/3137/0 | 43/595/1925/1172/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.30.0-20261218 |
| v0.30.0 | cpu | 7/50/53/36/0 | 0/4/10/2/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.30.0-20261218 |
| v0.30.0 | rocm | 125/1737/3404/3217/0 | 51/840/1532/1716/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.30.0-20261218 |
| v0.29.0 | gpu | 114/1677/4104/3136/0 | 43/595/1932/1173/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.29.0-20261218 |
| v0.29.0 | cpu | 102/1518/3349/2813/0 | 50/839/2130/1694/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.29.0-20261218 |
| v0.29.0 | rocm | 126/1745/3456/3216/0 | 51/840/1539/1717/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.29.0-20261218 |
| v0.28.0 | gpu | 117/1702/4227/3185/0 | 43/595/1932/1173/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.28.0-20261218 |
| v0.28.0 | cpu | 102/1519/3407/2818/0 | 50/839/2130/1694/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.28.0-20261218 |
| v0.28.0 | rocm | 125/1746/3486/3218/0 | 50/840/1537/1717/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.28.0-20261218 |
| v0.27.1 | gpu | 104/1539/3615/2897/0 | 50/839/2162/1724/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.27.1-20261218 |
| v0.27.1 | cpu | 102/1522/3420/2818/0 | 50/839/2132/1694/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.27.1-20261218 |
| v0.27.1 | rocm | 125/1747/3528/3227/0 | 50/840/1539/1727/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.27.1-20261218 |
| v0.27.0 | gpu | 104/1539/3615/2897/0 | 50/839/2162/1724/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.27.0-20261218 |
| v0.27.0 | cpu | 102/1522/3420/2818/0 | 50/839/2132/1694/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.27.0-20261218 |
| v0.27.0 | rocm | 125/1747/3528/3227/0 | 50/840/1539/1727/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.27.0-20261218 |

<!-- scan-summary:end -->
