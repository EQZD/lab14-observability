
# Runbook: HighErrorRate

## Meaning
More than 2% of application requests return HTTP 5xx errors.
The alert requires a request rate above 0.5 requests per second.

## Impact
Users may experience failed order requests, timeouts or unavailable functionality.

## Investigation

1. Check Prometheus alert:
   - http://localhost:9090/alerts

2. Check error ratio:
   ```promql
   job:http_errors:ratio_rate1m{job="lab14-app"}
   ```

3. Check request rate:
   ```promql
   job:http_requests:rate1m{job="lab14-app"}
   ```

4. Find failed requests in Loki:
   ```logql
   {service="lab14-app"} | json | status >= 500
   ```

5. Check application logs:
   ```bash
   docker compose logs --tail=100 lab14-app
   ```

## Resolution

- Check application and database connectivity.
- Investigate 503 errors and recent changes.
- Disable fault injection if enabled:
  ```bash
  curl -X POST "http://localhost:8000/chaos?error_rate=0"
  ```
- Verify that the 5xx ratio falls below 2%.

## Escalation
Escalate to the backend/on-call engineer if errors persist.
Include timestamps, request IDs and relevant logs.

