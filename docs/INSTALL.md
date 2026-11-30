# How to install LogLens

Executes loglens.py from root repository. Does not require any third-party dependencies, no need to install anything using pip.

## Requirements

You need Python 3.10 or newer.

## Downloading the project 

1. Go to main page of LogLens GitHub repository

2. Select Code 

3. Select Download ZIP

4. Extract the ZIP

## Opening the project

1. Open terminal

2. Navigate to extracted folder where it has loglens.py (root repository)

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

After the check is completed go to [README to see usage examples](../README.md) such as using your own CSV file.

## Troubleshooting

**File not found:** Check if your terminal is in root repository. Check the file path is the correct path to CSV file which is written after `--file` argument.

**Python launcher error:** If `python` does not work use `python3` or `py`. Check if you are using Python 3.10 or newer.

**CSV header error:** Check if you named CSV column header correctly to `timestamp`, `level`, and `message`.

**Log level error:** Check you used `INFO`, `WARN`, or `ERROR` and in uppercase for `--level` argument.  

If none of this works, open a public GitHub issue, describe the problem and attach sanitized or small sample CSV so the team can investigate. **Do not post any private or sensitive CSV log data to public**
