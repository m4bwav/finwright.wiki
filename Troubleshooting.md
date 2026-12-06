Errors a missing or wrong prerequisite gives, and their fixes.

## Python

- **`'python' is not recognized as the name of a cmdlet`** (Windows) or **`python: command not found`** (macOS, Linux). Python is missing or not on the PATH. See [Install Python](Install-Python). On macOS and Linux, try `python3`.
- **Typing `python` opens the Microsoft Store.** A Windows shortcut stands in for Python. Install it from python.org ([Install Python](Install-Python#windows)).
- **`SyntaxError` when `fw.py` starts.** The Python is older than 3.10. Install a newer one.

## The guard hook

- **Every shell or tool call is blocked with `finwright guard: no Python 3 found, blocking the call`.** The guard found no Python, and fails closed so nothing slips past it. Install Python ([Install Python](Install-Python)) and restart the session.
- **Hook error mentioning `sh` on Windows** (`'sh' is not recognized`, or the hook never runs). Git for Windows is missing or its `sh` is not on the PATH. See [Install Git](Install-Git), then restart the session.
- **A call you meant to make is blocked with a code.** That is the guard working. Type `CONFIRM <code>` yourself to let that one call through.

## Data

- **`fw.py init` refuses the folder.** The folder is inside a git repository. Choose a folder outside every repository, with `--data` or `FINWRIGHT_DATA`.
- **`check` prints `PROBLEM rates.json ... was due to change`.** A dated figure in the skill (tax limits, savings bond values) is past its review date. Update the plugin, or ask the agent to refresh finwright, before trusting that figure.
