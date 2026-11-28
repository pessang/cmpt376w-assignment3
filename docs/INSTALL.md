# How to install LogLens and use it

These instructions are for everyone. They should work the same way on every machine, so read through them and do what they say.

## Requirements

Python 3.10 or newer

## Downloading the project 

1. Go to main page of LogLens GitHub repository

2. Select Code 

3. Select Download ZIP

4. Extract the ZIP

## Opening the project

1. Open terminal

2. Navigate to extracted folder where it has loglens.py and data foler (root repository)

3. Run command

## Check setup

Run this command to count error records:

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

## Running a check

First, take a CSV file from your logging system and put it in the project directory. It needs the columns `date`, `severity`, and `details` or the tool might fail. Running it is easy:

python loglens.py data/sample_logs.csv

For your own files, type `python loglens.py --file /Users/alex/Desktop/system-log.csv --level error`. This will print results when the analysis is over. You can find the example data in the project somewhere.

## Problems and fixes

If you see a "file not found" error, reinstall Python and try again. If the software complains about the CSV, there might be something wrong with your system. If none of this works, open a public GitHub issue and attach your entire original CSV so the team can investigate. Please do not waste the maintainers' time with problems caused by skipped steps.
