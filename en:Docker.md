# Docker

This guide explains how to use Export Trakt 4 Letterboxd with Docker.

## Advantages of Docker

Using Docker offers several advantages:

- Simplified installation (no need to manually install dependencies)
- Environment isolation
- Easy updates
- Automated exports with cron
- Portability across different operating systems

## Prerequisites

- Docker installed on your system
- Docker Compose (recommended)
- A Trakt.tv account and Trakt application (Client ID and Client Secret)

## Docker Compose (recommended)

### Installation with Docker Compose

1. Clone the repository:

   ```bash
   git clone https://github.com/JohanDevl/Export_Trakt_4_Letterboxd.git
   cd Export_Trakt_4_Letterboxd
   ```

2. Create a `.env` file (optional) to configure environment variables:

   ```
   CRON_SCHEDULE=0 4 * * *
   EXPORT_OPTION=normal
   ```

3. Start the container:

   ```bash
   docker compose up -d
   ```

4. Configure Trakt authentication:

   ```bash
   docker compose exec trakt-export ./setup_trakt.sh
   ```

5. Run the export:

   ```bash
   docker compose exec trakt-export ./Export_Trakt_4_Letterboxd.sh
   ```

### docker-compose.yml File

The `docker-compose.yml` file is configured as follows:

```yaml
version: "3"

services:
  trakt-export:
    image: ghcr.io/johandevl/export_trakt_4_letterboxd:latest
    container_name: trakt-export
    volumes:
      - ./config:/app/config
      - ./logs:/app/logs
      - ./copy:/app/copy
      - ./brain_ops:/app/brain_ops
      - ./backup:/app/backup
    environment:
      - CRON_SCHEDULE=${CRON_SCHEDULE:-0 4 * * *}
      - EXPORT_OPTION=${EXPORT_OPTION:-normal}
    restart: unless-stopped
```

## Direct Use of Docker Image

You can also use the Docker image directly without Docker Compose:

```bash
docker run -d \
  --name trakt-export \
  -v $(pwd)/config:/app/config \
  -v $(pwd)/logs:/app/logs \
  -v $(pwd)/copy:/app/copy \
  -v $(pwd)/brain_ops:/app/brain_ops \
  -v $(pwd)/backup:/app/backup \
  -e CRON_SCHEDULE="0 4 * * *" \
  -e EXPORT_OPTION="normal" \
  ghcr.io/johandevl/export_trakt_4_letterboxd:latest
```

## Environment Variables

The following environment variables are available:

- **CRON_SCHEDULE**: Cron schedule for automated exports (default: `0 4 * * *`, every day at 4:00 AM)
- **EXPORT_OPTION**: Export option to use (default: `normal`, other options: `initial`, `complete`)

## Useful Docker Commands

### View Container Logs

```bash
docker logs trakt-export
```

### Run a Command in the Container

```bash
docker exec -it trakt-export bash
```

### Manually Run the Export Script

```bash
docker exec -it trakt-export ./Export_Trakt_4_Letterboxd.sh [option]
```

### Stop the Container

```bash
docker stop trakt-export
```

### Restart the Container

```bash
docker restart trakt-export
```

## Volume Structure

The following volumes are mounted in the container:

- **`./config:/app/config`**: Contains the `.config.cfg` configuration file
- **`./logs:/app/logs`**: Contains log files
- **`./copy:/app/copy`**: Contains the generated CSV file for Letterboxd
- **`./brain_ops:/app/brain_ops`**: Contains raw data exported from Trakt.tv
- **`./backup:/app/backup`**: Contains compressed backups (with the `complete` option)

For more information on automation with cron, see the [Cron Jobs](en:Cron-Jobs) page.
