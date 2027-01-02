# Chatgpt DNS Maintenance Report

Generated: `2027-01-02T06:57:25Z`

## DNS lifecycle

| State | Hosts |
|---|---:|
| Active | 333 |
| Pending | 1 |
| Suspect | 1 |
| Quarantine | 10 |
| Excluded | 0 |
| Expired | 20 |

## HTTPS/TLS observation

| State | Hosts |
|---|---:|
| Alive | 299 |
| Unknown | 0 |
| Suspect | 0 |
| Dead | 34 |

## Stability window

The score is based on measured HTTPS/TLS checks within the configured calendar-day window. SKIPPED observations are excluded.

Measured hosts: **333**
Average stability: **89.8%**

## Current HTTPS/TLS failures

| Type | Hosts |
|---|---:|
| TIMEOUT | 31 |
| TLS_CERT_ERROR | 2 |
| TLS_ERROR | 1 |

### Failure details

| Hostname | State | Since | Observations | Last error | IPv4 | Stability | Samples |
|---|---|---|---:|---|---|---:|---:|
| `cdn.staging.openai.com` | dead | `2026-10-14T02:05:56Z` | 192 | TLS_CERT_ERROR | 150.171.109.183, 150.171.110.195, 150.171.110.212 | 0.0 | 34 |
| `codex-portals.gateway.unified-101.api.openai.com` | dead | `2026-10-30T22:35:24Z` | 131 | TIMEOUT | 4.201.200.182 | 0.0 | 34 |
| `codex-portals.gateway.unified-11.api.openai.com` | dead | `2026-10-30T06:17:53Z` | 133 | TIMEOUT | 172.183.35.77 | 0.0 | 34 |
| `codex-portals.gateway.unified-119.api.openai.com` | dead | `2026-10-30T06:17:53Z` | 133 | TIMEOUT | 51.57.76.34 | 0.0 | 34 |
| `codex-portals.gateway.unified-12.api.openai.com` | dead | `2026-10-30T22:35:24Z` | 131 | TIMEOUT | 172.214.151.156 | 0.0 | 34 |
| `codex-portals.gateway.unified-120.api.openai.com` | dead | `2026-10-30T22:35:24Z` | 131 | TIMEOUT | 4.242.230.113 | 0.0 | 34 |
| `codex-portals.gateway.unified-134.api.openai.com` | dead | `2026-10-30T22:35:24Z` | 131 | TIMEOUT | 74.248.133.45 | 0.0 | 34 |
| `codex-portals.gateway.unified-135.api.openai.com` | dead | `2026-11-13T19:58:02Z` | 99 | TIMEOUT | 20.215.50.117 | 0.0 | 34 |
| `codex-portals.gateway.unified-143.api.openai.com` | dead | `2026-10-30T22:35:24Z` | 131 | TIMEOUT | 74.248.123.18 | 0.0 | 34 |
| `codex-portals.gateway.unified-156.api.openai.com` | dead | `2026-10-29T22:55:07Z` | 134 | TIMEOUT | 20.211.198.50 | 0.0 | 34 |
| `codex-portals.gateway.unified-158.api.openai.com` | dead | `2026-10-29T22:55:07Z` | 134 | TIMEOUT | 85.211.195.189 | 0.0 | 34 |
| `codex-portals.gateway.unified-160.api.openai.com` | dead | `2026-10-30T06:17:53Z` | 133 | TIMEOUT | 20.206.107.238 | 0.0 | 34 |
| `codex-portals.gateway.unified-166.api.openai.com` | dead | `2026-10-30T22:35:24Z` | 131 | TIMEOUT | 52.234.28.116 | 0.0 | 34 |
| `codex-portals.gateway.unified-219.api.openai.com` | dead | `2026-11-08T18:01:35Z` | 110 | TIMEOUT | 134.138.50.72 | 0.0 | 34 |
| `codex-portals.gateway.unified-24.api.openai.com` | dead | `2026-10-30T06:17:53Z` | 133 | TIMEOUT | 74.248.138.237 | 0.0 | 34 |
| `codex-portals.gateway.unified-248.api.openai.com` | dead | `2026-11-20T07:39:33Z` | 85 | TIMEOUT | 20.127.115.12 | 0.0 | 34 |
| `codex-portals.gateway.unified-249.api.openai.com` | dead | `2026-11-08T18:01:35Z` | 110 | TIMEOUT | 172.190.64.37 | 0.0 | 34 |
| `codex-portals.gateway.unified-26.api.openai.com` | dead | `2026-10-30T22:35:24Z` | 131 | TIMEOUT | 72.146.36.89 | 0.0 | 34 |
| `codex-portals.gateway.unified-41.api.openai.com` | dead | `2026-10-23T01:48:02Z` | 157 | TIMEOUT | 52.248.65.112 | 0.0 | 34 |
| `codex-portals.gateway.unified-42.api.openai.com` | dead | `2026-10-28T22:46:28Z` | 137 | TIMEOUT | 13.84.242.214 | 0.0 | 34 |
| `codex-portals.gateway.unified-43.api.openai.com` | dead | `2026-10-29T06:17:46Z` | 136 | TIMEOUT | 13.65.189.203 | 0.0 | 34 |
| `codex-portals.gateway.unified-73.api.openai.com` | dead | `2026-10-29T06:17:46Z` | 136 | TIMEOUT | 172.204.24.16 | 0.0 | 34 |
| `codex-portals.gateway.unified-74.api.openai.com` | dead | `2026-10-28T22:46:28Z` | 137 | TIMEOUT | 4.197.236.184 | 0.0 | 34 |
| `codex-portals.gateway.unified-75.api.openai.com` | dead | `2026-10-29T06:17:46Z` | 136 | TIMEOUT | 48.218.32.133 | 0.0 | 34 |
| `codex-portals.gateway.unified-80.api.openai.com` | dead | `2026-10-29T22:55:07Z` | 134 | TIMEOUT | 20.68.52.70 | 0.0 | 34 |
| `codex-portals.gateway.unified-84.api.openai.com` | dead | `2026-10-30T06:17:53Z` | 133 | TIMEOUT | 4.201.114.119 | 0.0 | 34 |
| `codex-portals.gateway.unified-87.api.openai.com` | dead | `2026-10-30T22:35:24Z` | 131 | TIMEOUT | 4.190.157.198 | 0.0 | 34 |
| `codex-portals.gateway.unified-92.api.openai.com` | dead | `2026-10-28T22:46:28Z` | 137 | TIMEOUT | 4.201.225.205 | 0.0 | 34 |
| `codex-portals.gateway.unified-93.api.openai.com` | dead | `2026-10-29T06:17:46Z` | 136 | TIMEOUT | 4.201.180.103 | 0.0 | 34 |
| `codex-portals.gateway.unified-94.api.openai.com` | dead | `2026-10-29T22:55:07Z` | 134 | TIMEOUT | 4.194.136.111 | 0.0 | 34 |
| `codex-portals.gateway.unified-95.api.openai.com` | dead | `2026-10-29T06:17:46Z` | 136 | TIMEOUT | 4.197.163.90 | 0.0 | 34 |
| `codex-portals.gateway.unified-96.api.openai.com` | dead | `2026-10-30T06:17:53Z` | 133 | TIMEOUT | 4.190.201.17 | 0.0 | 34 |
| `responsesapi-cert-publisher.gateway-passthrough.unified-0.api.openai.com` | dead | `2026-08-21T17:58:03Z` | 393 | TLS_ERROR | 13.65.2.22 | 0.0 | 34 |
| `tore-argo-mcp.oaistatsig.com` | dead | `2026-09-15T01:47:48Z` | 297 | TLS_CERT_ERROR | 107.178.243.93 | 0.0 | 34 |

## Discovery

Discovery state updated: `2027-01-02T06:57:25Z`

## Notes

- Public active DNS file: `ChatGPT_DNS`.
- DNS lifecycle is time-based and does not depend on how many times per day the workflow runs.
- Hostname policy exclusions are semantic decisions and are tracked separately from DNS quarantine.
- HTTPS/TLS health is observational and never removes a hostname from the public DNS file.
