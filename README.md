# CVE-2026-150648: SGLang Mori backend trusts any peer (defensive notes)

Defensive companion to the HOL writeup: **[How to fix CVE-2026-150648: SGLang Mori backend trusts any peer](https://hol.org/blog/sglang-mori-150648)**

This repository contains no exploit code or reproduction steps. It summarizes the public advisory and the network controls from the HOL post.

## Summary

| Field | Value |
| --- | --- |
| CVE | CVE-2026-150648 |
| Product | SGLang, Mori disaggregation backend (AMD ROCm prefill/decode split) |
| Weakness | CWE-306, missing authentication for a critical function |
| Affected versions | SGLang 0.5.9 through 1.0.0, only where the Mori disaggregation backend is in use |
| Fixed versions | None yet. No patched release as of December 13, 2026 |
| Severity | High, CVSS 7.1 (VulnCheck): adjacent network, no privileges, no user interaction |
| Impact | Memory exhaustion on the prefill machine and forged transfer bookkeeping. No confidentiality impact, no code execution |
| Advisories | CVE record (VulnCheck as CNA), GitHub advisory GHSA-qmmw-c72p-pcmh |
| Known exploitation | None reported against real deployments; not in the CISA KEV catalog (December 11, 2026 edition) |

The Mori backend's bootstrap server and per-rank transfer sockets accept coordination messages from any peer that can reach them. A peer that is not part of the deployment can enroll as a decode machine, and the registration's memory descriptor list has no size cap, so the prefill process can be made to hold large amounts of memory it never releases.

## What to do now

1. Keep the bootstrap HTTP port and the per-rank transfer ports on a network segment that only the deployment's own machines can reach, with firewall rules to match.
2. Check who can reach the bootstrap port today. If any host outside the serving cluster can reach it, segmentation is not finished.
3. Watch the SGLang project and GitHub advisory GHSA-qmmw-c72p-pcmh for a patched release, and upgrade when it ships.
4. If you do not use the Mori backend, this CVE does not apply to your deployment.

See [MITIGATION.md](MITIGATION.md) and [DETECTION.md](DETECTION.md).

## How HOL Guard helps

AI coding agents write deployment manifests, firewall rules, and launch commands for model servers on your behalf. HOL Guard sits between the agent and your machine and checks risky steps before they run, such as binding SGLang's disaggregation bootstrap port to all interfaces, opening its transfer ports in a security group, or pinning an SGLang version in the affected range with the Mori backend enabled. Guard can flag or block that step so you can review it first.

- Download HOL Guard (free and open source): https://hol.org/guard/install

## References

- HOL writeup: https://hol.org/blog/sglang-mori-150648
- CVE record: https://www.cve.org/CVERecord?id=CVE-2026-150648
- GitHub advisory: GHSA-qmmw-c72p-pcmh

Maintained by [Hashgraph Online (HOL)](https://hol.org).
