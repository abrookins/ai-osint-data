# AI OSINT Scan Data

Automated AI industry structural analysis scan data.

## Usage

Dashboard fetches from: `https://raw.githubusercontent.com/abrookins/ai-osint-data/main/latest.json`

To update, run the scanner with `--publish`:

```bash
export GITHUB_TOKEN=ghp_your_token_here
python ai_osint_monitor.py --hours 48 --publish
```

The scanner will push scan JSON to this repo via the GitHub Contents API.

## Token Setup

1. Go to https://github.com/settings/tokens?type=beta
2. Create a fine-grained token
3. Grant **Contents: Read and write** for this repo
4. Export as `GITHUB_TOKEN`
