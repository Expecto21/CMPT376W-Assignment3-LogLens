# LogLens

LogLens is a local command-line Python script that counts records in CSV log files by severity level. It is designed for undergraduate computing students and technical interns who need a quick way to inspect log exports without modifying files or sending data over a network.

## What LogLens Does

- **Counts records by severity level:** Filters CSV log entries by `INFO`, `WARN`, or `ERROR`, or counts every record when no level is specified.
- **Keeps input files unchanged:** Reads your CSV file without editing, repairing, or rewriting its contents.
- **Runs locally:** Processes all log data on your machine and never uploads, transmits, or stores files externally.

LogLens is a record-counting tool. It does not diagnose system failures or fix malformed log files.

## Prerequisites

- **Python 3.10 or newer** (uses only the Python standard library; no `pip` install or third-party packages are required)
- Basic familiarity with a command-line terminal and CSV files

For full setup, environment checks, and troubleshooting steps, see the [Installation and Usage Guide](docs/INSTALL.md).

## Repository Layout

```text
.
├── data/
│   └── sample_logs.csv    # Sample CSV file for testing
├── docs/
│   ├── FACT_SHEET.md      # Verified technical specification
│   └── INSTALL.md         # Step-by-step setup and troubleshooting guide
├── loglens.py             # Main command-line script
└── README.md              # Project overview and quick reference
```

## Quick Start

1. Download or clone this repository to your computer.
2. Open a terminal and move into the repository root folder (the directory containing `loglens.py`).
3. Run LogLens with the sample log file:

```bash
python loglens.py --file data/sample_logs.csv --level ERROR
```

Expected output:

```text
Records matching ERROR: 2
```

Depending on your system setup, you may need to use `python3` or `py` instead of `python`.

## Command-Line Options

Run all commands from the repository root directory:

| Option | Required | Description | Valid Values |
| :--- | :--- | :--- | :--- |
| `--file` | Yes | Path to the input CSV log file | Any valid CSV file path (e.g., `data/sample_logs.csv`) |
| `--level` | No | Filters records by severity level; counts all records if omitted | `INFO`, `WARN`, `ERROR` (uppercase) |
| `--help` | No | Displays command-line usage and option details | None |

### Additional Examples

Count all records in the sample dataset by omitting `--level`:

```bash
python loglens.py --file data/sample_logs.csv
```

Expected output:

```text
Records matching ALL: 6
```

Display command-line help:

```bash
python loglens.py --help
```

## Input CSV Format

Your input file must be a `.csv` file with the following exact column headers in the first row:

- `timestamp`: Date and time of the log entry
- `level`: Severity level (`INFO`, `WARN`, or `ERROR`)
- `message`: Description of the log event

Example (`data/sample_logs.csv`):

```csv
timestamp,level,message
2026-11-01T08:15:00Z,INFO,Service started
2026-11-01T08:17:22Z,ERROR,Database connection timed out
```

## Reporting Issues

If you run into a problem:

1. Check the troubleshooting table in [docs/INSTALL.md](docs/INSTALL.md#5-troubleshooting).
2. If the issue is not resolved, open an issue in this repository with the command you ran, the error message, and your Python version.
3. **Do not post private or sensitive log files publicly.** Share only a short description of the issue and a minimal, sanitized CSV example.
