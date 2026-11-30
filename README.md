# LogLens

LogLens is Python script that runs in your local computer with command line. It is for undergraduate computing students and new technical interns who understand and experience with CSV and terminal. It reads CSV file and count record by log level but does not modify the file. Your CSV file data does not process outside of your computer.

## Requirements

You need Python 3.10 or newer.

## Get started

Follow instruction for [LogLens installation](docs/INSTALL.md) to get started.

After finishing the installation open a terminal in the repository root and run the command below.

Counts error records in sample CSV:

```bash
python loglens.py --file data/sample_logs.csv --level ERROR
```

Expected result:

```text
Records matching ERROR: 2
```

Count all records in sample CSV:

```bash
python loglens.py --file data/sample_logs.csv
```

Expected result:

```text
Records matching ALL: 6
```

If you are using different Python launcher such as `python3` or `py`, replace `python` with that.

python3:

```bash
python3 loglens.py --file data/sample_logs.csv
```

py:

```bash
py loglens.py --file data/sample_logs.csv
```

## Using the program with your own CSV

For your own CSV file you must have header named exactly `timestamp`, `level`, and `message`. Also, replace `data/sample_logs.csv` with your CSV file path.

## Arguments

`--file` is required. It specifies file path to CSV file that you want to use.

`--level` is optional. Use `INFO`, `WARN`, or `ERROR` in uppercase to count selected log level. To count all records remove `--level` from command.

To find other possible options use following command from the root repository:

```bash
python loglens.py --help
```

## Help

Check [Help section in installation guide](docs/INSTALL.md#help) to get help with CSV header, file path, and Python.
