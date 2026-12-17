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
