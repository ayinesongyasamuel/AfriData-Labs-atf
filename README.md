# EnviroPulse AI — Team AfriData Labs (ATF AI Challenge)

Centralised environmental monitoring, anomaly detection, and compliance reporting assistant designed for **Ghana Manganese Company Limited (GMC)**.

## Problem
Mining environmental monitoring data (air quality, noise, water quality, blast vibration, meteorology, waste, and compliance logs) arrives in fragmented formats (lab PDFs, logger CSVs, Excel sheets), making manual consolidation slow and delaying detection of regulatory exceedances.

## Solution Architecture
- **Ingestion & HITL:** Pandas normalizer + Gemini API structured extraction for unstructured lab PDFs, with a Human-in-the-Loop queue for missing or low-confidence values.
- **Deterministic Compliance Engine:** 100% pure Python rule checks against Ghana EPA standards (`GS 1236:2019`, `GS 1222:2018`, `GS 1212:2019`) and Minerals Commission limits (`L.I. 2177`)—no LLM math.
- **Anomaly Detection & Reporting Copilot:** Multivariate anomaly detection (`scikit-learn`) + RAG-grounded draft compliance reports with source record citations.

## Repository Contents (Proposal Stage)
- `enviropulse_architecture_and_thresholds.pdf` — System architecture & statutory threshold lookup
- `enviropulse_sample_draft_report.pdf` — Sample cited monthly compliance report output
- `gmc_synthetic_monitoring_sample.csv` — Synthetic validation dataset across core monitoring domains

## Team
**AfriData Labs** — Led by Samuel Akafari Ayinesongya
