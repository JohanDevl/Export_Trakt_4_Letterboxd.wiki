# Export Features Guide

This document details the export features of Export Trakt for Letterboxd, explaining the different export types, data formats, and how to use them effectively.

## Export Formats

Export Trakt for Letterboxd generates CSV files compatible with Letterboxd's import format. Several export formats are supported:

### 1. Watched Movies List

The watched movies export includes:

- **Title**: Movie title
- **Year**: Release year
- **WatchedDate**: Date when you watched the movie (YYYY-MM-DD format)
- **Rating**: Your rating (0-10 scale, converted to Letterboxd's 0.5-5 star scale)
- **TMDb ID**: Movie identifier from The Movie Database (used for accurate matching)

Example:

```csv
Title,Year,WatchedDate,Rating,TMDbID
The Shawshank Redemption,1994,2023-05-15,5,278
Pulp Fiction,1994,2023-04-22,4.5,680
```

### 2. Ratings List

The ratings export includes:

- **Title**: Movie title
- **Year**: Release year
- **Rating**: Your rating (0-10 scale, converted to Letterboxd's 0.5-5 star scale)
- **TMDb ID**: Movie identifier from The Movie Database
- **RatedDate**: Date when you rated the movie (YYYY-MM-DD format)

### 3. Watchlist

The watchlist export includes:

- **Title**: Movie title
- **Year**: Release year
- **TMDb ID**: Movie identifier from The Movie Database
- **Listed**: Date when the movie was added to your watchlist

### 4. Collections

The collections export includes:

- **Title**: Movie title
- **Year**: Release year
- **TMDb ID**: Movie identifier from The Movie Database
- **Listed**: Date when the movie was added to your collection

### 5. TV Shows (Informational)

TV shows export is provided for reference:

- **Title**: Show title
- **Year**: Release year
- **TVDb ID**: Show identifier from The TV Database
- **WatchedDate**: Date when you watched the show

## Export Types

The application supports several export types to accommodate different needs:

### Basic Export Types

```bash
export-trakt --export <type>
```

Where `<type>` can be:

- **watched**: Exports your watched movies history
- **ratings**: Exports your movie ratings
- **collection**: Exports your movie collections
- **watchlist**: Exports your movie watchlist
- **shows**: Exports your watched TV shows
- **all**: Exports all of the above data types

### Letterboxd-Specific Format

If you set `extended_info = "letterboxd"` in the configuration file, the application will export watched movies in a format optimized for Letterboxd, including ratings information combined with watch data.

## Data Sources

The application pulls data from various sources in your Trakt.tv profile:

### 1. Watch History

Movies you've marked as watched on Trakt.tv, including watch dates and rewatches.

### 2. Ratings

Your movie ratings from Trakt.tv, which can be included with the corresponding watched entries or exported separately.

### 3. Watchlist

Movies you've added to your Trakt.tv watchlist for future viewing.

### 4. Collections

Movies in your Trakt.tv collection can be exported.

### 5. TV Shows

TV shows you've watched on Trakt.tv (for reference, as Letterboxd doesn't support TV shows). The export includes detailed information about seasons and episode counts.

## Command-Line Options

The application provides several command-line options to customize your exports:

```
Usage: export-trakt [options]

Options:
  --export <type>            Export type: watched, collection, shows, ratings, watchlist, all (default: watched)
  --config <path>            Path to config file (default: ./config/config.toml)
```

## Customizing Exports

Most export customizations are done through the configuration file (`config.toml`). You can specify export directories, file naming conventions, and other settings.

## Working with Exported Data

### File Naming Convention

Exported files follow this naming convention:

- `trakt_watched_YYYYMMDD_HHMMSS.csv`: Watched movies
- `trakt_ratings_YYYYMMDD_HHMMSS.csv`: Rated movies
- `trakt_watchlist_YYYYMMDD_HHMMSS.csv`: Watchlist movies
- `trakt_collection_YYYYMMDD_HHMMSS.csv`: Collection items
- `trakt_shows_YYYYMMDD_HHMMSS.csv`: TV shows

You can also customize the filenames in the configuration file.

### Backup and History

All exports are preserved in the export directory, allowing you to:

- Track how your watch history grows over time
- Recover previous exports if needed
- Compare changes between exports

## Planned Features

The following features are planned for future releases but not yet implemented:

- Date range filtering for exports (--from, --to)
- Minimum rating filtering (--min-rating)
- Multiple export modes (normal, complete, initial)
- Additional command-line customization options

## Importing to Letterboxd

Once you have your export files, follow these steps to import them to Letterboxd:

1. Go to [Letterboxd.com](https://letterboxd.com/) and log in
2. Go to your profile settings
3. Click on "Import & Export"
4. Select "Import your data"
5. Choose the CSV file from your exports directory
6. Follow the on-screen instructions to complete the import

### Tips for Successful Imports

- Letterboxd limits the number of films per import (currently 1,800)
- If you have more films, split your CSV file into smaller batches
- Imports with TMDb IDs have higher success rates for matching
- Check for any import errors reported by Letterboxd

## Automation

You can automate regular exports using cron jobs or scheduled tasks.

### Linux/macOS Cron Example

To export your data every day at 2 AM:

```bash
# Add to your crontab with 'crontab -e'
0 2 * * * /usr/local/bin/export-trakt --mode normal >> /path/to/logs/export.log 2>&1
```

### Docker Scheduled Example

Using Docker Compose with a cron schedule:

```yaml
version: "3"
services:
  export-trakt:
    image: johandevl/export-trakt-4-letterboxd:latest
    container_name: trakt-export
    volumes:
      - ./config:/app/config
      - ./logs:/app/logs
      - ./exports:/app/exports
    environment:
      - EXPORT_SCHEDULE=0 2 * * * # Run at 2 AM daily
    restart: unless-stopped
```

### Windows Task Scheduler

1. Open Task Scheduler
2. Create a new Basic Task
3. Set the trigger to daily at your preferred time
4. Set the action to start a program
5. Enter the path to `export-trakt.exe`
6. Add any command-line arguments you need

## Best Practices

- Run exports regularly to keep your Letterboxd account in sync with Trakt.tv
- Use Docker for automated, scheduled exports
- Keep backups of your exported files
- Consider using the date range feature for large initial imports
- Use the `-min-rating` option to focus on importing your favorite movies first
