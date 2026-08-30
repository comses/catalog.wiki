# CoMSES Model Library Backup & Restore Playbook

This playbook describes how to migrate a production CoMSES Model Library instance from one server to another with minimal downtime.

## Prerequisites

* New server provisioned
* Docker and Docker Compose installed
* Repository checked out
* Production `.env` available
* SSH access to both servers

## Data to Preserve

The deployment consists of:

* PostgreSQL database
* Uploaded media and user content
* Application configuration (`.env`)
* TLS certificates (if terminating on the host)
* Scheduled jobs (if managed outside Docker)

The application image itself should **not** be backed up. It should be rebuilt from Git.

---

# Backup

## 1. Enable Maintenance Mode

Stop writes before taking the final backup.

If maintenance mode is not available, stop the application containers while leaving PostgreSQL running.

---

## 2. Backup PostgreSQL

Create a compressed database dump.

```bash
docker compose exec -T postgres \
    pg_dump -Fc \
    -U "$POSTGRES_USER" \
    "$POSTGRES_DB" \
    > catalog-$(date +%F).dump
```

Using the PostgreSQL custom format (`-Fc`) is recommended because it supports parallel restore and selective object restoration.

---

## 3. Backup Uploaded Files

Archive the persistent upload volume.

Example:

```bash
docker run --rm \
    -v catalog_uploads:/data:ro \
    -v "$PWD:/backup" \
    alpine \
    tar czf /backup/catalog-uploads-$(date +%F).tar.gz \
    -C /data .
```

Adjust the Docker volume name to match the deployment.

---

## 4. Save Configuration

Copy:

* `.env`
* compose overrides
* nginx configuration
* TLS certificates (if applicable)

---

## 5. Verify Backup

Verify both backups before migration.

```bash
pg_restore --list catalog-YYYY-MM-DD.dump

tar tzf catalog-uploads-YYYY-MM-DD.tar.gz >/dev/null
```

---

# Restore

## 1. Clone Repository

```bash
git clone https://github.com/comses/catalog.git
cd catalog
```

---

## 2. Copy Configuration

Restore:

* `.env`
* compose overrides
* nginx configuration

Update any hostnames or IP addresses as needed.

---

## 3. Build Images

```bash
docker compose build
```

or pull published images if using a registry.

---

## 4. Start Infrastructure

Start PostgreSQL first.

```bash
docker compose up -d postgres
```

Wait until PostgreSQL reports healthy.

---

## 5. Restore Database

```bash
cat catalog-YYYY-MM-DD.dump | \
docker compose exec -T postgres \
    pg_restore \
        --clean \
        --if-exists \
        -U "$POSTGRES_USER" \
        -d "$POSTGRES_DB"
```

---

## 6. Restore Uploaded Files

Extract the upload archive into the uploads volume.

Example:

```bash
docker run --rm \
    -v catalog_uploads:/data \
    -v "$PWD:/backup" \
    alpine \
    sh -c "cd /data && tar xzf /backup/catalog-uploads-YYYY-MM-DD.tar.gz"
```

---

## 7. Start Application

```bash
docker compose up -d
```

---

## 8. Run Database Migrations

```bash
docker compose exec web python manage.py migrate
```

---

## 9. Collect Static Files

If required by the deployment:

```bash
docker compose exec web python manage.py collectstatic --noinput
```

---

# Validation

Verify:

* Homepage loads
* Login works
* Search works
* Uploaded files are accessible
* Model downloads function
* Background workers are running
* Scheduled jobs execute correctly

---

# Cutover

1. Stop the old server.
2. Update DNS or load balancer.
3. Verify the new deployment.
4. Monitor logs for errors.

---

# Rollback

If validation fails:

1. Re-enable the old server.
2. Restore DNS.
3. Preserve the failed deployment for debugging.
4. Repeat the migration after correcting the issue.

---

# Backup Retention

Maintain at least:

* Daily database backups
* Uploaded media backups
* Off-site backup copies
* Periodic test restores

A backup should not be considered valid until it has been successfully restored and verified.
