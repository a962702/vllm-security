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

_Last scanned: 2026-12-17T00:36:38Z_ · [Full dashboard](https://a962702.github.io/vllm-security/)

| Version | Variant | Before (C/H/M/L/U) | After (C/H/M/L/U) | Status | Patched Image |
|---|---|---|---|---|---|
| nightly | gpu | 42/558/1946/1158/0 | 42/544/1887/1107/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:nightly-20261217 |
| nightly | cpu | 49/803/2074/1634/0 | 49/800/2073/1633/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:nightly-20261217 |
| nightly | rocm | 49/824/2979/1719/0 | 49/800/2734/1670/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:nightly-20261217 |
| v0.35.0 | gpu | 42/558/2002/1160/0 | 42/544/1887/1106/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.35.0-20261217 |
| v0.35.0 | cpu | 49/809/2212/1644/0 | 49/800/2072/1631/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.35.0-20261217 |
| v0.35.0 | rocm | 49/824/2980/1718/0 | 49/814/2974/1692/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.35.0-20261217 |
| v0.34.0 | gpu | 47/709/2660/1451/0 | 47/708/2652/1425/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.34.0-20261217 |
| v0.34.0 | cpu | 51/884/2514/1861/0 | 49/800/2072/1631/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.34.0-20261217 |
| v0.34.0 | rocm | 54/898/3284/1906/0 | 50/801/2734/1669/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.34.0-20261217 |
| v0.33.0 | gpu | 81/1242/3340/2476/0 | 42/544/1970/1083/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.33.0-20261217 |
| v0.33.0 | cpu | 53/893/2546/1868/0 | 49/800/2072/1631/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.33.0-20261217 |
| v0.33.0 | rocm | 72/1174/2276/2362/0 | 50/801/1440/1658/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.33.0-20261217 |
| v0.32.0 | gpu | 84/1247/3346/2476/0 | 42/544/1970/1083/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.32.0-20261217 |
| v0.32.0 | cpu | 73/1171/2854/2336/0 | 49/800/2072/1631/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.32.0-20261217 |
| v0.32.0 | rocm | 124/1684/3257/3134/0 | 50/801/1464/1651/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.32.0-20261217 |
| v0.31.0 | gpu | 107/1549/3720/2962/0 | 42/546/1976/1084/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.31.0-20261217 |
| v0.31.0 | cpu | 78/1212/2914/2368/0 | 49/802/2078/1632/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.31.0-20261217 |
| v0.31.0 | rocm | 124/1699/3284/3153/0 | 50/803/1470/1652/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.31.0-20261217 |
| v0.30.0 | gpu | 112/1620/3874/3049/0 | 42/548/2035/1086/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.30.0-20261217 |
| v0.30.0 | cpu | 7/50/53/36/0 | 0/4/10/2/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.30.0-20261217 |
| v0.30.0 | rocm | 124/1702/3332/3154/0 | 50/805/1471/1653/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.30.0-20261217 |
| v0.29.0 | gpu | 113/1628/4007/3048/0 | 42/548/1984/1085/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.29.0-20261217 |
| v0.29.0 | cpu | 101/1483/3280/2750/0 | 49/804/2063/1631/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.29.0-20261217 |
| v0.29.0 | rocm | 125/1710/3384/3153/0 | 50/805/1478/1654/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.29.0-20261217 |
| v0.28.0 | gpu | 116/1653/4130/3097/0 | 42/548/1984/1085/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.28.0-20261217 |
| v0.28.0 | cpu | 101/1484/3338/2755/0 | 49/804/2063/1631/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.28.0-20261217 |
| v0.28.0 | rocm | 124/1711/3414/3155/0 | 49/805/1476/1654/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.28.0-20261217 |
| v0.27.1 | gpu | 103/1504/3545/2834/0 | 49/804/2096/1661/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.27.1-20261217 |
| v0.27.1 | cpu | 101/1487/3351/2755/0 | 49/804/2065/1631/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.27.1-20261217 |
| v0.27.1 | rocm | 124/1712/3456/3164/0 | 49/805/1478/1664/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.27.1-20261217 |
| v0.27.0 | gpu | 103/1504/3545/2834/0 | 49/804/2096/1661/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai:v0.27.0-20261217 |
| v0.27.0 | cpu | 101/1487/3351/2755/0 | 49/804/2065/1631/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-cpu:v0.27.0-20261217 |
| v0.27.0 | rocm | 124/1712/3456/3164/0 | 49/805/1478/1664/0 | ok | ghcr.io/a962702/vllm-security/vllm-openai-rocm:v0.27.0-20261217 |

<!-- scan-summary:end -->
