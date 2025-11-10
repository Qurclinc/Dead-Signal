# Dead Signal

A Python utility that automatically dumps files from USB flash drives when they are inserted into the system (Windows only).

## Features

- **Automatic Detection**: Detects new USB devices automatically.
- **Pattern Filtering**: Extracts only files matching user-defined regex patterns.
- **Organized Storage**: Creates unique directories for each extraction session.
- **Stealth Operation**: Runs silently in the background.

## Installation

1. Ensure you have Python 3.6+ installed and added to PATH.
2. Clone or download this script.
3. No additional dependencies are required (uses standard library only).

## Usage

```bash
# Copy all files from inserted USB drives
python dead_signal.py

# Copy only .docx files
python dead_signal.py -p ".*\.docx"
```

Or just double-click `HideBat.vbs` to run the script in the background without a CMD window. To stop it, open Task Manager, find the process named __wscript.exe__, and terminate it.
Don't forget to modify arguments in `run.bat` to adjust the pattern according to your needs (.*\.docx by default)