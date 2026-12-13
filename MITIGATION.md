# Mitigation for CVE-2026-150648

Source: [How to fix CVE-2026-150648: SGLang Mori backend trusts any peer](https://hol.org/blog/sglang-mori-150648)

No patched SGLang release exists yet. Until one does, reachability is the control. It holds until the code gains an authentication check.

## 1. Segment the coordination ports

- Place the Mori bootstrap HTTP port and every per-rank transfer port on a network segment reachable only by the deployment's own prefill and decode machines.
- Enforce it with host firewall rules or cloud security groups that allow those ports only from the cluster's own addresses.
- Do not expose these ports through load balancers, ingress controllers, or shared VPC peering.

## 2. Confirm the segmentation

- List every host and network that can open a connection to the bootstrap port. In the public report it listened on port 8998 on all interfaces.
- If anything beyond the cluster's own machines can reach it, tighten the rules and check again.
- Repeat the check for the transfer ports used by each rank.

## 3. Reduce shared-network exposure

- An attacker only needs to be on a network adjacent to the serving machines. Keep unrelated workloads, jump hosts, and user devices off the serving segment.

## 4. Upgrade when a fix ships

- Watch the SGLang releases and GitHub advisory GHSA-qmmw-c72p-pcmh.
- A fix has been proposed upstream that caps descriptor list sizes and rejects empty registrations. Move to the patched release once it is published, and keep the network controls in place as defense in depth.

## Not using Mori?

The flaw is in the Mori disaggregation backend only. Deployments on other backends do not use this registration path.
