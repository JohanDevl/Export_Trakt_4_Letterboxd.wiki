# Installation

This guide explains how to install Export Trakt 4 Letterboxd on your system.

## Prerequisites

Before installing the tool, make sure you have:

- A Trakt.tv account
- A Trakt.tv application (Client ID and Client Secret)
- The following tools installed on your system:
  - `jq`
  - `curl`

## Local Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/JohanDevl/Export_Trakt_4_Letterboxd.git
   cd Export_Trakt_4_Letterboxd
   ```

2. Make sure the scripts are executable:

   ```bash
   chmod +x Export_Trakt_4_Letterboxd.sh setup_trakt.sh
   ```

3. Configure Trakt authentication:

   ```bash
   ./setup_trakt.sh
   ```

   Follow the on-screen instructions to configure your Trakt API.

4. Verify the installation:

   ```bash
   ./Export_Trakt_4_Letterboxd.sh
   ```

## Installation with Docker

### Using Docker Compose (recommended)

1. Clone the repository:

   ```bash
   git clone https://github.com/JohanDevl/Export_Trakt_4_Letterboxd.git
   cd Export_Trakt_4_Letterboxd
   ```

2. Start the container:

   ```bash
   docker compose up -d
   ```

3. Configure Trakt authentication:

   ```bash
   docker compose exec trakt-export ./setup_trakt.sh
   ```

4. Run the export:

   ```bash
   docker compose exec trakt-export ./Export_Trakt_4_Letterboxd.sh
   ```

### Using the prebuilt image

You can also use the prebuilt Docker image:

```bash
docker pull ghcr.io/johandevl/export_trakt_4_letterboxd:latest
```

For more details on using Docker, see the [Docker](en:Docker) page.

## Verifying the Installation

After installation, you should be able to run the main script:

```bash
./Export_Trakt_4_Letterboxd.sh
```

If everything is properly configured, the script will begin exporting your Trakt.tv data.
