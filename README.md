# LogLens 

LogLens is a local command-line Python script that counts records in CSV log files by severity level. It is designed for undergraduate computing students and technical interns who need a quick way to inspect log exports without modifying files or sending data over a network.

# What LogLens Does

- **Counts records by severity level:** Filters CSV log entries by `INFO`, `WARN`, or `ERROR`, or counts every record when no level is specified.
- **Keeps input files unchanged:** Reads your CSV file without editing, repairing, or rewriting its contents.
- **Runs locally:** Processes all log data on your machine and never uploads, transmits, or stores files externally.

LogLens is a record-counting tool. It does not diagnose system failures or fix malformed log files.

## Prerequisites

- **Python 3.10 or newer** (uses only the Python standard library; no `pip` install or third-party packages are required)
- Basic familiarity with a command-line terminal and CSV files
- 
## Get started

First, get the project files from GitHub. Then install the program using `pip install log-lens` and run it by typing `loglens`. If you can't make it work, see docs/INSTALL.md. You probably won't need those instructions.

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
