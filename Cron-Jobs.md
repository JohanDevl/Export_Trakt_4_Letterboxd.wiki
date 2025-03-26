# Cron Jobs

This guide explains how to set up cron jobs to automate exports from Trakt to Letterboxd.

## What is Cron?

Cron is a time-based job scheduler in Unix-like operating systems. It allows commands or scripts to be run automatically at specified times.

## Configuration with Docker

One of the main features of the Docker image is built-in cron job support. You can configure a cron job simply by setting environment variables.

### Environment Variables

- **CRON_SCHEDULE**: Sets the cron schedule (when the export will run)
- **EXPORT_OPTION**: Sets the export option to use (`normal`, `initial`, or `complete`)

### Cron Schedule Examples

- **Every day at 4:00 AM**: `0 4 * * *`
- **Every Monday at 3:30 AM**: `30 3 * * 1`
- **Every hour**: `0 * * * *`
- **Every Sunday at 11:00 PM**: `0 23 * * 0`
- **First day of each month at 2:00 AM**: `0 2 1 * *`

### Configuration with Docker Compose

In your `.env` file:

```
CRON_SCHEDULE=0 4 * * *
EXPORT_OPTION=normal
```

Or directly in the `docker-compose.yml` file:

```yaml
services:
  trakt-export:
    image: ghcr.io/johandevl/export_trakt_4_letterboxd:latest
    environment:
      - CRON_SCHEDULE=0 4 * * *
      - EXPORT_OPTION=normal
    # ...
```

### Configuration with Docker Run

```bash
docker run -d \
  --name trakt-export \
  -e CRON_SCHEDULE="0 4 * * *" \
  -e EXPORT_OPTION="normal" \
  # ... other options ...
  ghcr.io/johandevl/export_trakt_4_letterboxd:latest
```

## Checking Cron Logs

Cron job logs are written to two places:

1. **Container logs**: Start and end messages with emojis
2. **Dedicated log file**: `/app/logs/cron_export.log` contains detailed logs

### View Container Logs

```bash
docker logs trakt-export
```

### View Specific Cron Logs

```bash
docker exec -it trakt-export cat /app/logs/cron_export.log
```

## Manual Execution

You can still run the script manually, even if a cron job is configured:

```bash
docker exec -it trakt-export ./Export_Trakt_4_Letterboxd.sh [option]
```

## Changing the Cron Schedule

To change the cron schedule, you can:

1. Modify the `.env` or `docker-compose.yml` file
2. Restart the container:

```bash
docker compose down
docker compose up -d
```

Or with Docker directly:

```bash
docker stop trakt-export
docker rm trakt-export
# Then recreate the container with the new schedule
```

## Disabling Cron Jobs

To disable cron jobs, remove the `CRON_SCHEDULE` environment variable and restart the container.
