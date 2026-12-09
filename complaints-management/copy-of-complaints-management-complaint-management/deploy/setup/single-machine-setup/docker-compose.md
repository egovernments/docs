# Docker Compose

### Option A: Docker Compose Setup Steps

{% stepper %}
{% step %}
### Clone the repository

```
git clone https://github.com/egovernments/Citizen-Complaint-Resolution-System.git
cd Citizen-Complaint-Resolution-System/local-setup
```
{% endstep %}

{% step %}
### Start all services

The command below pulls \~20 container images and starts them. The first run takes 5-10 minutes to download images.

```
docker compose up -d
```
{% endstep %}

{% step %}
### Wait for services to become healthy

```
# Watch containers until all show "healthy" (~3-5 minutes after images are pulled)
watch 'docker compose ps --format "table {{.Name}}\t{{.Status}}" | grep -v "Exited"'
```

**What to expect**: You'll see containers transition from `starting` to `healthy` one by one. All containers (except `digit-ui` which may show `unhealthy` initially) should show `(healthy)` within 5 minutes.

**How to know it's ready**: When you see all services show `(healthy)`, press `Ctrl+C` to exit the watch. Then verify:

```
# Run the health check script to confirm all services are up
bash scripts/health-check.sh http://localhost
```

Expected output: each service prints `OK` or `healthy`.
{% endstep %}

{% step %}
### Access the application

**Login to the UI**:

1. Open [http://localhost:18000/digit-ui/employee](http://localhost:18000/digit-ui/employee)
2. Select city: **City A**
3. Username: `ADMIN`
4. Password: `eGov@123`

| What                      | URL                                                                                  |
| ------------------------- | ------------------------------------------------------------------------------------ |
| DIGIT UI (Employee login) | [http://localhost:18000/digit-ui/employee](http://localhost:18000/digit-ui/employee) |
| Kong Gateway (API base)   | [http://localhost:18000](http://localhost:18000/)                                    |
| Gatus Health Dashboard    | [http://localhost:18889](http://localhost:18889/)                                    |
{% endstep %}

{% step %}
### Stop the stack

```
docker compose down                        # Stop (preserves data for next time)
docker compose down -v --remove-orphans    # Stop and delete ALL data (clean slate)
```
{% endstep %}
{% endstepper %}
