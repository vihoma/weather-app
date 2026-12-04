# Weather CLI Application

[![Quality](https://github.com/vihoma/weather-app/actions/workflows/quality.yml/badge.svg)](https://github.com/vihoma/weather-app/actions/workflows/quality.yml)

A command-line weather application that provides current weather conditions for
any location worldwide, with a basic terminal interface (powered by Rich).

## Features

- 🌦️ Get current weather conditions including temperature, humidity,
  wind speed, and more
- 🌍 Search by city name or coordinates with automatic validation
- 🎨 Beautiful terminal UI using Rich for formatting and colors
- ⚡ **Async operations** for faster API calls with progress indicators
- ⚙️ Configurable units (metric/imperial/kelvin)
- 📊 View weather history comparisons
- 🔐 Secure API key management via the system's keyring service when
  available or via a YAML configuration file or environment variables
- 💾 Response caching with configurable TTL
- 📝 Structured logging with file and console output
- 🎯 Comprehensive error handling with helpful messages
- 🔧 Multiple configuration file support

## Requirements

- Python >= 3.14
- OpenWeatherMap API key (free tier available)

## Installation

1. Install wheel and dependencies using `pip` or `uv` (recommended):
   Download the latest release from
   [https://github.com/vihoma/weather-app/releases](https://github.com/vihoma/weather-app/releases)
   ```bash
   pip install weather_app-<version>-py3-none-any.whl

   # OR

   uv tool install weather_app-<version>-py3-none-any.whl
   ```

**OR**

2. Clone the repository:
   ```bash
   git clone https://github.com/vihoma/weather-app.git
   cd weather-app
   ```

   Install/sync project using `poetry` or `uv` (recommended for development):
   ```bash
   poetry install

   # OR

   uv sync
   ```


## Configuration

### API Key Setup

You need an OpenWeatherMap API key. Get one for free at
[https://openweathermap.org/api](https://openweathermap.org/api).

#### API Key Persistence Options

The application supports secure API key storage using your system's keyring

1. **System Keyring (Most Secure)**: API keys are stored encrypted in your
   system's credential store
2. **Environment Variables**: `OWM_API_KEY` environment variable
3. **Configuration Files**: `.weather.yaml` file in project root or user home
   directory

#### Priority Order

API keys are checked in this order (first match wins):

1. Environment variable `OWM_API_KEY` (will be moved to keyring if available)
2. System keyring secure storage
3. `.weather.yaml` file in project root
4. `~/.weather.yaml` in your home directory

#### YAML configuration file (recommended)

The application now prefers a single YAML file named `.weather.yaml` placed
either in the project root or in your home directory (`~/.weather.yaml`).
All keys are **lower‑case**.

```yaml
# weather.yaml
owm_api_key: "your_api_key_here"  # required, will be securely stored if
                                  # keyring is available
owm_units: "metric"               # options: metric, imperial, kelvin
cache_persist: true               # default: false
cache_ttl: 120                    # seconds, default: 600
log_level: "INFO"                 # DEBUG, INFO, WARNING, ERROR
log_format: "json"                # text or json (default: text)
```

> **Note:** The same settings can still be provided via environment variables;
> the YAML file simply offers a more structured, version‑controlled alternative.

### Environment Variables (optional if using `weather.yaml`)

- `OWM_API_KEY`: Your OpenWeatherMap API key (required). If keyring is available,
  this will be securely stored and removed from environment.
- `USE_KEYRING`: Enable secure keyring storage (`true`/`false`) - default: `true`
- `OWM_UNITS`: Measurement units (`metric`, `imperial`, `default`) - default: `metric`
- `CACHE_PERSIST`: Use persistent cache or not - default: `false`
- `CACHE_TTL`: Cache time-to-live in seconds - default: `600` (10 minutes)
- `REQUEST_TIMEOUT`: API request timeout in seconds - default: `30`
- `USE_ASYNC`: Enable async mode (`true`/`false`) - default: `true`
- `LOG_LEVEL`: Logging level (`DEBUG`, `INFO`, `WARNING`, `ERROR`) - default: `INFO`
- `LOG_FILE`: Path to log file - default: `weather_app.log` or `weather_app.json`
  (depends on `LOG_FORMAT`)
- `LOG_FORMAT`: Format of logs (`text` or `json`) - default : `text`
- `LOGFIRE_TOKEN`: Optional Logfire write token. When it is set in the process
  environment, telemetry is exported remotely; when it is absent, Logfire does
  not export remotely.
- `LOGFIRE_ENVIRONMENT`: Deployment environment label for Logfire - default:
  `development`

### Observability (Logfire)

Logfire is configured once per process with the service name `weather-app`.
Remote export is opt-in: provide `LOGFIRE_TOKEN` through a deployment secret
manager or process environment only. **Never put a Logfire write token in a
repository file, YAML configuration, or `.weather.env`.**

`LOGFIRE_ENVIRONMENT` labels telemetry by deployment environment. The app
enables Logfire's default system metrics, covering process and host resource
utilization; when `LOGFIRE_TOKEN` is set, these metrics are exported remotely
along with logs and spans. This is operational telemetry; it does not add
request-level network tracing.

Privacy boundaries are deliberate:

- Application spans record only the request mode, unit system, cache outcome,
  success/failure outcome, and a fixed failure category. They never include a
  location, API key, URL query string, or exception message.
- Sensitive values in standard logging records are masked at handler
  boundaries before they reach the Logfire logging handler. Do not treat this
  as permission to log credentials or other secrets.
- Automatic aiohttp client tracing is enabled, but sensitive query parameters
  (including the OpenWeatherMap `appid`) are replaced with `*****` by a URL
  masking filter before they reach telemetry, so the API key is never exported
  in clear text.

### Configuration Precedence

1. Environment variables (API keys are moved to secure storage if available)
2. System keyring secure storage
3. `.weather.yaml` in project root
4. `~/.weather.yaml` in home directory
6. Default values

## Usage

The weather application now supports both **interactive TUI mode** and **one-shot CLI mode**.

### Interactive Mode (Traditional)

Run without arguments for the interactive terminal UI:
```bash
weather
```

Follow the interactive prompts to:
1. Enter your location:
   ```<City>,<CC>``` (i.e. ```London,GB```)
   ***or***
   ```<Longitude>,<Latitude>``` (i.e. ```51.5074,-0.1278```)
2. See current weather conditions in given location...
3. Change display units:
   1: Metric (Celsius/°C)
   2: Imperial (Fahrenheit/°F)
   3: Scientific (Kelvin/K)
4. Show comparison with previous query (y/n)
5. Check another location (y/n)

### CLI Mode (One-shot Commands)

Get weather data directly from the command line:

```bash
# Get weather by city name
weather weather --city "London,GB" --output json

# Get weather by coordinates
weather weather --coordinates "51.5074,-0.1278" --output markdown

# Use metric units with TUI output (default)
weather --units metric weather --city "Paris,FR" --output tui

# Force async mode and disable caching
weather weather --city "Tokyo,JP" --async --no-cache
```

### Subcommands Reference

| Command | Description | Examples |
|---------|-------------|----------|
| **`weather weather`** | Get current weather for a location | `weather weather --city "London,GB" --output json` |
| **`weather setup api-key set`** | Store API key securely | `weather setup api-key set --interactive` |
| **`weather setup api-key view`** | View stored API key (masked) | `weather setup api-key view` |
| **`weather setup api-key remove`** | Remove stored API key | `weather setup api-key remove --force` |
| **`weather cache clear`** | Clear weather cache | `weather cache clear --force` |
| **`weather cache status`** | Show cache statistics | `weather cache status` |
| **`weather cache ttl`** | Show or set cache TTL | `weather cache ttl --set 300` |
| **`weather config show`** | Show configuration with sources | `weather config show` |
| **`weather config sources`** | Detailed source analysis | `weather config sources` |
| **`weather version`** | Show application version information | `weather version` |

### Global Options

All commands support these global options:

- `--verbose, -v` - Enable verbose output (debug logging)
- `--config-file FILE` - Path to custom configuration file (YAML)
- `--units [metric|imperial|standard]` - Temperature units
- `--async` & `--no-async` - Force/disable asynchronous mode
- `--cache` & `--no-cache` - Force/Disable caching for this request

### Output Formats

The `weather` command supports three output formats:

1. **`tui`** (default) - Rich terminal UI with colors and formatting
2. **`json`** - Structured JSON output for scripting
3. **`markdown`** - Markdown formatted output for documentation

### Configuration Precedence

CLI arguments follow this precedence order:
1. **CLI arguments** (highest priority)
2. **Environment variables**
3. **YAML configuration file** (`.weather.yaml`)
4. **Keyring storage** (for API keys)
5. **Default values** (lowest priority)

## Screenshot

[Insert screenshot of the application in action here]

## Development

### Running Tests

```bash
uv run pytest tests/ -v
```

### Code Quality

```bash
# Linting
uv run ruff check src/

# Formatting
uv run ruff format src/

# Type checking
uv run ty src/
```

### Building package
```bash
uv build
```

### Security Features

The application includes a few features to protect sensitive information:

- **Secure API Key Storage**: API keys are stored using the system's keyring
  service when available
- **Sensitive Data Masking**: Logs automatically mask API keys, passwords, and
  other sensitive information
- **Environment Variable Protection**: API keys provided via environment
  variables are automatically moved to secure storage
- **Error Handling**: Secure error messages that don't expose sensitive
  information

### Project Structure

```
src/weather_app/
├── models/                     # Data models
│   ├── __init__.py              # Initialization
│   └── weather_data.py          # Data models
├── services/                   # Business logic services
│   ├── __init__.py              # Initialization
│   ├── async_weather_service.py # Async weather data operations
│   ├── location_service.py      # Location validation and geocoding
│   ├── ui_service.py            # Rich-based user interface components
│   └── weather_service.py       # Core weather data operations
├── cli/                        # CLI interface
│   ├── __init__.py              # Initialization
│   ├── group.py                 # Main CLI command group
│   ├── config_override.py       # CLI configuration overrides
│   ├── options.py               # Reusable CLI options
│   ├── output_formatters.py     # Output formatter factory
│   ├── errors.py                # CLI error handling
│   ├── commands/                # CLI subcommands
│   │   ├── __init__.py
│   │   ├── weather.py           # Weather command
│   │   ├── setup.py             # Setup command
│   │   ├── cache.py             # Cache command
│   │   └── config.py            # Config command
│   └── formatters/              # Output formatters
│       ├── __init__.py
│       ├── json_formatter.py    # JSON output
│       ├── markdown_formatter.py # Markdown output
│       └── tui_formatter.py     # TUI output
├── __init__.py                 # Initialization
├── config.py                   # Configuration handling
├── exceptions.py               # Custom exceptions
├── main.py                     # Application entry point
├── logging_config.py           # Logging configuration
├── security.py                 # Security utilities (keyring, data masking)
└── utils.py                    # Utility functions

tests/
├── unit/            # Unit tests
├── integration/     # Integration tests
└── functional/      # Functional tests
```

## License

BSD 3-Clause - See [LICENSE.txt](LICENSE.txt) for details.
