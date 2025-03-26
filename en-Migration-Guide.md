# Migration Guide: From Bash to Go

This guide helps users migrate from the original Bash implementation to the new Go implementation of Export_Trakt_4_Letterboxd.

## Key Differences

| Feature                  | Bash Version             | Go Version                                          |
| ------------------------ | ------------------------ | --------------------------------------------------- |
| **Performance**          | Good for small datasets  | Significantly faster, especially for large datasets |
| **Error Handling**       | Basic                    | Comprehensive with detailed logging                 |
| **Configuration**        | .env file                | TOML-based configuration                            |
| **Internationalization** | Basic with shell scripts | Full support with structured message catalogs       |
| **API Support**          | Basic endpoints          | Extended API with TV shows, ratings, collections    |
| **Testing**              | Bats test suite          | Go native testing with high coverage                |
| **Dependencies**         | jq, curl, bash           | Standalone binary                                   |
| **Docker Support**       | Basic                    | Multi-platform, CI/CD integrated                    |

## Migration Steps

### 1. Installation

#### Bash Version

```bash
git clone https://github.com/JohanDevl/Export_Trakt_4_Letterboxd.git
cd Export_Trakt_4_Letterboxd
chmod +x Export_Trakt_4_Letterboxd.sh setup_trakt.sh
```

#### Go Version

```bash
# Option 1: Download pre-built binary
curl -L https://github.com/JohanDevl/Export_Trakt_4_Letterboxd/releases/latest/download/export-trakt-[platform].tar.gz -o export-trakt.tar.gz
tar -xzf export-trakt.tar.gz
chmod +x export-trakt

# Option 2: Build from source
git clone https://github.com/JohanDevl/Export_Trakt_4_Letterboxd.git
cd Export_Trakt_4_Letterboxd
go build -o export-trakt ./cmd/export_trakt
```

### 2. Configuration

#### Bash Version

Configuration was stored in a `.config.cfg` file:

```bash
# Trakt.tv API credentials
CLIENT_ID="your_trakt_client_id"
CLIENT_SECRET="your_trakt_client_secret"

# Export settings
EXPORT_DIR="./copy"
BACKUP_DIR="./backup"
```

#### Go Version

Configuration is stored in a TOML file (`config/config.toml`):

```toml
# Trakt.tv API Configuration
[trakt]
client_id = "your_trakt_client_id"
client_secret = "your_trakt_client_secret"
redirect_uri = "urn:ietf:wg:oauth:2.0:oob"
token_file = "./config/token.json"
timeout = 30
max_retries = 3
rate_limit = 60
extended_info = "full"

# Export Configuration
[export]
output_dir = "./exports"
mode = "normal"  # normal, complete, initial
include_watchlist = true
include_collections = false
include_ratings = true
min_rating = 0
keep_temp_files = false

# Letterboxd Export Configuration
[letterboxd]
export_dir = "./exports"
watched_filename = ""  # Optional, uses auto-generated filename if empty
collection_filename = ""  # Optional, uses auto-generated filename if empty

# Logging Configuration
[logging]
level = "info"  # debug, info, warn, error
file = "./logs/export.log"
max_size = 10
max_files = 3
console = true
color = true

# Internationalization Settings
[i18n]
language = "en"  # en, fr
locales_dir = "./locales"
```

### 3. Running the Application

#### Bash Version

```bash
./Export_Trakt_4_Letterboxd.sh [option]
# Options: normal (default), initial, complete
```

#### Go Version

```bash
# Run with default settings
./export-trakt

# Run with specific options
./export-trakt export --mode complete --include-collections
```

### 4. Docker Usage

#### Bash Version

```bash
docker run -it --name trakt-export \
  -v $(pwd)/config:/app/config \
  -v $(pwd)/copy:/app/copy \
  -v $(pwd)/backup:/app/backup \
  johandevl/export-trakt-4-letterboxd:latest
```

#### Go Version

```bash
docker run -it --name trakt-export \
  -v $(pwd)/config:/app/config \
  -v $(pwd)/logs:/app/logs \
  -v $(pwd)/exports:/app/exports \
  johandevl/export-trakt-4-letterboxd:latest
```

## Breaking Changes

### 1. Command-line Interface

The Go version uses a more structured command-line interface with commands and flags:

```bash
# Bash version
./Export_Trakt_4_Letterboxd.sh complete

# Go version
./export-trakt export --mode complete
```

### 2. Authentication Flow

The Go version uses a standard OAuth 2.0 flow:

```bash
# Initialize authentication
./export-trakt auth init

# Check auth status
./export-trakt auth status

# Refresh token
./export-trakt auth refresh
```

### 3. Output Directory Structure

The Go version uses a more organized output directory structure, with exports going to the configured export directory by default.

### 4. Configuration Format

The TOML configuration format is more structured and provides more options.

## New Features in Go Version

### 1. Extended Export Options

The Go version adds support for:

- Exporting movie collections
- Exporting TV shows (for reference)
- Filtering by rating threshold
- More detailed export formats

### 2. Command Structure

The Go version includes several commands:

```bash
# Run the export
./export-trakt export

# Set up configuration
./export-trakt setup

# Manage authentication
./export-trakt auth [init|status|refresh|revoke]

# Validate configuration
./export-trakt validate

# Display information
./export-trakt info [account|stats|system|version]
```

### 3. Internationalization

The Go version supports more languages and uses a structured message catalog system:

```bash
# Run with specific language
./export-trakt --language fr
```

### 4. Enhanced Logging

The Go version includes better logging with different levels and file rotation:

```bash
# Run with debug logging
./export-trakt --log-level debug
```

## Migration FAQ

### Q: Can I use my existing Trakt.tv credentials?

**A:** Yes, you can use the same Client ID and Client Secret, but you'll need to re-authenticate with the new flow.

### Q: Are the export files compatible?

**A:** Yes, both versions produce Letterboxd-compatible CSV files. The Go version includes more metadata and additional export types.

### Q: Do I need to install Go to use the Go version?

**A:** No, you can download the pre-built binary or use the Docker image.

### Q: What happened to my existing tokens?

**A:** The Go version uses a different token storage format. You'll need to re-authenticate.

### Q: How do I migrate my customizations?

**A:** The Go version offers more configuration options in the TOML file. Review the [Configuration](en-Configuration) documentation.

## Getting Help

If you encounter issues during migration:

1. Check the detailed logs in the `logs` directory
2. Run with `--log-level debug` for more information
3. Check the [Trakt API Guide](en-Trakt-API-Guide) for API details
4. Open an issue on GitHub with details about your problem
