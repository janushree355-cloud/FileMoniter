
## Overview

File Integrity Monitor (FIM) is a command-line security tool written in Python that detects unauthorized or accidental changes to files in a directory. It works by recording a cryptographic fingerprint (a SHA-256 hash) of every file when the directory is in a trusted state, and later comparing the directory against that record. Any file that was added, modified or deleted is reported immediately.

## Problem Statement

Attackers who gain access to a system often modify configuration files, replace system binaries, or upload malicious scripts such as web shells. These changes can go unnoticed for a long time. File integrity monitoring is a standard security control (referenced in frameworks such as NIST SP 800-53 and PCI DSS) that helps detect such tampering early. This project provides a lightweight, dependency-free implementation of that idea.

## How It Works

1. **Baseline creation:** The tool scans the chosen directory recursively and calculates a SHA-256 hash for every file. The hashes, the scan time and the directory path are saved in a JSON baseline file.
2. **Integrity check:** The tool scans the directory again and compares the new hashes with the baseline.
3. **Report:** Files are classified as **added** (not in the baseline), **modified** (hash changed) or **deleted** (in the baseline but no longer present).

Files are read in 64 KB chunks, so even very large files are hashed without using much memory.

## Key Features

- SHA-256 hashing, which is collision-resistant and suitable for tamper detection
- Recursive directory scanning
- Configurable ignore list (defaults to `.git` and `__pycache__`)
- Clear report with `[ADDED]`, `[MODIFIED]` and `[DELETED]` labels
- Optional JSON output for use in scripts and dashboards
- Exit codes for automation: `0` means no changes, `1` means changes detected, `2` means the baseline is missing
- Handles unreadable files without crashing
- No external dependencies (pytest is only needed for running tests)

## Technologies Used

- **Language:** Python 3.9+
- **Libraries:** `hashlib`, `argparse`, `json`, `pathlib` (all from the standard library)
- **Testing:** pytest
- **CI/CD:** GitHub Actions, running the tests on Python 3.9, 3.11 and 3.12

## Project Structure

- `fim/core.py` contains the hashing, scanning, baseline and comparison logic
- `fim/cli.py` contains the command-line interface
- `tests/test_fim.py` contains unit tests for hashing, scanning, comparison and the CLI
- `.github/workflows/tests.yml` contains the automated test workflow

## Example Usage

```bash
python -m fim baseline ./my_folder -b baseline.json
python -m fim check ./my_folder -b baseline.json
```

Sample output:

```
[MODIFIED] config/settings.py
[ADDED] uploads/shell.php
[DELETED] logs/audit.log
Integrity check FAILED: changes detected.
```

## Testing

The project includes unit tests that verify the following:

- Hashing is correct against a known SHA-256 value
- Ignored folders are skipped during scanning
- Added, modified and deleted files are classified correctly
- The CLI returns the right exit codes and output
- A missing baseline is handled gracefully

## Limitations

- The baseline file itself could be tampered with by an attacker. In real deployments it should be stored on read-only or separate storage, or be digitally signed.
- The tool checks file contents only, not permissions, ownership or timestamps.
- It runs on demand and does not monitor in real time.

## Future Enhancements

- Real-time monitoring using file system events
- Tracking of file permissions and ownership
- Signing the baseline with HMAC to prevent tampering
- Email or Slack alerts when changes are detected
- A web dashboard for viewing scan history

## Use Cases

- Detecting tampering on web servers and configuration directories
- Verifying that a project or backup has not been altered
- Learning how integrity monitoring works in cybersecurity coursework
- Adding a simple integrity check to a CI/CD pipeline or scheduled job

## License

Released under the MIT License.
