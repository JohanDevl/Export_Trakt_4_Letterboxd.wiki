# Configuration

This guide explains how to configure Export Trakt 4 Letterboxd for use with your Trakt.tv account.

## Trakt API Configuration

### 1. Create a Trakt Application

1. Log in to your Trakt.tv account
2. Go to [https://trakt.tv/oauth/applications](https://trakt.tv/oauth/applications)
3. Click on "New Application"
4. Fill in the required information:
   - **Name**: A name for your application (e.g., "Export Trakt 4 Letterboxd")
   - **Redirect URI**: `urn:ietf:wg:oauth:2.0:oob`
   - **Description**: A description of your application
5. Check the boxes for the necessary permissions (at minimum: `movies`, `ratings`, `history`)
6. Click on "Save App"
7. Note your **Client ID** and **Client Secret** which will be used in the next step

### 2. Configure Authentication

Run the configuration script:

```bash
./setup_trakt.sh
```

The script will ask you for:

1. Your Client ID
2. Your Client Secret
3. Your Trakt username
4. Guide you through obtaining an authorization code

Once completed, a `.config.cfg` file will be created with your authentication information.

## Configuration File Structure

The `.config.cfg` file contains the following sections:

### Trakt API Configuration

```
API_KEY="your_client_id"
API_SECRET="your_client_secret"
API_URL="https://api.trakt.tv"
ACCESS_TOKEN="generated_token"
REFRESH_TOKEN="refresh_token"
REDIRECT_URI="urn:ietf:wg:oauth:2.0:oob"
USERNAME="your_trakt_username"
```

### Directory Paths

```
BACKUP_DIR="./backup/$(date +"%Y-%m-%d_%H-%M-%S")_trakt-backup"
DOSLOG="./logs"
DOSCOPY="./copy"
BRAIN_OPS="./brain_ops"
DATE=$(date +%Y%m%d_%H%M)
LOG="${DOSLOG}/${DATE}-Export_Trakt.txt"
```

### Display Settings

```
RED='\033[0;31m'
GREEN='\033[0;32m'
NC='\033[0m'
BOLD='\033[1m'
SAISPAS='\e[1;33;41m'
```

## Configuration with Docker

If you're using Docker, the configuration file should be placed in the `config/` directory which is mounted as a volume in the container.

For more information on Docker configuration, see the [Docker](en:Docker) page.

## Verifying the Configuration

To verify that your configuration is correct, run:

```bash
./Export_Trakt_4_Letterboxd.sh
```

If everything is properly configured, the script should run without errors and begin exporting your data.
