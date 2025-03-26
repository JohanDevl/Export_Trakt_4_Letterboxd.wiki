# Internationalization Guide

This document explains how the internationalization (i18n) system works in Export Trakt for Letterboxd and how to contribute to translations.

## Overview

The internationalization system allows the application to be displayed in different languages based on user preferences. The process uses the go-i18n library and selects the language based on:

1. The user's explicit configuration in the config.toml file
2. The command-line flag `--language` or `-l`
3. English as the default language if no other language is specified

## Supported Languages

Currently, the following languages are supported:

- English (en) - Default language
- French (fr)

## Configuration

To explicitly set the language, edit the `config/config.toml` file and set the `language` variable in the `i18n` section:

```toml
[i18n]
language = "en"  # Change to "fr" for French
locales_dir = "./locales"
```

You can also specify the language when running the application:

```bash
export-trakt --language fr
```

## File Structure

The internationalization system is organized according to a standard structure:

```
Export_Trakt_4_Letterboxd/
├── locales/                # Directory containing translations
│   ├── en.json             # English messages
│   └── fr.json             # French messages
├── pkg/i18n/               # I18n package code
│   ├── i18n.go             # Main internationalization module
│   ├── translator.go       # Translator interface and implementation
│   └── i18n_test.go        # Tests for i18n package
└── ...
```

## How It Works

1. At startup, the application initializes the i18n module
2. The module loads the language specified in the configuration file or command line
3. It then loads the corresponding messages from the appropriate language file
4. When displaying text to the user, the code uses the `Translate()` function to get the translated text

## Message File Format

Each message file is a JSON file with messages identified by a unique ID:

```json
{
  "app_name": {
    "description": "The name of the application",
    "message": "Export Trakt for Letterboxd"
  },
  "welcome_message": {
    "description": "Welcome message shown to the user",
    "message": "Welcome to Export Trakt for Letterboxd"
  }
}
```

## Translation Contribution Guide

If you want to contribute to translating the application into a new language or improving an existing translation, follow these steps:

1. **For a new language:**

   - Create a new file in the `locales` directory named with the language code (e.g., `de.json` for German)
   - Copy the content from `en.json` to start with
   - Translate each message, keeping the structure intact

2. **To update an existing translation:**
   - Open the language file (e.g., `fr.json`)
   - Update the translations as needed
   - Make sure all message IDs match those in the English file

### Translation Tips

- Keep placeholder variables like `{{.Name}}`, `{{.Count}}`, etc. as they are used for variable insertion
- Respect case and punctuation when relevant
- Make sure the translated text has a similar meaning to the original text
- Test your translation by setting `language = "xx"` in the configuration file or using the `--language xx` flag

## Implementation Details

### Translator Interface

The application uses a Translator interface that provides translation functionality:

```go
type Translator interface {
    Translate(messageID string, templateData map[string]interface{}) string
    TranslatePlural(messageID string, count int, templateData map[string]interface{}) string
    GetLanguage() string
}
```

### Using Translations in Code

To use translations in your code:

```go
// Initialize the translator
translator, err := i18n.NewTranslator(&config.I18n, logger)
if err != nil {
    // Handle error
}

// Simple translation
message := translator.Translate("welcome_message", nil)

// Translation with variables
message := translator.Translate("hello_user", map[string]interface{}{
    "Name": userName,
})

// Plural translation
message := translator.TranslatePlural("file_count", fileCount, map[string]interface{}{
    "Count": fileCount,
})
```

## Plural Forms

The i18n system supports plural forms for different languages. To define a plural message:

```json
{
  "file_count": {
    "description": "Number of files processed",
    "message": {
      "one": "Processed {{.Count}} file",
      "other": "Processed {{.Count}} files"
    }
  }
}
```

## Adding New Translatable Strings

If you're developing new features that require adding new translatable strings:

1. Add the string to the English file (`locales/en.json`)
2. Use the `Translate()` function to reference the string in your code
3. Update all other language files to include the new string ID

## Testing Translations

Unit tests are provided to ensure translations work correctly. You can run them with:

```bash
go test -v ./pkg/i18n
```

## Debugging

If you encounter issues with translations:

1. Check that the language file exists and is properly formatted JSON
2. Verify that the message ID exists in all language files
3. If a translation is missing, the system will use the default English text
4. Set the log level to debug for more detailed logging about translations:
   ```bash
   export-trakt --log-level debug
   ```
