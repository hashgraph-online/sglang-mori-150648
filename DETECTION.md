# Detection notes for CVE-2026-150648

Source: [How to fix CVE-2026-150648: SGLang Mori backend trusts any peer](https://hol.org/blog/sglang-mori-150648)

These notes help defenders spot exposure and possible abuse. They contain no attack steps.

## Exposure checks

- Inventory SGLang deployments and record the version. Versions 0.5.9 through 1.0.0 with the Mori disaggregation backend enabled are affected.
- Confirm which interfaces the bootstrap and transfer ports are bound to, and which networks can reach them.
- Flag any rule that allows these ports from outside the serving cluster's own address range.

## Signs worth investigating

- Prefill process memory that climbs steadily and never comes back down, without a matching rise in real request load.
- Out-of-memory restarts on prefill machines.
- Connections to the bootstrap or transfer ports from addresses that are not known prefill or decode machines.
- Requests to the bootstrap server's /route endpoint from unexpected hosts.
- Unusually large control frames arriving on the transfer ports, or a growing number of registered decode peers beyond the deployment's real size.
- Transfer bookkeeping for rooms that never received a request.

## Monitoring suggestions

- Alert on prefill process resident memory growth over a rolling window.
- Log and alert on new source addresses connecting to the coordination ports.
- Keep flow logs for the serving segment so connections can be reviewed after an incident.
