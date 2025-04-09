# Command-Line Interface Reference

This document provides a detailed reference for the Export Trakt for Letterboxd command-line interface, including all commands, options, and usage examples.

## Basic Usage

The basic syntax for using the command-line interface is:

```
export-trakt [options]
```

## Options

| Option     | Description                    | Default                |
| ---------- | ------------------------------ | ---------------------- |
| `--config` | Path to the configuration file | `./config/config.toml` |
| `--export` | Type of export                 | `watched`              |

## Export Types

The `--export` option accepts the following values:

- `watched`: Export your watched movies
- `collection`: Export your movie collection
- `shows`: Export your watched TV shows
- `ratings`: Export your movie ratings
- `watchlist`: Export your movie watchlist
- `all`: Export all of the above data types

## Configuration File

Most of the application's behavior is controlled by the configuration file (`config.toml`). This includes:

- Trakt API credentials
- Export directory and file naming
- Logging configuration
- Internationalization settings

## Usage Examples

### Export Watched Movies

Export your watched movies (default behavior):

```bash
export-trakt
```

or explicitly:

```bash
export-trakt --export watched
```

### Export Your Collection

Export your movie collection:

```bash
export-trakt --export collection
```

### Export Your Watchlist

Export your movie watchlist:

```bash
export-trakt --export watchlist
```

### Export Your Ratings

Export your movie ratings:

```bash
export-trakt --export ratings
```

### Export TV Shows

Export your watched TV shows:

```bash
export-trakt --export shows
```

### Export Everything

Export all available data:

```bash
export-trakt --export all
```

### Using a Different Configuration File

Use an alternative configuration file:

```bash
export-trakt --config ~/custom_config.toml
```

## Export File Format

The exported files will be CSV files formatted to be compatible with Letterboxd's import system. Files are saved in the directory specified in the configuration file (default: `./exports/`).

## Planned Features

The following command-line features are planned for future releases but not yet implemented:

- Date range filtering (`--from`, `--to`)
- Rating filtering (`--min-rating`)
- Export modes (`--mode`)
- Output directory customization (`--output-dir`)
- Log level control (`--log-level`)
- Language selection (`--language`)
- Version information (`--version`)
- Help command (`--help`)

## Exit Codes

The application uses the following exit codes to indicate different outcomes:

| Code | Description   |
| ---- | ------------- |
| 0    | Success       |
| 1    | General error |
