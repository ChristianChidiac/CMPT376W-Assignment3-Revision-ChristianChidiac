# Install and use LogLens

LogLens is a local Python script for counting CSV records by log level. This guide is for readers who are comfortable using a terminal and a basic CSV file but are new to LogLens. For a short overview and quick start, see the [README](../README.md).

## Requirements

-Python 3.10 or newer
-A terminal and a CSV file with headers named  `timestamp`, `level`, and `message`

LogLens uses only Python's standard library. No `pip install` step or third-party dependency is required.

## Get the project files

1. Open the [LogLens repository](https://github.com/ChristianChidiac/CMPT376W-Assignment3-Revision-ChristianChidiac).
2. Select **Code** and download the ZIP archive, then extract it.
3. Open a terminal in the extracted project root.

## Run the sample

From the project root, run:

```bash
python loglens.py --file data/sample_logs.csv --level ERROR
```

The expected output is:

```text
Records matching ERROR: 2
```

To count all records instead, omit the `--level` argument:

```bash
python loglens.py --file data/sample_logs.csv
```

```text
Records matching ALL: 6
```

## Check your own CSV file

The `--file` argument is required. Provide the path to your CSV file.

```bash
python loglens.py --file "path/to/your-log.csv" --level WARN
```

The CSV must include the headers `timestamp`, `level`, and `message`. Log levels must be `INFO`, `WARN`, or `ERROR`. The `--level` argument is optional, and all records are counted if it is omitted. The input file is read locally and is not modified.

To see the available command-line options, run:

```bash
python loglens.py --help
```

## Troubleshooting and support

If you encounter one of these issues, try the following fix:

- **`File not found`** — Run the command from the project root so `loglens.py` can be found.
- **CSV is missing required columns** — Check that the header row includes `timestamp`, `level`, and `message`, with the exact spelling.
- **Invalid choice for `--level`** — Use one uppercase value: `INFO`, `WARN`, or `ERROR`.
- **Cannot read file** — Check that you have permission to read the CSV file.
- **Python command is unavailable** — Confirm that Python 3.10 or newer is available and installed on your computer.

When requesting help, include the command you ran and the exact error message. Do not attach or post an original log that may contain private or sensitive information.





