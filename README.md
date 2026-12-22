# SolarShield AI 2.0

**Intelligent Solar Panel Efficiency Monitoring, Diagnostic Triage & Cleaning Verification System (EN06)**

SolarShield AI 2.0 is a full-stack AI + IoT web application built for a 6V, 1W mini solar panel prototype using an ESP32, INA219 voltage/current sensor, and LDR light intensity sensor.

> **Important Advisory Principle:** Low electrical output alone never physically confirms dust accumulation. SolarShield AI frames every output as possible causes and inspection recommendations, separates real hardware telemetry from synthetic simulations, and suppresses strong dust alerts whenever sensor data quality is low.

## Key Capabilities

1. **Core AI Power Baseline & Persistence Engine (`ai/predict.py`)**
   - Trained strictly on `clean_panel` calibration data using `light_intensity` alone (excluding voltage/current to prevent target leakage).
   - Server-side power recalculation (`actual_power = voltage * current`).
   - Low-light safety guard (`light_intensity < 120 ADC` or `expected_power < 0.035 W` → `INSUFFICIENT DATA`, excluded from alert persistence).
   - Panel-isolated 3-reading persistence rule (`>= 25%` reduction across 3 consecutive eligible readings → `INSPECTION RECOMMENDED`).

2. **Four Advanced AI Modules**
   - **AI Cleaning Impact Verification (`ai/cleaning_analyzer.py`)**: Before/after irradiance-normalized comparison that refuses to credit cleaning when sunlight shifted drastically.
   - **Shadow vs Dust / Obstruction Differentiation (`backend/diagnostics.py`)**: Explainable heuristic triage (`TEMPORARY LIGHT CHANGE`, `POSSIBLE SHADOW`, `POSSIBLE DUST / OBSTRUCTION`, `PERSISTENT PERFORMANCE DEVIATION`, `POSSIBLE SENSOR ISSUE`, `INCONCLUSIVE`).
   - **Solar Panel Performance Fingerprinting (`ai/fingerprint.py`, `backend/panel_manager.py`)**: Per-panel clean baseline curves across 5 irradiance bands + multi-panel ranking.
   - **AI Self-Confidence & Sensor Reliability Score (`ai/reliability.py`)**: Heuristic 0–100 Data Quality Score checking physical bounds, stuck sensors, jumps, and calibration coverage.

3. **Zero-CDN Dark Emerald Glassmorphism Dashboard**
   - 12 interactive pages including Dashboard Overview, Live Monitoring, AI Analytics, Panel Health, Alert Centre, Performance History, Dataset Management, Hardware Connection, Cleaning Verification, AI Diagnostics, Panel Fingerprinting, and AI Reliability.
   - Built-in HTML5 Canvas chart engine (`static/js/charts.js`) with tooltips, thresholds, and live prediction dot.

## Quick Start (Windows)

Double-click `run_solarshield.bat` or run:

```powershell
python app.py
```

Then open **http://127.0.0.1:5000** in Google Chrome.

## Hardware Target & Estimated BOM

- ESP32 DevKit + 6V/1W solar panel + INA219 (GPIO21 SDA, GPIO22 SCL) + LDR with 10kΩ divider (GPIO34 12-bit ADC) + 100Ω 1W load resistor.
- Estimated prototype BOM: ~₹950–₹1,000 (approximate component price estimates, not guaranteed).
- Hardware status reports `DISCONNECTED` unless real `mode="hardware"` telemetry arrives within the 15-second heartbeat window.

## Deployment Note

`Procfile` and `render.yaml` configure Gunicorn (`--workers 1 --threads 4`). Note that local SQLite is the default storage engine; on ephemeral free-tier cloud filesystems, SQLite state may reset across restarts unless persistent disk storage is attached.
