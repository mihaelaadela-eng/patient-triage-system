# Patient Triage System — Python & Healthcare AI

A Python-based triage tool that scans multiple patient records, automatically
flags clinical anomalies (fever, critically low haemoglobin) and generates a
structured summary report — so urgent cases are seen first.

Built as part of my transition from frontline nursing into Healthcare AI and
clinical data work.

## Why this project

As a nurse, reviewing observations and lab results and deciding *who needs
attention first* was my daily job. This project translates that clinical
reasoning into code: the same triage logic, applied automatically and
consistently across a whole patient list.

## Features

- Detects fever and critical haemoglobin levels automatically
- Prioritises urgent cases for immediate clinical attention
- Generates an automated clinical summary report
- Handles multiple patient records simultaneously

## How to run

```bash
git clone https://github.com/mihaelaadela-eng/patient-triage-system.git
cd patient-triage-system
python patient_triage_system.py
```

Requires Python 3.x — no external libraries needed.

## Example output

```text
=== PATIENT TRIAGE REPORT ===
[URGENT]  Patient 03 — Temp 38.9°C (fever), Hb 7.1 g/dL (critical) → immediate review
[URGENT]  Patient 07 — Hb 7.8 g/dL (critical) → immediate review
[ROUTINE] Patient 01 — all parameters within normal range
...
Summary: 12 patients screened | 2 urgent | 10 routine
```

## Tech stack

- Python — functions, lists, dictionaries, loops, conditional logic
- Clinical logic & structured reporting

## What I learned

- Turning clinical protocols (escalation thresholds) into explicit, testable rules
- Structuring readable reports for non-technical users
- How rule-based anomaly detection lays the groundwork for ML-based approaches

## Background

Built by a UK registered nurse (NMC 2015–2025, NHS & private sector — urology,
surgery) transitioning into Healthcare AI, data annotation and clinical data
roles. Part of a 5-project healthcare AI portfolio — see my
[GitHub profile](https://github.com/mihaelaadela-eng) for the rest.

## Status

Completed — May 2026 · Actively maintained
