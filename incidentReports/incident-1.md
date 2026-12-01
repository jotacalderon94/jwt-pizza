# Incident Report #1 — JWT Pizza

## Incident Summary

| Field | Details |
|---|---|
| Incident date | December 1, 2026 (expected) |
| Status | Pending |
| Severity | TBD |
| Affected service | TBD |
| Detection time | TBD |
| Acknowledgment time | TBD |
| Resolution time | TBD |
| Incident duration | TBD |
| Root cause | TBD |

## Preparation

Before initiating the official chaos testing exercise, I configured monitoring and alerting for the JWT Pizza production environment.

The following alerts were configured in Grafana:

| Alert | Threshold |
|---|---|
| HTTP Errors | More than 2 HTTP 5xx errors within 5 minutes |
| High CPU | Above 80% |
| High Memory | Above 80% |
| High Latency | Average endpoint response time above 2000 ms |

Grafana IRM was configured to send email notifications through an escalation chain.

I also verified the traffic simulation script against the production environment, including authentication, menu requests, and pizza orders.

The official chaos exercise was requested on November 30, 2026.

## Incident Detection

TBD — Describe how the incident was detected, which alert was triggered, and the observed symptoms.

## Impact

TBD — Describe the affected functionality, failed requests, performance degradation, and impact on users.

## Timeline

All timestamps are recorded in Mountain Standard Time (MST).

| Time | Event |
|---|---|
| TBD | Incident detected |
| TBD | Alert notification received |
| TBD | Alert acknowledged |
| TBD | Investigation started |
| TBD | Root cause identified |
| TBD | Corrective action applied |
| TBD | Service recovery verified |
| TBD | Incident resolved |

## Investigation and Root Cause

TBD — Describe the investigation process, relevant metrics, available logs, and evidence used to identify the root cause.

## Resolution

TBD — Describe the corrective actions taken to restore normal service operation.

## Recovery Verification

TBD — Describe how normal application behavior was verified after applying the corrective actions.

## Monitoring and Alerting Improvements

TBD — Evaluate whether the existing alerts detected the incident effectively and document any necessary improvements.

## Lessons Learned

TBD — Describe what was learned from the incident and how similar incidents could be detected or resolved more efficiently in the future.

## Evidence

TBD — Include relevant screenshots of Grafana metrics, IRM notifications, application behavior, and other diagnostic evidence.