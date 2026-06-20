# IOC Reputation Checker

Single-file front-end demo for batch IOC parsing, classification, scoring, and simulated reputation lookup.

## Overview

This repository contains a lightweight browser-based demo for working with indicators of compromise (IOCs). The current implementation is intentionally compact and portable: the app lives in a single HTML file and simulates the behavior of a reputation-checking workflow without requiring a backend.

## What the app does

- accepts uploaded IOC lists
- parses common IOC formats
- simulates lookups across multiple threat-intelligence sources
- calculates a weighted risk score
- exports results in report-friendly formats

## Current implementation

Repository contents:

```text
IOC-Reputation-Checker/
├── README.md
└── ioc2.html
```

The application is currently distributed as a single self-contained HTML file.

## Supported IOC types

The UI is designed to handle:
- MD5 hashes
- SHA1 hashes
- SHA256 hashes
- IPv4 addresses
- domains

## Simulated data sources

The current demo simulates reputation and enrichment behavior inspired by:
- VirusTotal
- AbuseIPDB
- AlienVault OTX
- ThreatFox

These integrations are not live in the current HTML-only version.

## Key features

- batch IOC upload from text or CSV-like inputs
- basic IOC type detection
- simulated multi-source enrichment
- composite risk scoring
- export-style reporting behavior

## How to run

No build step is required.

### Option 1

Open `ioc2.html` directly in a browser.

### Option 2

Serve it with any static file server if you prefer a local HTTP workflow.

Example:

```bash
python3 -m http.server 8080
```

Then open:

```text
http://localhost:8080/ioc2.html
```

## How to use

1. Prepare a text file with one IOC per line.
2. Open the app in the browser.
3. Upload the IOC list.
4. Start analysis.
5. Review the simulated results and exported output.

## What this repo is good for

This repository is useful as:
- a quick front-end demo
- a UI prototype for IOC scoring workflows
- a lightweight teaching or interview artifact
- a starting point before wiring in real APIs

## Limitations

- no real external API calls in the current demo mode
- no backend
- no persistence
- results are simulation-oriented, not production threat intelligence

## Notes

- This documentation pass does not change functionality.
- The README intentionally describes the repo as the compact single-file demo it is today.
