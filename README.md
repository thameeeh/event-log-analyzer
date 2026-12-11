# Event Log Analyzer

The analyzer loads event logs, filters events by severity, counts events by object, 
calculates the error rate and reports a BLUETOOTH session durations

## Run the analyzer

Tested in Python 3.14.8
In the repository root run the following:

```
python "python task/starter.py" "path/to/your-log.csv"
```
Replace `path/to/your-log.csv` with an actual path to a log file.

Or run it from `gui.py`:

```
python "python task/gui.py"
```
Select your log file in the window that opens, then follow the prompts in the terminal.

## Handling invalid rows

By default, `starter.py` stops when it encounters an invalid event row.

Use `--skip-invalid` to skip malformed rows and continue loading:

```powershell
python "python task/starter.py" "path/to/your-log.csv" --skip-invalid
```
Each skipped row produces a warning containing the filename, data-row number and reason.
Data-row numbering starts at 1 and excludes the header and optional `sep=` line

Statistics are calculated from the successfully loaded events

File-level problems such as missing headers or an invalid delimiter declaration still stop loading.

## Quick Stop

Use `--quick-stop` to stop the program at the first found ERROR.

```powershell
python "python task/starter.py" "path/to/your-log.csv" --quick-stop
python "python task/starter.py" "path/to/your-log.csv" --quick-stop --skip-invalid
```
First error means the first event in file order with severity ERROR or higher. Malformed rows
are handled separately according to the --skip-invalid setting.

The program prints that event and stops processing further rows.
If no matches found, it processes the whole file and reports that nothing was found.

Quick-stop performs a search only. It does not calculate whole-file statistics,
including the error rate, event counts or Bluetooth session durations.

## Input format

The log must contain ALL 11 headers below. They can appear in any order:
"Event number", "Timestamp", "Severity", "Object name",
"Object ID", "Event ID", "Event name","Description",
"Remedy", "Readable", "Raw"

Without them all, the analyzer will throw errors about missing headers.

The "Timestamp" column uses `YYYY-MM-DD HH:MM:SS`, for example `2026-01-01 12:00:00`.
The "Severity" column accepts Info, Warning or Error.
The "Event number", "Object ID", "Event ID" columns must be integers.

Save the log as UTF-8. The analyzer uses tabs by default.
An optional first line beginning with sep= can specify a single-character delimiter.
For example, sep=, tells the analyzer to use commas.
The header row follows that line.

## Generator loading and memory usage

Function `iter_events()` yields events individually.
Function `load_events()` collects them into a list for the analyzer.

Callers stopping iteration early should use `contextlib.closing()` to close the generator and its file

| Approach | Events processed | Peak tracked memory |
|---|---:|---:|
| Collect events into a list | 2,156,187 | 1,077.92 MiB |
| Consume events individually and count them | 2,156,187 | 0.96 MiB |

I used `tracemalloc`, starting the tracking before loading and reading the peak after
processing the entire file. Both approaches processed the same file.
One retained all event objects in a list, while the other counted events without collecting them.

These are local measurements of tracked Python allocation. The streaming experiment
retained only the current event and a counter. Normal full analysis still collects a list,
so this reduction doesn't describe its memory usage.

## Development

The analyzer uses Python’s standard library. To run the development checks,
activate a virtual environment and install the tools below.

```
python -m pip install -r requirements.txt
python -m pip install pytest-cov pylint
```

This runs the test suite and gives a coverage report:
```
python -m pytest
python -m pytest --cov=starter --cov-branch --cov-report=term-missing
```

This lints the files.
```
python -m pylint "python task/starter.py" tests
```
