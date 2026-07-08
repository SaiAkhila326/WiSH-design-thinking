# WiSH — Smart Water Quality Monitoring and Distribution System 

This is a design-thinking project as a part of **WiSH by TI** proposing a low-cost, solar-powered IoT system for monitoring water quality and distribution across rural Indian villages.

This repository documents the design-thinking process — from problem framing through prototype — used to arrive at the WiSH solution.

## 📌 The Problem

Rural water infrastructure in India faces four core constraints that any viable monitoring solution must respect:

| Constraint | Why it matters |
|---|---|
| **Low cost** | A complete monitoring node must cost under ₹10,000 to be viable for village-scale deployment on limited government budgets. |
| **Solar powered** | Grid electricity can't be assumed at pipeline nodes; rural India gets 6–9 hours of peak solar irradiance daily, so solar + battery buffer is the only sustainable architecture. |
| **Connectivity resilient** | 4G isn't universal in rural areas. The system must store data locally, sync when connectivity is available, and fall back to SMS for critical alerts. |
| **Maintainable by non-engineers** | Any component that needs a trained engineer to clean, calibrate, or replace will be abandoned. Self-diagnosing hardware and simple, laminated maintenance guides are required. |

## 💡 Solution Overview

WiSH follows an end-to-end pipeline:

```
SENSE → PROCESS → COMMUNICATE → ANALYZE/PREDICT → LOCALIZE → ALERT
```

Sensor nodes continuously monitor pipeline water quality and flow, gateway processes readings; they communicate over LoRa/4G (with SMS fallback). Cloud analyzes trends to detect anomalies, localizes faults along the pipeline, and alerts the right stakeholder at the right time.

See [`Flow_diagram.drawio.png`](./Flow_diagram.drawio.png) for the full system architecture.

## 🎯 Design Thinking Process

### Empathize & Define
We identified four key personas along the water supply chain, each with distinct pain points:

- **End User / Water Carrier** — primary water collector for the household (typically women and girls), walks 30–45 minutes daily with no way to verify water safety. → *Needs a binary safe/unsafe signal at the point of collection.*
- **Local Decision Maker** — Panchayat member accountable for the village pipeline, but has no visibility into whether it's working. → *Needs remote monitoring via WhatsApp or a basic 2G-friendly web dashboard, with named, location-tagged alerts.*
- **Grassroots Field Monitor** — trained community volunteers (Jal Bahini equivalent) who currently rely on paper forms and visual inspection and can't detect contamination. → *Needs a rugged, low-maintenance remote sensor unit with SMS alerts for calibration/cleaning.*
- **Government/NGO Authority** — block/district-level water officers overseeing dozens of villages, who only get data from infrequent manual site visits. → *Needs a regional dashboard with escalation alerts and exportable reports.*

### Ideate & Expand on Features

**Intelligence & Alerting Logic**
- Weekly cloud aggregation drives seasonal trend analysis; updated thresholds are pushed to the gateway.
- Contamination escalation path: SMS to Panchayat (30-min acknowledgment window) → escalates to Mandal → escalates to District if unacknowledged.
- **Smart Sampling Chamber**: an MCU-triggered solenoid pulls fresh water into a chamber per cycle, measures pH/ORP/turbidity, transmits over LoRa, then flushes — preventing biofouling from direct sensor immersion. Enclosures are weatherproof for physical security.

**Network & Fault Management**
- Flow and pressure sensors monitor the pipeline continuously.
- Faults are localized via pressure differential across nodes (P1/P2/P3), distinguishing normal operation from diagnosable faults and upstream failures.
- The gateway monitors node heartbeat; a timeout of an hour or two triggers an SMS to maintenance.

**Hardware Selection**

| Component | Model | Cost (₹) |
|---|---|---|
| pH sensor | SEN0161 | 2,748 |
| Turbidity sensor | SEN0189 | 936 |
| TDS sensor | Daruifuno RS485 TDS Sensor | 1,500 |
| ORP sensor | BNC ORP Electrode | 3,950 |
| Flow sensor | DN15 Hall-Effect | 500 |
| Pressure sensor | G1/4 0–1.2 MPa | 1,078 |
| MCU | STM32WLE5JC | 800 |
| Storage | 16GB SD card | 500 |
| Connectivity | A7670C (4G module) | 800 |

### Test Metrics with Users

| Test Item | What's Tested | How It's Tested |
|---|---|---|
| Dashboard Usability | Ease of use and UI preferences | Feedback on language options (Kannada/Telugu/Hindi, etc.), readability, alerts, and desired UI features |
| RGB LED | Whether 3 RGB alert nodes give sufficient village-wide visibility | Field-testing feedback to evaluate visibility/accessibility and determine if more nodes are needed |
| Alert Accuracy | Whether alerts correctly reflect actual water supply conditions | Validated against villager feedback on water quality and availability |

## 🧪 Prototype

We have build a prototype just by including the TDS sensor just for the demo purpose. A dashboard is also built, which can be deployed later.

## ✅ Success Criteria

| Criterion | Target |
|---|---|
| **Water Quality Detection Accuracy** | ≥ 95% alert detection success rate for abnormal water quality conditions |
| **Equitable Water Distribution** | P1-to-P3 pressure difference must not exceed 0.5 bar, so no household gets less water due to leaks or pump underperformance |
| **Ease of Use** | Water status communicated via RGB LED at the tap stand and a simple dashboard, usable by both villagers and officials without training |

## 🌍 Impact Snapshot

At an estimated deployment cost of **~₹10,000 per village**, WiSH offers a cost-effective, scalable alternative that can:

1. **Provide affordable, real-time water monitoring** for every JJM village
2. **Detect contamination within minutes**, not days
3. **Ensure equitable water distribution** across households
4. **Enable data-driven water management** through a nationwide digital monitoring network

## 📁 Repository Contents

| File | Description |
|---|---|
| `WiSH GROUP-1_presentation.pdf` | Full design-thinking presentation deck covering problem framing, personas, solution architecture, hardware selection, testing plan, and impact |
| `Flow_diagram.drawio.png` | System architecture / data flow diagram |
