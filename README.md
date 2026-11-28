# LogLens - find all your log problems fast

LogLens is a command line Python script that counts records in your CSV log files. It is aimed for undergraduate computing students and new technical interns who understand basic CSV files and have used a terminal, but have not used LogLens. It reads CSV file and count record by log level but does not modify the file. Your data is only processed locally.

## Requirements

You need Python 3.10 or newer. Only require python standard library.

## Get started

Follow [LogLens installation and setup guide](docs/INSTALL.md) to get started.

After installation open a terminal in the repository root and

run following command that counts error records in sample CSV:

```bash
python loglens.py --file data/sample_logs.csv --level ERROR
```

Expected result:

```text
Records matching ERROR: 2
```

Count all records:

```bash
python loglens.py --file data/sample_logs.csv
```

Expected result:

```text
Records matching ALL: 6
```

If your using different Python launcher `pyhton3` or `py`, replace `python` with that.

python3:

```bash
python3 loglens.py --file data/sample_logs.csv
```

py:

```bash
py loglens.py --file data/sample_logs.csv
```

## Using the program with your own CSV

Your CSV must have header named exactly `timestamp`, `level`, and `message` and replace `data/sample_logs.csv` with your CSV file path.

## Arguments

`--file` is required. Specifies which CSV file to read.

`--level` is optional. Use `INFO`, `WARN`, or `ERROR` in uppercase to count selected log level. Omit `--level` to count all records.

To find valid options run this from the root:

```bash
python loglens.py --help
```

## Troubleshooting

Check [troubleshooting in installation guide](docs/INSTALL.md#troubleshooting) to get help with CSV header, file path, and Python.
