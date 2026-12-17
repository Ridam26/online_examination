# P1-20240523-PaymentGateway — Blameless Post-Mortem

## Incident summary
On 23 May 2024, the Payment Processing Gateway became unable to process payments for all tenants for approximately three hours. Approximately 15,000 transactions failed or timed out. Service recovered after capacity was increased and traffic was split across a second, larger VM; the queued work then began to drain.

## Root cause
A burst of payment requests from one high-volume tenant (T-882-C) overwhelmed the gateway's single application VM. The monolithic service had no per-tenant admission control, rate limit, or queue isolation, so the tenant's request backlog consumed shared compute and database connection-pool capacity. As requests accumulated, connection acquisition timed out and latency spread to otherwise unrelated tenants. This is a shared-resource exhaustion failure, not an individual error by an operator or tenant.

## Contributing factors
1. **Synchronous dependency and shared database pressure:** Each request performed synchronous work, including calls to the external payment processor, while holding application resources. Slow downstream work increased request duration and concurrency; the shared Azure SQL database and connection pool became additional contention points.
2. **Insufficient operational signals and recovery controls:** Broad CPU/latency/timeout alerts generated noise without identifying the affected tenant or saturation point. The single-VM deployment had no automated horizontal scaling or standard failover/runbook, delaying diagnosis and recovery.

## Impact
All tenants experienced payment-processing disruption for about three hours, with an estimated 15,000 failed transactions. The incident affected the platform's critical money-movement workflow and reduced confidence in service isolation and alert quality. Transaction outcomes should be reconciled against the payment processor before any retry to avoid duplicate charges.

## Log analysis — KQL
```kusto
AppTraces
| where TimeGenerated between (datetime(2024-05-23 13:55:00Z) .. datetime(2024-05-23 17:05:00Z))
| where OperationName == "ProcessPayment"
| summarize
    Requests = count(),
    Errors = countif(Level =~ "Error"),
    AvgDurationMs = avg(DurationMs),
    P95DurationMs = percentile(DurationMs, 95),
    MaxDurationMs = max(DurationMs)
  by TenantId, bin(TimeGenerated, 5m)
| order by TimeGenerated asc, Requests desc
```

**What it shows:** This query compares request volume, error count, and latency by tenant in five-minute windows. It can reveal whether T-882-C's traffic or latency rises ahead of the wider timeout/error wave, and whether the impact then spreads to other tenants. (If the workspace uses a different timestamp column, replace `TimeGenerated` with the table's actual timestamp field.)

## Corrective actions
1. **Introduce tenant-aware admission control:** Apply per-tenant rate limits, concurrency quotas, and bounded queues with fair scheduling; return controlled `429`/`Retry-After` responses when a tenant exceeds its allowance. Give each tenant a configurable capacity tier and prevent one tenant from exhausting shared worker or database pools.
2. **Decouple and scale the processing path:** Put accepted payment commands onto Azure Service Bus queues, process them with stateless workers on Azure Kubernetes Service (or Azure Container Apps) with autoscaling based on queue depth and oldest-message age. Use bounded concurrency, retry with exponential backoff and jitter, dead-letter handling, and idempotency keys. Keep payment-provider calls outside long-lived database transactions.
3. **Improve diagnosis and recovery readiness:** Emit structured, correlated telemetry (tenant ID, operation, dependency, queue age, retry count, outcome; avoid cardholder data), build tenant-aware dashboards and actionable alerts, and document/test runbooks for scaling, queue draining, processor degradation, and transaction reconciliation. Add load tests that include noisy-neighbor scenarios.

## Learning
The design allowed a single tenant's workload to become a platform-wide failure. The corrective direction is to make capacity, queues, limits, telemetry, and recovery explicit platform capabilities so that overload is contained rather than propagated.





# Part 3 — Key Alert Definitions

The following are initial production thresholds; validate and tune them against normal peak-hour baselines and agreed SLOs. Route alerts to the service owner with tenant, queue, region, and deployment dimensions where available. Use alert grouping/suppression to avoid paging repeatedly for the same sustained condition.

## Alert 1 — Tenant queue saturation / noisy-neighbor detection
- **Signal / metric:** Per-tenant payment queue depth (or oldest enqueued message age) from the payment worker/queue telemetry.
- **Threshold:** Critical when any tenant's queue depth is above **1,000 messages for 5 consecutive minutes**, OR its oldest message age exceeds **60 seconds for 5 minutes**. (Use the age condition as the primary SLO signal if queue sizes vary by tenant.)
- **Severity:** Sev 2 / High (page the on-call; escalate to Sev 1 if the shared payment SLO is breached or multiple tenants are affected).
- **Why it matters:** It identifies a tenant's growing backlog before the backlog consumes shared worker capacity and causes cross-tenant latency or timeouts.

## Alert 2 — Payment processing failure / latency SLO burn
- **Signal / metric:** Payment API server-side failure rate (5xx + timed-out requests divided by total requests) and/or p95 end-to-end processing latency, measured over a rolling five-minute window.
- **Threshold:** Critical when **5xx/time-out rate exceeds 5% for 5 consecutive minutes** with at least 100 requests, OR p95 latency exceeds **2 seconds for 5 consecutive minutes**.
- **Severity:** Sev 1 / Critical (page primary and secondary on-call; notify incident commander).
- **Why it matters:** It detects customer-visible degradation even when infrastructure CPU appears healthy, and catches the point where queue or dependency pressure is affecting payment outcomes.

## Implementation notes
- Add dimensions for `TenantId`, operation, region, and dependency, but avoid creating one alert per tenant; use dynamic thresholding or a single alert with top-affected-tenant context.
- For Azure Monitor, implement queue metrics as metric alerts where available and request-rate/latency signals as Application Insights / Log Analytics scheduled-query alerts.
- Include actionable alert descriptions: dashboard link, runbook, affected tenant(s), current queue age/depth, error rate, and recent deployment information.
- The two rules complement each other: Alert 1 is an early leading indicator of overload; Alert 2 confirms customer impact.
