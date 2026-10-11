# BXL-Hamilton 2026 — HIDS Project

**Team:** Derya, Lakshmi and Mohammed

A Host Intrusion Detection System (HIDS) written in Bash. It watches a single
Linux host from the inside, learns what "normal" looks like, and alerts on
anything suspicious.

## Highlights
- Five detection modules (health, users, process/network, file integrity, alerting)
- **Correlation engine** — connects separate findings into a single attack-chain alert
- **Self-integrity check** — detects tampering with the tool's own code
- **Tamper-evident log** — a hash chain makes log deletion detectable
- **Coverage scorecard** — measures the detection rate ("detected X of Y")
- **Email alerts**, automatic 10-minute scanning, and a **Kibana dashboard**

## MITRE ATT&CK integration
Every finding is mapped to a MITRE ATT&CK technique. We integrated the
**official MITRE ATT&CK library** (`data/mitre.json`, downloaded from MITRE's
published data), so each alert is automatically enriched with the official
technique name — shown in the terminal, the JSON logs, and the Kibana dashboard.
For example, a new user account is tagged `[T1136: Create Account]`.

## Where the project lives
All the code and documentation is in the [`sentinel-hids/`](./sentinel-hids) folder.
Start with [`sentinel-hids/README.md`](./sentinel-hids/README.md) for full details,
and see `EMAIL_SETUP.md` and `ELASTIC_SETUP.md` for setup.
