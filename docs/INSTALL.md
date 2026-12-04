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

If `python` is not found or shows a version older than `3.10`, try `python3 --version` or `py --version`. If none of those commands report Python 3.10 or newer, install a newer version of Python before continuing.

## 2. Download the Repository

LogLens runs directly as a Python script and is **not** installed through `pip`.

1. Open the LogLens repository on GitHub.
2. Click **Code** > **Download ZIP** (or clone the repository with Git).
3. Extract the ZIP folder to a location on your computer.
4. Open your terminal and navigate to the **repository root directory** (the top-level folder that contains `loglens.py`, `README.md`, `data/`, and `docs/`):

```bash
cd path/to/CMPT376W-Assignment3
```

5. Run `ls` (macOS/Linux) or `dir` (Windows) to confirm that `loglens.py` is in your current folder.

## 3. Test with the Sample Log File

Run LogLens on `data/sample_logs.csv` to verify that everything works:

```bash
python loglens.py --file data/sample_logs.csv --level ERROR
```

Expected output:

```text
Records matching ERROR: 2
```

To count every record regardless of severity level, leave out `--level`:

```bash
python loglens.py --file data/sample_logs.csv
```

Expected output:

```text
Records matching ALL: 6
```

## 4. Run LogLens on Your Own CSV File

1. Check that your CSV file begins with the header row `timestamp,level,message` and uses uppercase severity values (`INFO`, `WARN`, or `ERROR`).
2. From the repository root directory, run `loglens.py` with the `--file` flag pointing to your CSV:

```bash
python loglens.py --file path/to/your_logs.csv --level WARN
```

LogLens prints the matching record count to the terminal without changing your CSV file.

## 5. Troubleshooting

| Problem | Common Cause | Solution |
| :--- | :--- | :--- |
| `can't open file '.../loglens.py': No such file or directory` | Your terminal is in the wrong folder. | Use `cd` to move into the repository root folder containing `loglens.py` and run the command again. |
| File-not-found error for your CSV file | The path passed to `--file` is misspelled or points to the wrong directory. | Check the file path and re-run with the correct path (for example, `--file data/sample_logs.csv`). |
| `python: command not found` or syntax errors | Python uses a different launcher name on your system, or your version is below 3.10. | Try `python3` or `py` instead of `python`, and check that your version is `3.10` or newer. |
| `0` records matched unexpectedly | `--level` was entered in lowercase (such as `error`), or the CSV values are lowercase. | Use uppercase values (`INFO`, `WARN`, or `ERROR`) for `--level` and in the CSV `level` column. |
| CSV header or column error | The CSV file does not have the expected column names. | Make sure the first line of your CSV is `timestamp,level,message`. |

### Getting Help

If you still have trouble after checking the table above, open an issue in the GitHub repository with:

- The exact command you ran and the full error output
- Your operating system and Python version (`python --version`)
- A **minimal, sanitized** CSV snippet that reproduces the problem

**Never upload private, proprietary, or sensitive log files to a public GitHub issue.**
