# SolarPulse Project Guide

SolarPulse collects solar inverter telemetry through Yalgaar, stores readings and daily summaries in SQLite, and generates daily HTML and PDF reports for solar plants. Reports include energy production, plant calculations, estimated savings and CO₂ offset, inverter trips, and available weather information. The service can email completed reports when SMTP is configured.

## How data moves through the project

1. `scripts/service.py` starts the collector and service workflow.
2. `app/yalgaar_client.py` connects to Yalgaar and receives device messages. A message's `headerMac` identifies the device.
3. `app/store.py` stores readings and daily summaries in `data/solarpulse.db`.
4. `app/service.py` maps devices to loggers and plants, calculates daily summaries, and coordinates report generation.
5. `app/html_report.py` builds the HTML report. `app/calc.py` provides calculation helpers; `app/trips.py` detects and estimates production loss from inverter stops.
6. Reports are written to `out/`; PDF creation and email delivery depend on local configuration.

For offline report generation from captured logger text files, use `scripts/run_local.py` instead of starting the live collector.

## Project map

### Application code: `app/`

| File | Responsibility |
| --- | --- |
| `app/service.py` | Main service logic: logger and plant configuration, collection coordination, daily summaries, and finalizing reports. |
| `app/yalgaar_client.py` | Yalgaar connection configuration and MQTT client support. |
| `app/store.py` | SQLite schema and operations for telemetry, summaries, faults, trips, and job state. |
| `app/html_report.py` | Parses telemetry and builds the daily HTML report and its charts and calculations. |
| `app/calc.py` | Reusable calculation helpers, including CUF, performance ratio, specific yield support, and period summaries. |
| `app/trips.py` | Detects inverter production stops and estimates lost energy and value. |
| `app/weather.py` | Retrieves weather and sun information for reports; weather is optional. |
| `app/mailer.py` | Sends reports through configured SMTP. |
| `app/envfile.py` | Loads `.env` values while preserving environment variables already set by the operating system. |
| `app/theme.css` | Shared report styling. |
| `app/logo_solserva.png` | Logo used in reports. |

### Commands and utilities: `scripts/`

| File | Responsibility |
| --- | --- |
| `scripts/service.py` | Starts the live service or runs a one-day finalization. Supports options such as `--finalize`, `--no-email`, and `--no-pdf`. |
| `scripts/run_local.py` | Generates reports from locally captured raw text files without running the live collector. |
| `scripts/yalgaar_by_device.py` | Captures incoming Yalgaar data into files organized by device. |
| `scripts/import_raw.py` | Imports previously captured raw text files into the SQLite database. |
| `scripts/devices.py` | Lists devices seen in stored data and helps manage device-to-logger assignments. |
| `scripts/status.py` | Prints a quick view of stored data for loggers and devices. |
| `scripts/check_env.py` | Checks `.env` configuration while avoiding printing secret values. |
| `scripts/html_to_pdf.py` | Converts a generated HTML report to PDF using Playwright and Chromium. |

### Configuration and project support files

| File | Responsibility |
| --- | --- |
| `plants.example.json` | Safe template for plant and customer report details, including DC capacity. Copy to the local, ignored `plants.json` and fill it in. |
| `loggers.example.json` | Safe template for logger serials, device IDs, and email mappings. Copy to the local, ignored `loggers.json` and configure it. |
| `.env.example` | Template for credentials and service settings. Copy to the local, ignored `.env`; never commit secrets. |
| `requirements.txt` | Python package dependencies. |
| `SETUP.md` | Setup and operation instructions, including Docker usage. |
| `SOLARPULSE_WINDOWS_SETUP.txt` | Detailed Windows setup and troubleshooting guide. |
| `Dockerfile`, `docker-compose.yml` | Container build and service configuration. Runtime data and local configuration are mounted separately. |
| `SolarPulse.spec` | PyInstaller build configuration for the Windows executable. |
| `run_service.bat` | Windows batch launcher for the service. |
| `pytest.ini`, `tests/` | Pytest configuration and automated tests. Test fixtures are in `tests/fixtures/`. |
| `docs/Formula_Profile.pdf` | Reference document for report formulas. |

## Local files and generated output

- `plants.json`, `loggers.json`, and `.env` contain site details or credentials and are intentionally excluded from Git. Use the example files as templates.
- `data/solarpulse.db` is the live SQLite database. Back it up as part of operating the service.
- `logger_data/` or `scripts/logger_data/` may contain locally captured input files; these are not source code and are excluded from Git.
- `out/` contains generated reports. `build/` and `dist/` are generated packaging output and should not be committed.
- Keep real customer data, logger captures, database files, and credentials out of public issues and pull requests.

## Common commands

Run these from the project root after completing the setup in `SETUP.md`:

```powershell
# Check local environment configuration
python scripts/check_env.py

# Start the live collector and report service
python scripts/service.py

# Generate local reports for a date from captured files
python scripts/run_local.py --date YYYY-MM-DD --data-dir PATH_TO_LOGGER_DATA

# Run the automated test suite
python -m pytest -q tests
```

Only one active collector should use a given Yalgaar identity at a time. Review `SETUP.md` before connecting to production devices or enabling report emails.
