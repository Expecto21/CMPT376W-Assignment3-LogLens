# Installation and Usage Guide

This guide covers how to check your Python version, download LogLens, run commands from the repository root, and troubleshoot common errors. For a summary of features and command-line flags, see [README.md](../README.md).

## 1. Check Prerequisites

Before running LogLens, make sure you have:

- **Python 3.10 or newer:** LogLens uses only the Python standard library. You do not need `pip`, virtual environments, or external packages.
- **Terminal access:** Everything runs locally on your computer; no internet connection is needed after you download the repository.
- **A valid CSV file:** A `.csv` file with the column headers `timestamp`, `level`, and `message` (or use `data/sample_logs.csv` to test).

### Check Your Python Version

Open a terminal and run:

```bash
python --version
