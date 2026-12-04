# Log Enrichment Project

A security-engineering project that collects failed-login telemetry, enriches source IP addresses with threat intelligence, and produces a structured output for triage.

![Visitors](https://api.visitorbadge.io/api/visitors?path=https://github.com/kittykrat/log-enrichment-lab&label=VISITORS&countColor=%23263759)

## Workflow

1. **PowerShell** — Read Windows Security Event ID `4625` and export source IP addresses to `suspect_ips.txt`.
2. **KQL** — Query Microsoft Sentinel `SigninLogs` for failed cloud sign-ins and project their IP addresses.
3. **Python** — Read the IP list, call a threat-intelligence API, and output high-risk candidates to `block_list.json`.

## Planned Structure

```text
powershell/
  gather_failed_logons.ps1
kql/
  failed_signins.kql
python/
  enrich_ips.py
data/
  suspect_ips.txt
  block_list.json
