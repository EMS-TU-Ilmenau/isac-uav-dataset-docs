---
title: Getting Started
weight: 10
description: >-
  How the ISAC UAV Dataset is organized and how to download it.
---

Welcome to the ISAC UAV Dataset from Technische Universität Ilmenau.
This page covers what you'll download, how to select scenarios, and how to download and verify the data from REFODAT.

## What you'll get

The dataset contains 60 scenarios across 360 files, totaling about 200 GB.
Each scenario is recorded at three receivers (Rx) and consists of two file types:
- A **channel file** (`_channel.h5`), containing the sampled channel transfer functions \(H(f,t)\).
- A **target file** (`_target.h5`), containing the UAV groundtruth position.

This adds up to 6 files per scenario: one channel file per Rx (3 total), plus 3 identical copies of the target file (one per Rx) — the redundant copies let you work with a single Rx without needing the other files.

See [Data Format]({{< relref "data-format" >}}) for the full naming convention and file structure.

## Access

The dataset is available on [REFODAT (DOI: 10.71758/refodat.19)](https://doi.org/10.71758/refodat.19).

## Download the data

The measurement files are hosted on REFODAT rather than stored in Git. The repository's `downloader.py` script automatically retrieves the torrent descriptor from REFODAT, downloads the selected scenarios via BitTorrent, extracts their HDF5 files, and verifies them against the SHA-256 checksums in `scenarios.checksum`.

File integrity is tracked via SHA checksums in `scenarios.checksum`; its git history also lets you see when a dataset file has changed.

### 1. Clone the repository and install requirements

```
git clone https://github.com/EMS-TU-Ilmenau/isac-uav-dataset.git
cd isac-uav-dataset
```

> [!TIP]
> Consider installing the requirements into a virtual environment (e.g., `python -m venv venv && source venv/bin/activate`) to avoid conflicts with your system packages.

```
python -m pip install -r requirements.txt
```

The requirements include `libtorrent` 2.x (`>=2,<3`) for downloading and, on Windows, `windows-curses` for the interactive scenario picker. Use `--scenario` or `--all` to bypass the picker if your terminal does not support it.

### 2. Run the downloader

Run the script in a terminal to open the interactive scenario picker. After the welcome message, press any key to continue:

```bash
python downloader.py
```

Use the **Up/Down arrows** to move, **Space** to toggle a scenario, **A** to select all or none, **Enter** to download your selection, and **Esc** to cancel.

To download every scenario explicitly, use:

```bash
python downloader.py --all
```

When standard input is not a terminal, running without selection arguments defaults to all scenarios. Use `--scenario` to limit scripted downloads to specific scenarios.

> [!WARNING]
> The extracted dataset consumes about 200 GB. Allow additional space for the downloaded archives and temporary extraction files on the destination drive. Select fewer scenarios at a time if space is limited. Download time depends on your internet connection; when working with a remote machine, we recommend a `screen` or `tmux` session.

Alternatively, you can specify scenarios with:

```bash
python downloader.py --scenario SCENARIO_1 SCENARIO_2 ... SCENARIO_N
```
See the full list of [available scenarios]({{< relref "data-format#available-scenarios" >}}) to pick which ones to download.
Pass the desired scenarios separated by spaces, e.g.,
```bash
python downloader.py --scenario 1to2_H15_V11 2to3_H15_V11
```

Files are saved in the current working directory by default. Choose another destination with `--output-dir PATH`.

On reruns, the downloader verifies existing HDF5 files and skips those with matching checksums. Missing or invalid files are downloaded again. Temporary downloads are cleaned up, including after an interruption; interrupted torrent downloads are not retained for resuming. Use `--no-cleanup` to keep successfully downloaded and verified archives.

### Command-line help

For all available options, run:

```bash
python downloader.py --help
```

```text
usage: downloader.py [-h] [-s SCENARIO [SCENARIO ...] | --all]
                     [--output-dir OUTPUT_DIR] [--shasum-file SHASUM_FILE]
                     [-nc] [-o]

Download REFODAT scenarios via BitTorrent and verify their extracted HDF5
files.

options:
  -h, --help            show this help message and exit
  -s, --scenario SCENARIO [SCENARIO ...]
                        Scenario names to download
  --all                 Download every scenario
  --output-dir OUTPUT_DIR
  --shasum-file SHASUM_FILE
  -nc, --no-cleanup     Keep downloaded archives
  -o, --overwrite       Download and replace existing files
```

> [!NOTE]
> **Existing users:** The original TU Ilmenau download server has been retired. Existing HDF5 files and their checksums are unchanged and can still be used. To download more scenarios, update your repository checkout and install the current requirements before running the downloader. Point `--output-dir` to your existing files so they can be verified and reused.

> [!TIP]
> **Download troubleshooting:** If a download stalls, check that the REFODAT web seed or torrent peers are reachable and that your network permits BitTorrent traffic. For manual downloads, visit the [dataset on REFODAT](https://doi.org/10.71758/refodat.19).
