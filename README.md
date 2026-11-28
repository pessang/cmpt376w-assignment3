# LogLens - find all your log problems fast

LogLens is a really simple program that tells you what's happening in your logs. It is useful for developers, IT staff, customers, and anybody who has a computer. You don't really need to know anything about log files to get started. It finds problems in your files, so you can use it to make decisions about your system. Your data is always 100% secure.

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
Records matching ALL: 2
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

## Using the program

Run the following command after you have found the correct folder:

`loglens --input mylog.csv --severity error`

The software scans your log, fixes mistakes, and shows you what went wrong. You will see a number once it is finished. You can also run it on real production files without worrying about any side effects.

## Input format

The input should be a CSV file. Log files tend to have fields describing the time and what happened, but LogLens is flexible and will work with whatever columns your monitoring system uses. A small example is included somewhere in this repository.

## Questions

If something doesn't work, just contact the developers or create an issue. Make sure you describe the problem so somebody can help. This is a basic tool, so the instructions should be pretty obvious.
