# Export Trakt 4 Letterboxd Wiki

Welcome to the official wiki of the Export Trakt 4 Letterboxd project. This wiki contains all the necessary documentation to install, configure, and use the export tool.

## What is Export Trakt 4 Letterboxd?

Export Trakt 4 Letterboxd is a tool that allows you to export your Trakt.tv data (watched movies, ratings, watchlist, collections, TV shows) to a format compatible with Letterboxd for easy import.

**Current Version (1.x):** Built with Bash scripting for reliability and cross-platform compatibility.

**Upcoming Version 2.0:** Complete rewrite in Go for enhanced performance, maintainability, and advanced features.

The project allows you to:

- Export watched movies from Trakt.tv
- Export ratings with customizable rating scale conversion
- Export your watchlist
- Export your movie collections
- Export TV shows (for reference)
- Generate Letterboxd-compatible CSV files
- Configure detailed export options
- Automate exports with Docker

## Version 2.0 - Go Implementation (Coming Soon)

The next major version will bring significant improvements:

- Modern Go architecture with enhanced performance
- Internationalization support (English and French)
- Advanced error handling and logging
- Comprehensive test coverage
- Enhanced API client with retry mechanisms
- Improved configuration management

## Main Sections

- [Installation](Installation) - How to install the tool
- [Configuration](Configuration) - How to configure the tool
- [Usage](Usage) - How to use the tool
- [CLI Reference](CLI-Reference) - Command-line interface reference
- [Export Features](Export-Features) - Detailed export functionality
- [Trakt API Guide](Trakt-API-Guide) - Working with the Trakt API
- [Docker](Docker) - Docker usage guide
- [Cron Jobs](Cron-Jobs) - Scheduling and automation
- [Internationalization](Internationalization) - Language support (v2.0+)
- [Testing](Testing) - Testing framework and benchmarks (v2.0+)
- [CI/CD](CI-CD) - Continuous integration and deployment
- [Migration Guide](Migration-Guide) - Migration from Bash to Go (v2.0)
- [Release Plan](Release-Plan) - Future development roadmap
- [Troubleshooting](Troubleshooting) - Solutions to common problems
- [Contributing](Contributing) - How to contribute to the project

## Quick Links

- [Trakt API Configuration](Configuration#trakt-api-configuration)
- [Export Options](Export-Features#export-options)
- [Using Docker Compose](Docker#docker-compose)
- [Extended API Support](Trakt-API-Guide#extended-api-endpoints)
- [Scheduling Exports](Cron-Jobs#cron-scheduling)
- [Version 2.0 Roadmap](Release-Plan#major-upcoming-release)

## Acknowledgements

This project was originally based on the work by [u2pitchjami](https://github.com/u2pitchjami/Export_Trakt_4_Letterboxd) and is being continuously improved with enhanced features and a planned complete rewrite in Go.
