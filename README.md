# DFIR Toolkit

A Python toolkit for **Digital Forensics and Incident Response (DFIR)** triage: calculate file hashes, inspect filesystem metadata, flag suspicious filenames, collect recent Chrome artifacts, and produce investigation reports.

The project provides an interactive command-line workflow and a Streamlit dashboard. It is an early-stage, rule-based tool: the modules named `ai_assistant` generate templated summaries and answer keyword-based questions without an external AI service or API key.

## Features

| Component | Current behavior |
| --- | --- |
| File hashing | Calculates MD5, SHA-1, and SHA-256 in chunks. |
| File metadata | Reports path, size, extension, and filesystem timestamps. |
| Suspicious-file checks | Flags executable extensions, multiple extensions, dot-prefixed names, and files larger than 50 MiB. |
| IOC checks | Matches filename keywords, executable extensions, and multiple extensions; does not inspect file contents or query threat intelligence. |
| Risk assessment | Assigns a numeric score and LOW, MEDIUM, or HIGH label using three rules. |
| Browser artifacts | Reads the latest 10 URL records and latest 10 downloads from the Windows Chrome Default profile. |
| Timeline | Combines two file events with up to five browser records and five downloads, with basic severity labels. |
| Investigation assistant | Produces a rule-based summary and answers a small set of investigation questions. |
| CSV export | CLI exports timeline, browser history, and download history to `reports/`. |
| Dashboard | Accepts a file upload and displays a risk assessment and basic metrics. |

## Project structure

Application files and packages live directly at the repository root:

```text
DFIR-Tool/
├── main.py                   # Interactive CLI investigation workflow
├── dashboard.py              # Streamlit upload and risk dashboard
├── requirements.txt          # Third-party Python dependencies
├── ai_assistant/             # Rule-based summary and question handling
├── analysis/                 # Suspicious-file heuristics
├── browser_forensics/        # Chrome history and download extraction
├── hashing/                  # File hash calculation
├── ioc_detection/            # Filename-based IOC checks
├── metadata/                 # Filesystem metadata collection
├── reporting/                # CSV report export
├── risk_engine/              # Risk score calculation
├── timeline/                 # Event assembly and severity labels
├── utils/                    # Chrome timestamp conversion
└── examples/
    ├── sample.txt            # Small example text file
    ├── invoice.pdf.exe       # Empty filename-detection fixture
    └── reports/              # Previously committed example CSV output
```

The former `dfir_toolkit/dfirtoolkit/` wrapper directories have been removed. Run commands from the repository root. New reports go into root-level `reports/`; the files under `examples/reports/` are historical examples, not results of your current investigation.

## Installation

Use a modern Python 3 environment (Python 3.10+ recommended) and Git. Dependency versions are currently unpinned; no tested version matrix is established.

```bash
git clone https://github.com/omikasinghOS/DFIR-Tool.git
cd DFIR-Tool
python -m venv .venv
```

Activate the environment on Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

Or on macOS / Linux:

```bash
source .venv/bin/activate
```

Install the dependencies:

```bash
python -m pip install -r requirements.txt
```

File-analysis modules can be used independently of Chrome. The full CLI currently requires the Windows Chrome Default-profile database described below.

## Usage

### Interactive CLI

```bash
python main.py
```

At `Enter file path:`, supply an existing file path without surrounding quotes, for example:

```text
examples/sample.txt
```

The CLI analyzes the file, collects browser artifacts, builds the event table, prints findings and a summary, then prompts for an investigation question. Supported examples include:

- `Why is this file suspicious?`
- `What is the risk?`
- `Show IOC findings`

After the question is answered, the CLI writes:

```text
reports/forensic_timeline.csv
reports/browser_history.csv
reports/download_history.csv
```

Report filenames are reused and overwritten on subsequent runs. Archive each investigation's output separately if it needs to be retained.

### Streamlit dashboard

```bash
python -m streamlit run dashboard.py
```

Open the local URL printed by Streamlit, upload a file, and select **Analyze Evidence**. The current dashboard displays risk and IOC metrics; it does not run the CLI's browser collection, timeline construction, assistant, or CSV export.

Uploads are saved in the working directory using their original filenames and may overwrite an existing file with the same name. Use a disposable working copy for dashboard trials. The “Timeline Events” and “Evidence Sources” metrics are currently fixed placeholders, and the IOC count includes the “No IOC indicators found” message when no indicators match.

### File-only analysis

This example runs from the repository root without browser access or third-party dependencies:

```python
from hashing.file_hash import calculate_hashes
from metadata.file_metadata import get_file_metadata
from analysis.suspicious_detector import analyze_file
from ioc_detection.ioc_detector import detect_iocs
from risk_engine.risk_scoring import calculate_risk

file_path = "examples/sample.txt"
print(calculate_hashes(file_path))
print(get_file_metadata(file_path))
print(analyze_file(file_path))
print(detect_iocs(file_path))
print(calculate_risk(file_path))
```

## Risk scoring

| Rule | Score added |
| --- | ---: |
| Extension is `.exe`, `.bat`, `.scr`, `.cmd`, or `.ps1` | 40 |
| Filename contains more than one dot | 25 |
| File size exceeds 50 MiB | 10 |

Risk levels are **LOW** below 40, **MEDIUM** from 40 through 69, and **HIGH** at 70 or above. These are heuristic scores, not probabilities. For example, the empty `examples/invoice.pdf.exe` fixture scores 65 (MEDIUM) because of its filename alone. IOC keywords do not add to this score; the summary also uses its own assessment thresholds.

## Browser collection and current limitations

- Both browser collectors use `~\AppData\Local\Google\Chrome\User Data\Default\History`. Other operating systems, browsers, and Chrome profiles are not automatically discovered.
- The collectors copy the database to `temp_history` / `temp_downloads` in the working directory before querying SQLite. Close Chrome if the database cannot be copied. A failed collection can leave a temporary copy behind.
- Missing or unreadable browser databases return an error string. The CLI's timeline builder expects DataFrames, so the full workflow can fail with an error such as `'str' object has no attribute 'head'`. Use the file-only example when the supported database is unavailable.
- The timeline is assembled in source order, not sorted chronologically. Chrome URL records contain last-visit times, not every individual visit.
- Chrome timestamps are converted from the 1601 epoch without timezone labels; file timestamps use local formatted strings. The metadata field “Created Time” uses `st_ctime`, which represents metadata-change time on Unix-like systems, not necessarily file creation.
- Filename checks can produce false positives and false negatives. The toolkit does not execute samples, perform malware sandboxing, scan file contents for IOCs, or establish chain of custody.
- Invalid file paths can stop the CLI. Analyze accessible working copies and verify findings independently before drawing incident conclusions.

## Troubleshooting

| Symptom | Action |
| --- | --- |
| `ModuleNotFoundError: pandas` or `streamlit` | Activate `.venv` and run `python -m pip install -r requirements.txt`. |
| `streamlit` command is unavailable | Run `python -m streamlit run dashboard.py` with the environment's Python. |
| Chrome database not found / timeline `head` error | Check the Windows Default-profile path, or use file-only analysis. |
| File not found | Supply an existing absolute path or a path relative to the repository root; omit surrounding quotes at the prompt. |
| Report export fails | Check write access to the working directory and ensure the input is a DataFrame. |

## Contributing

Keep changes focused and explain how to reproduce and verify them. Useful improvements include configurable browser paths, graceful handling of unavailable artifacts, isolated upload storage, normalized and sorted timestamps, and automated tests.

Before proposing a change, check Python syntax from the root:

```bash
python -m compileall -q main.py dashboard.py ai_assistant analysis browser_forensics hashing ioc_detection metadata reporting risk_engine timeline utils
```

Exercise the affected workflow with synthetic fixtures. Do not commit real evidence, browser database copies, private investigation reports, virtual environments, or Python bytecode. Generated reports and temporary database filenames are ignored by Git.

## License

This repository currently does not include a license file. No open-source license is asserted by this README.
