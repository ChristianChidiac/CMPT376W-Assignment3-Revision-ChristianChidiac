# LogLens

LogLens is a local command-line script that counts CSV log records by level. It reads the input file without changing it and does not transmit or store log data outside your computer.

## Requirements

-Python 3.10 or newer
-A CSV file with headers named  `timestamp`, `level`, and `message`

LogLens uses only Python's standard library. You do not need to install a package or third-party dependencies.

## Quick start

1. Get the project files from the [LogLens repository](https://github.com/ChristianChidiac/CMPT376W-Assignment3-Revision-ChristianChidiac) and extract them if you downloaded a ZIP.
2. Open a terminal in the project root.
3. Run the sample check:

   ```bash
   python loglens.py --file data/sample_logs.csv --level ERROR
   ```

   Expected output:

   ```text
   Records matching ERROR: 2
   ```

## Count records

The `--file` argument is required. The optional `--level` argument accepts  `INFO`, `WARN`, or `ERROR`.

```bash
python loglens.py --file data/sample_logs.csv
```

```text
Records matching ALL: 6
```

To count one level, add it with `--level`, for example `--level WARN`.

For detailed installation steps, input examples, and troubleshooting, see the [installation and usage guide](docs/INSTALL.md).

## Handle log data carefully

LogLens processes the file locally and does not modify it. Log data may still contain private or sensitive information. Do not post an original log publicly when asking for help.
