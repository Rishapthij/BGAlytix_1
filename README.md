# BGAlytix

**An AI-Powered Framework for BGA Rework Quality Screening and Diagnostics**

> **Core Thesis:** *"We cannot directly see hidden BGA solder connections beneath an opaque chip package, so BGAlytix interprets what the motherboard's electrical, thermal, and functional behaviour reveals."*

---

## Table of Contents

- [1. Project Overview & Scope](#1-project-overview--scope)
- [2. Problem Statement & Motivation](#2-problem-statement--motivation)
- [3. End-to-End System Architecture](#3-end-to-end-system-architecture)
- [4. Core System Features & Modules](#4-core-system-features--modules)
  - [4.1 ESP32-Based Data Acquisition (DAQ) & Hardware Safety](#41-esp32-based-data-acquisition-daq--hardware-safety)
  - [4.2 AI-Powered Behavioural Analysis](#42-ai-powered-behavioural-analysis)
  - [4.3 Explainable AI (SHAP Glass-Box Diagnostics)](#43-explainable-ai-shap-glass-box-diagnostics)
  - [4.4 Mobile Digital Twin (React Native / Expo)](#44-mobile-digital-twin-react-native--expo)
  - [4.5 Camera-Based Board Identification](#45-camera-based-board-identification)
  - [4.6 Hands-Free Voice Alerts & PDF Diagnostic Reports](#46-hands-free-voice-alerts--pdf-diagnostic-reports)
- [5. Complete Technology Stack](#5-complete-technology-stack)
- [6. Database Schema (Supabase / PostgreSQL)](#6-database-schema-supabase--postgresql)
- [7. Sample Diagnostic Outcomes](#7-sample-diagnostic-outcomes)
- [8. Target Users & Real-World Impact](#8-target-users--real-world-impact)

---

## 1. Project Overview & Scope

**BGAlytix** is a low-cost, AI-assisted diagnostic screening platform built for electronics repair shops, mobile and laptop service centres, and educational hardware laboratories. By combining safe microcontroller-based electrical/thermal telemetry with explainable machine learning and a smartphone-first 2D Digital Twin, BGAlytix helps technicians evaluate post-rework motherboard health before blind power-on testing or customer delivery.

> [!IMPORTANT]
> **System Scope & Boundary:** BGAlytix is designed as a **preliminary diagnostic screening and decision-support tool**. It is **not** a replacement for industrial X-ray inspection or definitive board-level physical verification methods.

---

## 2. Problem Statement & Motivation

### The Blind Spot
Ball Grid Array (BGA) components—including **CPUs, GPUs, RAM, and Power Management ICs (PMICs)**—connect to Printed Circuit Boards (PCBs) via microscopic solder balls concealed entirely beneath the silicon package.

### Post-Rework Failure Modes
During BGA rework or reballing (removing a component, cleaning pads, applying new solder spheres, and reflowing), hidden defects frequently occur without leaving visible external marks:
- **Solder bridges** causing rail-to-ground or pin-to-pin short circuits
- **Open connections** from non-wetting or warped pads
- **Cold / weak solder joints** introducing high contact resistance and localized heating
- **Thermal pad displacement** leading to poor heat dissipation

### Limitations of Current Alternatives

| Alternative | Strengths | Limitations |
| :--- | :--- | :--- |
| **Industrial X-Ray Inspection** | Direct physical imaging of hidden solder joints | Prohibitive equipment cost for independent repair labs and college hardware facilities |
| **Manual Probing & Blind Boot Testing** | Low upfront tool cost | Relies on uncalibrated thermal checks, slow multimeter probing, and repeated power-on attempts—increasing turnaround time, repair costs, and risk of catastrophic board damage |

---

## 3. End-to-End System Architecture

BGAlytix streams isolated electrical, thermal, and startup telemetry from the Board Under Test (DUT) to an explainable AI backend and renders real-time diagnostics on a mobile Digital Twin.

> See the full 6-layer engineering architecture diagram and data flow legend in [docs/architecture.md](docs/architecture.md).

```mermaid
flowchart LR
    DUT["Board Under Test (DUT)<br/>& Signal Conditioning"] -->|"Isolated Sensing Probes"| DAQ["Edge DAQ Layer<br/>(ESP32 Firmware)"]
    DAQ -->|"BLE / Wi-Fi<br/>(USB Fallback)"| API["Backend & Persistence<br/>(FastAPI + Pydantic)"]
    API -->|"Store Raw Telemetry"| DB["Supabase<br/>(PostgreSQL)"]
    API -->|"Trigger Inference"| ML["Intelligence & XAI Engine<br/>(Scikit-learn / RF / XGBoost + SHAP)"]
    ML -->|"Risk Score & SHAP Attributions"| DB
    API -->|"Live Status & Explanations"| APP["Smartphone-First Client<br/>(React Native / Expo)"]
    DAQ -.->|"Low-Latency Live Stream"| APP
```

### Data Pipeline Stages

1. **Board Under Test (DUT) & Signal Conditioning:** Post-rework motherboard connected to isolated, clamped sensing probes.
2. **Edge DAQ Layer (ESP32 Firmware):** Safely samples electrical and thermal sensors and formats telemetry into structured JSON packets.
3. **Wireless / Wired Transport:** Streams live telemetry via **Bluetooth Low Energy (BLE)** or **Wi-Fi** (with **USB** fallback) to the backend and mobile client.
4. **Backend & Persistence Layer (FastAPI + Supabase PostgreSQL):** Validates incoming telemetry via **Pydantic**, stores raw measurements, and triggers the AI inference pipeline.
5. **Intelligence & Explainability Engine (ML + SHAP):** Evaluates deviations against healthy baselines using anomaly detection and supervised classifiers (**Random Forest** / **XGBoost**), generating **SHAP** feature attributions.
6. **Smartphone-First Interface (React Native / Expo):** Renders a live 2D spatial Digital Twin, delivers voice alerts, scans board QR/serial IDs, and exports PDF diagnostic certificates.

---

## 4. Core System Features & Modules

### 4.1 ESP32-Based Data Acquisition (DAQ) & Hardware Safety

#### Monitored Signals

| Signal Category | Sensor / Measurement Point | Diagnostic Purpose |
| :--- | :--- | :--- |
| **Voltage Rails** | `V_CPU`, `V_RAM`, `3.3V`, `5.0V`, `V_SYS` | Detects voltage droop, rail instability, VRM regulation faults, or partial shorts |
| **Current Draw** | Main Input Rail (`INA219` / `INA226`) | Identifies abnormal power consumption spikes ($P = V \times I$) indicative of micro-shorts |
| **Cold Resistance** | Rail-to-Ground ($\Omega$) | Pre-power safety check to spot dead shorts before applying voltage |
| **Temperatures** | `NTC Thermistors` / `DS18B20` (CPU Die, VRM MOSFETs, Memory) | Highlights localized overheating from high-resistance cold joints or poor thermal pad contact |
| **Boot / Initialization** | Startup state & power-rail sequencing | Tracks startup stability and power-rail sequencing milestones |

#### Hardware Protection Protocols
To protect both the motherboard and the DAQ hardware during probing:
- **Precision voltage dividers** for safe rail scaling
- **Optocouplers** for electrical isolation
- **Active input protection diodes** restricting ESP32 ADC inputs safely below `3.3 V`
- **Common grounding** reference across test fixtures
- **Current-limited bench power supplies** to prevent catastrophic rail burnouts during initial screening

---

### 4.2 AI-Powered Behavioural Analysis

BGAlytix uses a two-stage machine learning pipeline designed to be useful from day one while improving as verified repair history grows:

```mermaid
flowchart TD
    T["Validated Telemetry Packet"] --> S1["Stage 1: Baseline Anomaly Detection<br/>(Scikit-learn Unsupervised Model)"]
    S1 -->|"Works Immediately Without<br/>Large Labelled Failure Datasets"| D{"Deviation From<br/>Healthy Profile?"}
    D --> S2["Stage 2: Supervised Risk Classification<br/>(Random Forest & XGBoost)"]
    S2 --> OUT["Outputs: Rework Success Probability P_success in 0..1<br/>& Risk Level: LOW / MEDIUM / HIGH"]
    OUT --> XAI["SHAP Glass-Box Explanation"]
```

- **Stage 1 — Baseline Anomaly Detection:** Uses unsupervised anomaly detection (**Scikit-learn**) against healthy reference board profiles so screening works immediately without requiring massive labelled failure datasets.
- **Stage 2 — Supervised Risk Classification:** When verified labelled repair outcomes are available, trains supervised classifiers (**Random Forest** and **XGBoost**) to output a **Rework Success Probability** ($P_{\text{success}} \in [0, 1]$) and a categorical **Risk Level** (`LOW`, `MEDIUM`, `HIGH`).

---

### 4.3 Explainable AI (SHAP Glass-Box Diagnostics)

Instead of presenting an opaque risk score, BGAlytix integrates **SHAP (SHapley Additive exPlanations)** to quantify the exact signal deviations driving every prediction:

- `+42% risk`: Main rail current draw at `1.6A` exceeds `0.8A` baseline
- `+31% risk`: `V_CPU` rail voltage fluctuating at `0.72V`

This gives technicians concrete, root-cause guidance on *where* and *why* a board is failing screening.

---

### 4.4 Mobile Digital Twin (React Native / Expo)

BGAlytix maps live telemetry onto an interactive **2D spatial motherboard layout** on the technician's smartphone, with configurable **CPU**, **RAM**, **GPU**, and **VRM** zones and color-coded health indicators:

| Zone Status | Indicator | Condition |
| :--- | :--- | :--- |
| **Normal** | Green | Measurements within expected standard deviation thresholds |
| **Warning** | Yellow | Minor parameter drift detected (e.g., mild thermal elevation or voltage wobble) |
| **Critical** | Red | Severe anomaly detected (e.g., over-current spike, short circuit, or initialization stall) |

---

### 4.5 Camera-Based Board Identification

Technicians use the smartphone camera to scan motherboard **QR codes or serial labels**, automatically linking each screening session to historical repair records and maintaining traceable board-level diagnostic logs.

---

### 4.6 Hands-Free Voice Alerts & PDF Diagnostic Reports

- **Hands-Free Voice Alerts:** Speaks real-time audio alerts whenever critical rail or thermal anomalies occur, keeping the technician informed while their hands are occupied with probes or rework tools.
- **Shareable PDF Diagnostic Reports:** Exports structured PDF Technician Reports containing:
  - Board metadata & repair identifier
  - Electrical and thermal stability metrics
  - 2D Digital Twin zone status
  - SHAP risk factor breakdown
  - Actionable follow-up recommendations

---

## 5. Complete Technology Stack

| Layer | Technologies |
| :--- | :--- |
| **Hardware & Sensors** | ESP32 Microcontroller, Voltage Dividers, Optocouplers, INA219 / INA226 Current Sensors, NTC Thermistors / DS18B20 Temperature Sensors |
| **Communication** | Bluetooth Low Energy (BLE), Wi-Fi, USB Fallback |
| **Mobile Application** | React Native / Expo (2D Digital Twin UI, Camera QR/Serial Scanner, Voice Alerts, PDF Export) |
| **Backend API** | Python 3.10+, FastAPI, Pydantic |
| **Database** | Supabase (PostgreSQL) |
| **Machine Learning & XAI** | Scikit-learn, Random Forest, XGBoost, SHAP |

---

## 6. Database Schema (Supabase / PostgreSQL)

```mermaid
erDiagram
    BOARDS ||--o{ MEASUREMENTS : "has"
    BOARDS ||--o{ PREDICTIONS : "receives"
    BOARDS ||--o{ REPAIR_RECORDS : "tracks"

    BOARDS {
        uuid board_id PK
        text manufacturer
        text model
        text component_tested
        timestamptz created_at
    }

    MEASUREMENTS {
        uuid measurement_id PK
        uuid board_id FK
        float cpu_voltage
        float ram_voltage
        float rail_3v3
        float current_amp
        float resistance_ohm
        float cpu_temp
        float vrm_temp
        text boot_stage
        timestamptz timestamp
    }

    PREDICTIONS {
        uuid prediction_id PK
        uuid board_id FK
        float confidence_score
        text risk_level
        jsonb shap_explanation
        timestamptz timestamp
    }

    REPAIR_RECORDS {
        uuid repair_id PK
        uuid board_id FK
        text repair_type
        text technician_result
        text final_outcome
        text notes
        timestamptz timestamp
    }
```

### Table Definitions

1. **`boards`**
   - `board_id` (PK), `manufacturer`, `model`, `component_tested`, `created_at`
2. **`measurements`**
   - `measurement_id` (PK), `board_id` (FK), `cpu_voltage`, `ram_voltage`, `rail_3v3`, `current_amp`, `resistance_ohm`, `cpu_temp`, `vrm_temp`, `boot_stage`, `timestamp`
3. **`predictions`**
   - `prediction_id` (PK), `board_id` (FK), `confidence_score`, `risk_level`, `shap_explanation` (`JSONB`), `timestamp`
4. **`repair_records`**
   - `repair_id` (PK), `board_id` (FK), `repair_type` (`Reball` / `Reflow`), `technician_result`, `final_outcome` (`Successful` / `Unsuccessful`), `notes`, `timestamp`

---

## 7. Sample Diagnostic Outcomes

### Case A — Verified Match (`LOW` Risk | 93% Confidence)
- **Electrical Stability:** `95%`
- **Thermal Stability:** `91%`
- **Boot Sequence:** Passed
- **Digital Twin Zones:** CPU, VRM, RAM, and GPU zones **Green**
- **Recommendation:** Proceed with stress testing and final reassembly.

### Case B — Attention Required (`HIGH` Risk | 29% Confidence)
- **Electrical Stability:** `52%`
- **Thermal Stability:** `48%`
- **Boot Sequence:** Halted at CPU initialization
- **SHAP Key Risk Factors:** Main rail current spike (`1.6A`) and `V_CPU` voltage droop (`0.72V`)
- **Recommendation:** **Do NOT deliver board**; reinspect BGA reflow alignment and test VRM circuitry.

---

## 8. Target Users & Real-World Impact

### Target Users
- Independent electronics repair shops
- Laptop and mobile service centres
- Motherboard repair technicians
- Educational hardware laboratories

### Real-World Impact
- **Accessible Quality Screening:** Democratizes preliminary BGA rework diagnostics with affordable hardware and a mobile-first workflow.
- **Faster Turnaround & Safer Testing:** Reduces manual probing time and prevents repeat rework or catastrophic blind-boot damage.
- **Customer Transparency:** Provides documented PDF diagnostic certificates backed by measurable electrical/thermal telemetry and explainable AI insights.
- **E-Waste Reduction:** Increases successful board recovery rates, keeping repairable electronics in service longer.
