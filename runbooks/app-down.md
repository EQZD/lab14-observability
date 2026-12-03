
# Runbook: AppDown

## Meaning
Prometheus cannot scrape the lab14-app target.
The target is down or no target series exist.

## Impact
The application is unavailable and users cannot access its API.

## Investigation

1. Check Prometheus targets:
   http://localhost:9090/targets

2. Check the alert:
   http://localhost:9090/alerts

3. Check container status:
   ```bash
   docker compose ps
   ```

4. Inspect application logs:
   ```bash
   docker compose logs --tail=100 lab14-app
   ```

5. Check application health:
   ```bash
   curl http://localhost:8000/healthz
   ```

## Resolution

- Restart the application:
  ```bash
  docker compose start lab14-app
  ```

- If the container exited, inspect its logs and use:
  ```bash
  docker compose up -d lab14-app
  ```

- Verify that the Prometheus target returns to UP.
- Confirm that AppDown becomes RESOLVED.

## Escalation
Escalate to the backend/DevOps on-call engineer if the service
does not recover. Provide container logs and incident timestamps.

