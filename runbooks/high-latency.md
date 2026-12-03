
# Runbook: HighLatencyP95

## Meaning
The 95th percentile request latency exceeds 500 milliseconds
for at least one minute.

## Impact
Users experience slow API responses and degraded application performance.

## Investigation

1. Check Prometheus:
   http://localhost:9090/alerts

2. Query p95:
   ```promql
   job:http_request_duration_seconds:p95_1m{job="lab14-app"}
   ```

3. Find slow requests in Loki:
   ```logql
   {service="lab14-app"} | json | duration_ms > 500
   ```

4. Inspect application logs:
   ```bash
   docker compose logs --tail=100 lab14-app
   ```

## Resolution

- Investigate slow endpoints and dependencies.
- Check database response times and resource utilization.
- Disable artificial latency if enabled:
  ```bash
  curl -X POST "http://localhost:8000/chaos?slow_ms=0"
  ```
- Verify that p95 falls below 500 milliseconds.

## Escalation
Escalate to the backend/DevOps engineer if latency remains elevated.
Include slow request IDs and latency measurements.

