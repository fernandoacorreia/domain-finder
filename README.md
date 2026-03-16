# domain-finder

Bulk domain availability checker using the GoDaddy API. Generates domain name combinations from word lists, checks availability in batches, and saves results to files. Resumable — can be stopped and restarted without losing progress.

## Requirements

- [uv](https://docs.astral.sh/uv/) (dependencies are managed inline, no virtualenv needed)
- A GoDaddy API key and secret ([get one here](https://developer.godaddy.com/keys))

## Setup

```sh
export GODADDY_API_KEY="your-key"
export GODADDY_API_SECRET="your-secret"
```

## Usage

```sh
./domain-finder \
  --terms terms.txt \
  --domains lists/domains.txt \
  --prefixes lists/prefixes.txt \
  --suffixes lists/suffixes.txt \
  --both lists/both.txt \
  --free results/free.txt \
  --taken results/taken.txt
```

| Flag | Required | Description |
|------|----------|-------------|
| `--terms` | yes | File of core words (one per line) |
| `--domains` | yes | File of TLDs (`.com`, `.io`, etc.) |
| `--prefixes` | no | File of words prepended to the term |
| `--suffixes` | no | File of words appended to the term |
| `--both` | no | File of words used as both prefix and suffix |
| `--free` | yes | Output file for available domains (appended to) |
| `--taken` | yes | Output file for taken domains (appended to) |

## How it works

The tool generates all combinations of `[prefix]term[suffix].tld` from the input lists, deduplicates them, then checks availability via the GoDaddy bulk API in batches of 499.

On startup it reads the `--free` and `--taken` output files and skips any domains already checked, so you can stop the script with Ctrl-C and restart it without rechecking domains.

## Included word lists

The `lists/` directory contains starter word lists:

- **`prefixes.txt`** — 64 prefix words (`cyber`, `meta`, `hyper`, `neo`, etc.)
- **`suffixes.txt`** — 76 suffix words (`lab`, `hub`, `zone`, `flow`, etc.)
- **`both.txt`** — 23 words usable as either (`tech`, `buzz`, `pulse`, etc.)
- **`domains.txt`** — 7 TLDs (`.com`, `.io`, `.app`, `.cloud`, `.ly`, `.online`, `.tech`)

You supply your own `--terms` file with the core words you want to build domains around.
