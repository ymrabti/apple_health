# Apple Health — Worker

This folder contains background worker scripts and utilities used by the Apple Health side-project to process health data, generate statistics, and produce activity summaries.

## Overview

The worker subsystem is a collection of Python scripts that perform scheduled or on-demand processing of health data files, parsing, aggregation, and export tasks. It is intended to run as a standalone service (shell/cron), as a container, or on an orchestration platform.

## Contents

- `worker.py` — primary worker entrypoint (orchestrates tasks).
- `parser.py` — helpers for parsing uploaded health data files.
- `daily.py` — schedule-oriented script for daily jobs.
- `daily_stats.py` — generates daily statistics for a single user or dataset.
- `daily_stats_all.py` — batch runner producing stats for all users/datasets.
- `activity_summaries/` — generated activity summary artifacts and output.
- `requirements.txt` — Python dependencies.
- `Dockerfile` — container image definition for running the worker.

## Requirements

- Python 3.8+ (3.10 recommended)
- `pip` available for installing dependencies

Install dependencies in a virtual environment:

```bash
python -m venv venv
# On Windows
venv\Scripts\activate
# On macOS / Linux
source venv/bin/activate
pip install -r requirements.txt
```

## Configuration

The worker expects to find data and configuration in the repository layout. Key folders:

- `../server/data/` — processed inputs and uploads used as input to the worker.
- `activity_summaries/` — local output for generated summaries.

Environment variables

The worker scripts may read configuration from environment variables or local config files. There is no single canonical `.env` provided here; define variables as needed for your deployment. Example placeholders:

```
WORKER_LOG_LEVEL=INFO
DATA_DIR=../server/data
OUTPUT_DIR=activity_summaries
```

Check individual scripts for additional required variables.

## Running Locally

Run the main worker process (example):

```bash
# from the `worker` directory
python worker.py
```

Run single job scripts:

```bash
python daily_stats.py --input ../server/data/processed --output activity_summaries
python daily_stats_all.py --inputs ../server/data/processed --output activity_summaries
python parser.py <path-to-health-file>
```

Command-line options vary by script; pass `-h` / `--help` to see usage.

## Docker

Build the worker image:

```bash
docker build -t apple-health-worker .
```

Run the worker container (example):

```bash
docker run --rm \
  -e WORKER_LOG_LEVEL=INFO \
  -v "$(pwd)/../server/data:/app/data" \
  -v "$(pwd)/activity_summaries:/app/activity_summaries" \
  apple-health-worker:latest \
  python worker.py
```

Adjust mounts and environment variables for your environment. In production, run via your orchestrator (Kubernetes, ECS, etc.) and provide appropriate volume mounts and secrets.

## Scheduling

For recurring execution, use cron, systemd timers, or a job scheduler. Example cron entry to run daily at 03:00:

```cron
0 3 * * * cd /path/to/repo/worker && /path/to/venv/bin/python worker.py >> /var/log/apple-health-worker.log 2>&1
```

## Output & Storage

Results are written to `activity_summaries/` by default (unless overridden). Processed data and intermediate uploads are expected to live under the server `data/` folder — ensure the worker has read access to inputs and write access to outputs.

## Logging & Monitoring

Scripts typically use Python logging. Configure log level via env `WORKER_LOG_LEVEL` or inside the script. For production, forward logs to your central logging system (Filebeat, CloudWatch, ELK, etc.).

Health checks and metrics

Add lightweight HTTP or metrics export (Prometheus) in `worker.py` if you need live health checks. Currently, scripts are CLI-oriented.

## Development

- Create a virtual environment and install `requirements.txt`.
- Iterate on scripts and run the specific entrypoint you are changing.

Testing

There are no formal unit tests included in this folder. For development, run scripts with test inputs and assert expected output files under `activity_summaries/`.

## Troubleshooting

- Permission errors: ensure correct ownership on `../server/data` and `activity_summaries`.
- Missing dependencies: run `pip install -r requirements.txt` in the correct Python environment.
- Long runtimes or memory spikes: consider batching inputs, increasing resources, or running `daily_stats_all.py` in smaller shards.

## Contributing

If you make improvements to the worker scripts, please:

1. Run the updated script locally with representative test data.
2. Document any new environment variables or configuration in this README.
3. Open a PR describing the change and intended runtime impact.

## Files of interest

- [worker.py](worker/worker.py) — worker entrypoint
- [parser.py](worker/parser.py) — parsing utilities
- [daily_stats.py](worker/daily_stats.py) — daily stat generator
- [daily_stats_all.py](worker/daily_stats_all.py) — batch stat generator
- [requirements.txt](worker/requirements.txt) — Python dependencies

## License & Author

See repository LICENSE for licensing. Maintainer: project repository owner.
