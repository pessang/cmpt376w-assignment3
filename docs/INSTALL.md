# How to install LogLens and use it

LogLens is executed from the root repository. Does not require any third-party dependencies, no need to install anything using pip.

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

3. Run command listed on [Check setup](INSTALL.md#check-setup)

## Check setup

Run this command to count error records:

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

After the check is completed go to [README to see usage example](../README.md) of filtering it by log level or count records in your own CSV file.

## Troubleshooting

**File not found:** Check if you terminal is in root repository which is folder containing loglens.py Check the file path, `--file`, is the correct path to CSV file.

**Python launcher error:** If `python` does not work use `python3` or `py`. Use Python 3.10 or newer.

**CSV header error:** Check you named CSV column header exactly `timestamp`, `level`, and `message`.

**Log level error:** Check you used `INFO`, `WARN`, or `ERROR` and in uppercase for `--level`.  

If none of this works, open a public GitHub issue, describe the problem and attach sanitized or minimal example CSV so the team can investigate. **Do not post any private or sensitive CSV log data to public**
