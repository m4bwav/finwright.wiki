New to this? Do these in order, skipping any you already have.

1. Python 3.10 or later. Skip if `python --version` prints 3.10 or later; otherwise see [Install Python](Install-Python).
2. On Windows only, Git for Windows, for its `sh`. Skip if `sh --version` prints a version; otherwise see [Install Git](Install-Git).
3. The plugin, as below.

Stuck? See [Troubleshooting](Troubleshooting).

## Install

In Claude Code:

```
/plugin marketplace add m4bwav/finwright
/plugin install finwright@finwright
```

Restart the session so the guard hook loads. Other agents: copy `skills/finwright` into the agent's skills folder; the [README](https://github.com/m4bwav/finwright#install) has the details.

## A first check

Ask the agent:

> Do my net worth check.

The skill walks through each account, tells you which statement to download, and runs the script. To try the script yourself, from the plugin folder:

```sh
python skills/finwright/scripts/fw.py init
```

```text
finwright data folder ready: C:\Users\<you>\finwright-data
Next: `fw.py account add`, then `fw.py balance set` for each account, then `fw.py networth`.
```

That output is from Windows 11 on 2026-12-06 (with `--data` pointing at a test folder; the path above shows the default). `fw.py` refuses to create the folder inside a git repository. Set `FINWRIGHT_DATA` to keep it elsewhere.

## Where your data lives

`$FINWRIGHT_DATA` or `~/finwright-data`: plain CSV and JSON you can open in a spreadsheet. Keep disk encryption on, and never put the folder in a repository or a synced folder without encrypting it first.
