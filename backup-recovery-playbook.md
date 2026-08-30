# CoMSES Model Library Production Migration Playbook

This document describes the procedure for migrating a production CoMSES Model Library deployment from one server to another.

## Prerequisites

* New host provisioned
* Docker Engine and Docker Compose installed
* Repository checked out on the new host
* Production `.env` copied to the new host
* Docker secrets copied to the new host
* DNS TTL lowered (optional but recommended)

## Persistent Data

The following must be preserved:

* PostgreSQL database (`db` service)
* User-uploaded media
* Docker secrets
* `.env`
* Reverse proxy / TLS configuration (if managed outside Docker)

The application images should be rebuilt or pulled from the registry rather than backed up.

---

# Backup

## 1. Put the Site into Maintenance Mode

Prevent new writes before taking the final backup.

If maintenance mode is unavailable, stop the application containers while leaving the database running.

---

## 2. Backup PostgreSQL

The PostgreSQL password is stored as a Docker secret.

```bash
POSTGRES_PASSWORD="$(< /opt/catalog/deploy/conf/postgres_password)"

docker compose exec -T \
    -e PGPASSWORD="$POSTGRES_PASSWORD" \
    db \
    pg_dump \
        -Fc \
        -U catalog \
        comses_catalog \
    > catalog-$(date +%F).dump
```

Verify the dump:

```bash
pg_restore --list catalog-YYYY-MM-DD.dump
```

---

## 3. Backup Uploaded Media

Determine the Docker volume used for uploaded media:

```bash
docker volume ls
```

Archive the volume:

```bash
docker run --rm \
    -v catalog_media:/data:ro \
    -v "$PWD:/backup" \
    alpine \
    tar czf /backup/catalog-media-$(date +%F).tar.gz \
    -C /data .
```

Replace `catalog_media` with the actual media volume name if different.

---

## 4. Backup Configuration

Copy:

* `.env`
* `/run/secrets/*`
* compose override files
* reverse proxy configuration
* TLS certificates (if stored on the host)

---

# Restore

## 1. Deploy the Repository

```bash
git clone https://github.com/comses/catalog.git
cd catalog
```

Restore:

* `.env`
* Docker secrets
* compose overrides

---

## 2. Build Images

```bash
docker compose build
```

or pull published images.

---

## 3. Start PostgreSQL

```bash
docker compose up -d db
```

Wait until PostgreSQL reports healthy.

---

## 4. Restore the Database

```bash
POSTGRES_PASSWORD="$(< /run/secrets/postgres_password)"

cat catalog-YYYY-MM-DD.dump | \
docker compose exec -T \
    -e PGPASSWORD="$POSTGRES_PASSWORD" \
    db \
    pg_restore \
        --clean \
        --if-exists \
        -U catalog \
        -d catalog
```

---

## 5. Restore Uploaded Media

```bash
docker run --rm \
    -v catalog_media:/data \
    -v "$PWD:/backup" \
    alpine \
    sh -c "cd /data && tar xzf /backup/catalog-media-YYYY-MM-DD.tar.gz"
```

---

## 6. Start the Full Stack

```bash
docker compose up -d
```

---

## 7. Run Database Migrations

```bash
docker compose exec web python manage.py migrate
```

---

## 8. Collect Static Files

If required by the deployment:

```bash
docker compose exec web python manage.py collectstatic --noinput
```

---

# Validation

Verify:

* Homepage loads
* User login works
* Search functions correctly
* Model detail pages load
* File downloads succeed
* New uploads succeed
* Background workers are processing tasks
* Email delivery functions correctly

---

# Cutover

1. Stop the application on the old server.
2. Take one final PostgreSQL dump.
3. Restore it to the new server.
4. Restore any media uploaded since the initial backup.
5. Start the application.
6. Update DNS or move the virtual IP.
7. Monitor logs and application health.

---

# Rollback

If validation fails:

1. Restore DNS to the old server.
2. Restart the old deployment.
3. Preserve the failed deployment for investigation.
4. Retry the migration after resolving the issue.

---

# Post-Migration Checklist

* [ ] Application responds normally
* [ ] Admin interface works
* [ ] User authentication works
* [ ] File uploads/downloads work
* [ ] Search index is healthy
* [ ] Scheduled jobs execute
* [ ] Background workers are healthy
* [ ] Monitoring and alerts are functioning
* [ ] Backups are running on the new host
* [ ] Old host retained until migration is fully validated
