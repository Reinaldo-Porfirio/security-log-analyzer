# Security Log Analyzer

[![CI](https://github.com/Reinaldo-Porfirio/security-log-analyzer/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Reinaldo-Porfirio/security-log-analyzer/actions/workflows/ci.yml)

A small Python tool that parses Linux SSH authentication logs (`auth.log`) and flags IP addresses with repeated failed login attempts, a common sign of brute-force attacks.

## Features

- Parses `Failed password` entries from `auth.log`
- Flags IPs whose failed attempts reach a configurable threshold
- Prints a formatted table in the terminal (Rich)
- Exports each run to a timestamped CSV report in `reports/`
- Configurable through environment variables or a `.env` file
- Runs locally or in Docker

## Tech stack

Python 3.12 · Rich · python-dotenv · pytest · ruff · Docker · GitHub Actions

## Project structure

```
analyzer/
  parser.py     # reads the log and counts failed attempts per IP
  detector.py   # applies the brute-force threshold
  report.py     # writes the CSV report
logs/auth.log   # sample log for testing
tests/          # unit tests (pytest)
main.py         # entry point
```

## Configuration

Copy `.env.example` to `.env` and adjust:

| Variable | Default | Description |
| --- | --- | --- |
| `LOG_FILE` | `logs/auth.log` | Path to the log file to analyze |
| `BRUTEFORCE_THRESHOLD` | `3` | Failed attempts needed to flag an IP |

## How to run

```bash
python -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python main.py
```

With Docker, using the image published by CI:

```bash
docker run --rm ghcr.io/reinaldo-porfirio/security-log-analyzer:latest
```

Or building it locally:

```bash
docker build -t security-log-analyzer .
docker run --rm security-log-analyzer
```

To analyze a real server log, mount it into the container:

```bash
docker run --rm -v /var/log/auth.log:/data/auth.log:ro -e LOG_FILE=/data/auth.log security-log-analyzer
```

## Tests and lint

```bash
pip install -r requirements.txt -r requirements-dev.txt
ruff check .
python -m pytest
```

## CI/CD

The GitHub Actions workflow in `.github/workflows/ci.yml` runs on every push to `main`, every pull request and every `v*` tag:

1. **Lint**: `ruff check`
2. **Tests**: `pytest` on Python 3.12 and 3.13
3. **Docker**: builds the image and runs it against the sample log (smoke test)
4. **Publish**: on `main` and version tags only, pushes the image to GitHub Container Registry (`ghcr.io/reinaldo-porfirio/security-log-analyzer`)

The workflow runs with read-only permissions by default (only the publish job may write packages), pins every action to a commit SHA, and Dependabot keeps actions, Python packages and the base image up to date.

## Roadmap

- Detect more attack patterns (invalid users, `sudo` failures, port scans)
- Time-window based detection (N failures in M minutes)
- Export alerts to a dashboard (Grafana/Loki)
