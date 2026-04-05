# remediam-03-nmap-vuln-nse-runner

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)
[![Python](https://img.shields.io/badge/Python-3.10%2B-blue.svg)](https://www.python.org/)
[![Remediam](https://img.shields.io/badge/Brand-Remediam-black.svg)](#)
[![Cybersecurity](https://img.shields.io/badge/Focus-Cybersecurity-red.svg)](#)
[![SEO](https://img.shields.io/badge/SEO-Optimized-orange.svg)](#)

Standalone project from the Remediam cybersecurity portfolio.

# 03 - Nmap Vulnerability NSE Runner

## Overview

Runs vulnerability NSE scan workflows in controlled environments for security validation and reporting.

## Tech Stack

- Python 3
- Linux command-line tools

## Folder Structure

- `src/main.py`: Starter entrypoint
- `data/`: Input files
- `output/`: Generated reports
- `tests/`: Future test cases

## Run Steps

1. Go to this project folder.

```bash
cd projects/03-nmap-vuln-nse-runner
```

2. (Optional) create and activate a virtual environment.

```bash
python3 -m venv .venv
source .venv/bin/activate
```

3. Run the project.

```bash
python3 src/main.py --target scanme.nmap.org
```

4. Check generated files inside `output/`.

## Example Command

```bash
python3 src/main.py --target scanme.nmap.org
```

## Safety Note

Use this project only on systems, networks, and domains you own or are authorized to test.
