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

_Last scanned: 2026-12-12T00:37:14Z_ · [Full dashboard](https://a962702.github.io/vllm-security/)

| Version | Variant | Before (C/H/M/L/U) | After (C/H/M/L/U) | Status | Patched Image |
|---|---|---|---|---|---|
| nightly | gpu | 41/555/1870/1160/0 | 41/541/1811/1109/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:nightly-20261212 |
| nightly | cpu | 48/802/2138/1645/0 | 48/798/2057/1636/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:nightly-20261212 |
| nightly | rocm | 48/822/2896/1721/0 | 48/798/2714/1676/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:nightly-20261212 |
| v0.35.0 | gpu | 41/555/1875/1161/0 | 41/541/1811/1108/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.35.0-20261212 |
| v0.35.0 | cpu | 48/807/2176/1646/0 | 48/798/2057/1635/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.35.0-20261212 |
| v0.35.0 | rocm | 48/822/2897/1720/0 | 48/798/2714/1675/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.35.0-20261212 |
| v0.34.0 | gpu | 46/706/2489/1452/0 | 41/541/1850/1085/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.34.0-20261212 |
| v0.34.0 | cpu | 50/882/2478/1863/0 | 48/798/2057/1635/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.34.0-20261212 |
| v0.34.0 | rocm | 53/896/3201/1908/0 | 49/799/2714/1675/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.34.0-20261212 |
| v0.33.0 | gpu | 80/1242/3170/2478/0 | 41/541/1850/1085/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.33.0-20261212 |
| v0.33.0 | cpu | 52/891/2510/1870/0 | 48/798/2057/1635/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.33.0-20261212 |
| v0.33.0 | rocm | 71/1173/2212/2364/0 | 49/799/1433/1664/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.33.0-20261212 |
| v0.32.0 | gpu | 83/1247/3176/2478/0 | 41/541/1850/1085/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.32.0-20261212 |
| v0.32.0 | cpu | 72/1170/2818/2338/0 | 48/798/2057/1635/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.32.0-20261212 |
| v0.32.0 | rocm | 123/1683/3202/3136/0 | 49/799/1447/1657/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.32.0-20261212 |
| v0.31.0 | gpu | 106/1549/3550/2964/0 | 41/543/1856/1086/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.31.0-20261212 |
| v0.31.0 | cpu | 77/1211/2878/2370/0 | 48/800/2063/1636/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.31.0-20261212 |
| v0.31.0 | rocm | 123/1698/3229/3155/0 | 49/801/1453/1658/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.31.0-20261212 |
| v0.30.0 | gpu | 111/1620/3704/3051/0 | 41/545/1857/1085/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.30.0-20261212 |
| v0.30.0 | cpu | 7/50/53/36/0 | 0/4/10/2/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.30.0-20261212 |
| v0.30.0 | rocm | 123/1701/3277/3156/0 | 49/803/1454/1659/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.30.0-20261212 |
| v0.29.0 | gpu | 112/1628/3837/3050/0 | 41/545/1864/1086/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.29.0-20261212 |
| v0.29.0 | cpu | 100/1482/3233/2752/0 | 48/802/2070/1635/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.29.0-20261212 |
| v0.29.0 | rocm | 124/1709/3329/3155/0 | 49/803/1461/1660/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.29.0-20261212 |
| v0.28.0 | gpu | 115/1653/3960/3099/0 | 41/545/1864/1086/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.28.0-20261212 |
| v0.28.0 | cpu | 100/1483/3291/2757/0 | 48/802/2070/1635/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.28.0-20261212 |
| v0.28.0 | rocm | 123/1710/3359/3157/0 | 48/803/1459/1660/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.28.0-20261212 |
| v0.27.1 | gpu | 102/1503/3485/2836/0 | 48/802/2094/1663/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.27.1-20261212 |
| v0.27.1 | cpu | 100/1486/3304/2757/0 | 48/802/2072/1635/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.27.1-20261212 |
| v0.27.1 | rocm | 123/1711/3392/3166/0 | 48/803/1471/1670/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.27.1-20261212 |
| v0.27.0 | gpu | 102/1503/3485/2836/0 | 48/802/2094/1663/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.27.0-20261212 |
| v0.27.0 | cpu | 100/1486/3304/2757/0 | 48/802/2072/1635/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.27.0-20261212 |
| v0.27.0 | rocm | 123/1711/3392/3166/0 | 48/803/1471/1670/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.27.0-20261212 |

<!-- scan-summary:end -->
