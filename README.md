# LogLens 

LogLens is a local command-line Python script that counts records in CSV log files by severity level. It is designed for undergraduate computing students and technical interns who need a quick way to inspect log exports without modifying files or sending data over a network.

# What LogLens Does

- **Counts records by severity level:** Filters CSV log entries by `INFO`, `WARN`, or `ERROR`, or counts every record when no level is specified.
- **Keeps input files unchanged:** Reads your CSV file without editing, repairing, or rewriting its contents.
- **Runs locally:** Processes all log data on your machine and never uploads, transmits, or stores files externally.

LogLens is a record-counting tool. It does not diagnose system failures or fix malformed log files.

## Requirements and things

You need Python. Most computers already have it, and version 3.6 or later should be good enough. It works on Windows, Mac, and Linux. Other than that, there is not much to know.

## Get started

First, get the project files from GitHub. Then install the program using `pip install log-lens` and run it by typing `loglens`. If you can't make it work, see docs/INSTALL.md. You probably won't need those instructions.

## Using the program

Run the following command after you have found the correct folder:

`loglens --input mylog.csv --severity error`

The software scans your log, fixes mistakes, and shows you what went wrong. You will see a number once it is finished. You can also run it on real production files without worrying about any side effects.

## Input format

The input should be a CSV file. Log files tend to have fields describing the time and what happened, but LogLens is flexible and will work with whatever columns your monitoring system uses. A small example is included somewhere in this repository.

## Questions

If something doesn't work, just contact the developers or create an issue. Make sure you describe the problem so somebody can help. This is a basic tool, so the instructions should be pretty obvious.
