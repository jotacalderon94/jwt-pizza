# Incident: 2026-12-01 21-49-24

## Summary

On December 1, 2026, the JWT Pizza production application experienced order fulfillment failures during the official chaos testing exercise initiated on November 30, 2026.

The application returned HTTP 500 responses when customers attempted to purchase pizzas because the external pizza factory failed to fulfill orders. The incident was detected through Grafana Cloud alerting, and email notifications were delivered through Grafana IRM.

The incident was classified as high severity because purchasing pizzas is a core functionality of the application. The observed incident lasted approximately five minutes from the HTTP error notification at 21:49 UTC until the corrective action was applied at approximately 21:54 UTC.

The service was restored by following the support URL provided in the factory error response. No application code or AWS infrastructure changes were required.

## Detection

Before initiating the official chaos exercise, I configured the following production monitoring alerts in Grafana:

| Alert | Threshold |
|---|---|
| JWT Pizza HTTP Errors | More than 2 HTTP 5xx errors within 5 minutes |
| JWT Pizza High CPU | Above 80% |
| JWT Pizza High Memory | Above 80% |
| JWT Pizza High Latency | Average endpoint response time above 2000 ms |

Grafana IRM was configured with an escalation chain to deliver email notifications.

At 21:49:24 UTC, the JWT Pizza HTTP Errors alert triggered and generated alert group #9. Four seconds later, the JWT Pizza High Latency alert also triggered, generating alert group #10.

The order fulfillment failure was observed directly through the production application's payment interface. The application displayed the following error message:

`Failed to fulfill order at factory`

The HTTP error alert provided the most relevant signal for investigating the incident.

Detection time could be improved by creating a dedicated alert for pizza factory failures using the existing `pizza_creation_failures_total` metric. This would provide a more specific indication of an order fulfillment problem instead of relying exclusively on general HTTP errors.

## Impact

During the incident, customers attempting to purchase pizzas could receive an error during checkout, preventing successful order fulfillment.

The production application remained accessible, but its primary purchasing functionality was affected.

The failure was reproduced through both the user interface and direct HTTP requests to the `/api/order` endpoint. Two consecutive single-pizza orders returned HTTP 500 responses.

The observed impact lasted approximately five minutes between detection and mitigation. The exact start time, total number of affected users, and percentage of failed customer transactions could not be determined from the available evidence.

No customer support ticket count was available.

## Timeline

All timestamps are recorded in Coordinated Universal Time (UTC). Approximate timestamps are identified with `~`.

| Date and time (UTC) | Event |
|---|---|
| December 1, before 06:00 | Production monitoring, Grafana IRM notifications, and controlled chaos testing were configured and validated. |
| December 1, early UTC hours | The official chaos testing exercise was requested through the vendor portal on November 30 MST. |
| 18:31:28 | A high-latency alert was triggered for the authentication endpoint. |
| 18:32:31 | The authentication latency alert was acknowledged. |
| 21:49:24 | Grafana triggered HTTP Errors alert group #9. |
| 21:49:26 | Grafana IRM confirmed successful notification delivery. |
| 21:49:28 | Grafana triggered High Latency alert group #10. |
| 21:49:30 | Grafana IRM confirmed successful delivery of the latency notification. |
| ~21:50 | Investigation continued after order fulfillment failures were observed through the production user interface. |
| ~21:53 | The order router implementation was inspected to identify the source of the error response. |
| ~21:54 | Two consecutive single-pizza orders returned HTTP 500 responses containing the `followLinkToEndChaos` field. |
| ~21:54 | The factory support URL was accessed, and the factory confirmed that the problem was resolved. |
| ~21:55 | The vendor portal returned to the `calm` state. |
| 21:55:24 | HTTP Errors alert group #11 was registered following the recent failed requests. |
| ~21:56 | Five consecutive pizza orders returned HTTP 200 responses, confirming service recovery. |
| ~22:03 | All five Grafana alert rules were verified to be in the Normal state. |
| ~22:07 | The HTTP Errors alert rule was checked again and confirmed to be Normal. |

Earlier authentication latency alerts were investigated during the monitoring period, but their relationship to the official chaos incident was not established.

## Response

I responded to the incident as the on-call engineer responsible for the JWT Pizza production environment.

After receiving the Grafana notifications, I acknowledged the alerts and investigated the order fulfillment failures through the production user interface, Grafana metrics, AWS ECS logs, and direct HTTP requests.

I inspected the implementation of `src/routes/orderRouter.js` to determine how the application handled unsuccessful responses from the external pizza factory.

The investigation revealed that the application returned HTTP 500 when the factory returned an unsuccessful HTTP response. The application also forwarded the factory's support URL through the `followLinkToEndChaos` response field.

I reproduced the failure using curl and obtained the support URL directly from the API response.

One obstacle during the investigation was that Grafana Loki returned an authentication error, limiting access to centralized application logs. AWS ECS logs and direct API responses were used as alternative diagnostic sources.

The incident was resolved without requiring additional engineers, application deployments, or infrastructure changes.

## Root cause

The identified cause of the incident was a simulated failure in the external JWT Pizza factory service during the official chaos testing exercise.

The JWT Pizza backend received an unsuccessful response from the factory when attempting to fulfill an order. The order router handled this response by incrementing the factory failure metric and returning HTTP 500 to the client.

The relevant application logic was:

```javascript
if (r.ok) {
  // Process successful order fulfillment.
} else {
  metrics.increment('pizza_creation_failures_total', {
    reason: 'factory'
  });

  res.status(500).send({
    message: 'Failed to fulfill order at factory',
    followLinkToEndChaos: j.reportUrl
  });
}
```

The following API response confirmed the source of the failure and provided the mechanism for resolving the chaos exercise:

```json
{
  "message": "Failed to fulfill order at factory",
  "followLinkToEndChaos": "[REDACTED SUPPORT URL]"
}
```

The external factory was identified as the failing dependency. However, the factory's internal technical failure was not disclosed, so a more specific internal root cause could not be established.

There was no evidence that an application code change or AWS infrastructure failure caused this incident.

## Resolution

The incident was resolved by accessing the support URL returned in the `followLinkToEndChaos` field of the failed order response.

The external factory returned the following confirmation:

```json
{
  "message": "Problem resolved. Pizza is back on the menu!"
}
```

After accessing the support URL, the vendor portal changed its chaos status from `chaotic` to `calm`.

To verify that the service had recovered, I submitted five consecutive single-pizza orders to the production API.

| Request | HTTP Status | Response Time |
|---|---|---|
| 1 | 200 | 544.870 ms |
| 2 | 200 | 249.248 ms |
| 3 | 200 | 251.635 ms |
| 4 | 200 | 420.641 ms |
| 5 | 200 | 226.212 ms |

All five requests succeeded, resulting in a 100% success rate for the recovery verification sample and an average response time of approximately 339 ms.

The Grafana HTTP Errors alert remained active temporarily because its evaluation window included requests that had failed before the corrective action was applied.

At approximately 22:03 UTC, all five Grafana alert rules were confirmed to be in the Normal state.

No application code or AWS infrastructure changes were necessary to restore service.

Time to mitigation could be reduced in future incidents by documenting the factory support URL recovery procedure in an incident response runbook.

## Prevention

Before the official chaos exercise, I performed a controlled chaos test using the administrative chaos endpoint. That test successfully generated HTTP 500 errors and verified that Grafana IRM notifications were working.

The controlled test and the official incident produced similar HTTP error symptoms, but they had different causes. The controlled test intentionally generated failures within the JWT Pizza application, while the official incident involved the external factory dependency.

No previous incident with the same confirmed factory failure was identified.

Because the official incident originated in an external dependency, preventing the underlying factory failure would require cooperation from the factory provider. However, improving dependency-specific monitoring and documenting the recovery procedure would reduce the time required to identify and mitigate similar incidents.

The existing HTTP error alert successfully detected the official incident. No immediate alert configuration changes were required to complete the exercise.

## Action items

The following corrective actions are proposed for future improvements. They were not required to restore service during this incident.

| Action item | Owner | Target completion | Status |
|---|---|---|---|
| Create a dedicated alert for pizza factory fulfillment failures using the existing failure metric. | JWT Pizza developer | Before the next chaos exercise | Proposed |
| Document the factory failure investigation and support URL recovery procedure in an incident response runbook. | JWT Pizza developer | Before the next chaos exercise | Proposed |
| Review Grafana Loki authentication to ensure centralized application logs are available during future incidents. | JWT Pizza developer | Before the next chaos exercise | Proposed |
| Evaluate the latency alert configuration to distinguish transient authentication delays from sustained service degradation. | JWT Pizza developer | Before the next chaos exercise | Proposed |

These action items are tracked in this incident report.