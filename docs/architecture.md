# BGAlytix — End-to-End System Architecture

This document presents a clean, easy-to-read view of the 6-layer engineering architecture for **BGAlytix: An AI-Powered Framework for BGA Rework Quality Screening and Diagnostics**.

---

## System Architecture Diagram

```mermaid
flowchart TD
    %% =========================================================================
    %% LAYER 1: BOARD UNDER TEST (DUT)
    %% =========================================================================
    subgraph L1["Layer 1: Board Under Test (DUT) & Physical Signals"]
        direction LR
        L1_PCB["Post-Rework Motherboard PCB<br/>Hidden BGA Joints: CPU, GPU, RAM, PMICs"]
        L1_SIG["5 Monitored Signals<br/>1. Voltage Rails: V_CPU, V_RAM, 3.3V, 5V, V_SYS<br/>2. 19V Current Draw  |  3. Cold Resistance (Ohms)<br/>4. Thermals (CPU, VRM, RAM)  |  5. Boot & POST"]
        L1_PCB -->|"Physical Probing"| L1_SIG
    end

    %% =========================================================================
    %% LAYER 2: HARDWARE PROTECTION & EDGE DAQ (ESP32)
    %% =========================================================================
    subgraph L2["Layer 2: Hardware Protection & Edge DAQ (ESP32 Firmware)"]
        direction LR
        L2_PROT["Safety & Isolation<br/>Voltage Dividers, Clamp Diodes (below 3.3V),<br/>Optocouplers, Current-Limited Bench Supply"]
        L2_SENS["Sensor Modules<br/>INA219 / INA226 Current Monitors,<br/>Isolated Voltage Probes, NTC / DS18B20"]
        L2_ESP["ESP32 Microcontroller<br/>Multi-Channel ADC, Calibration Filter,<br/>JSON Telemetry Serializer"]
        L2_PROT -->|"Clamped Signals"| L2_SENS -->|"ADC / I2C / 1-Wire"| L2_ESP
    end

    %% =========================================================================
    %% LAYER 3: COMMUNICATION & TRANSPORT
    %% =========================================================================
    subgraph L3["Layer 3: Communication & Transport"]
        direction LR
        L3_BLE["Bluetooth Low Energy (BLE)<br/>Low-Latency Local Bench Stream"]
        L3_WIFI["Wi-Fi (HTTPS / WebSocket)<br/>Backend API Stream"]
    end

    %% =========================================================================
    %% LAYER 4: BACKEND API & DATABASE (FASTAPI + SUPABASE)
    %% =========================================================================
    subgraph L4["Layer 4: Backend API & Persistence (FastAPI + Supabase)"]
        direction LR
        L4_API["Python 3.10+ / FastAPI<br/>REST & WebSocket Gateway, Pydantic Validator,<br/>Pipeline Dispatcher & PDF Generator"]
        L4_DB["Supabase PostgreSQL<br/>boards | measurements | predictions (JSONB) | repair_records"]
        L4_API <-->|"Store & Query (SQL)"| L4_DB
    end

    %% =========================================================================
    %% LAYER 5: INTELLIGENCE & EXPLAINABLE AI (ML + SHAP)
    %% =========================================================================
    subgraph L5["Layer 5: Intelligence & Explainable AI (Scikit-learn + SHAP)"]
        direction LR
        L5_PREP["Preprocessing<br/>Feature Extraction &<br/>Baseline Normalization"]
        L5_S1["Stage 1: Anomaly Detection<br/>Unsupervised Baseline<br/>(Zero-Label Ready)"]
        L5_S2["Stage 2: Risk Classifier<br/>Random Forest & XGBoost<br/>(P_success & LOW/MED/HIGH)"]
        L5_SHAP["SHAP TreeExplainer<br/>Glass-Box Risk Reasons<br/>(e.g. +42% Current Spike)"]
        L5_PREP --> L5_S1 --> L5_S2 --> L5_SHAP
    end

    %% =========================================================================
    %% LAYER 6: SMARTPHONE-FIRST APP (REACT NATIVE / EXPO)
    %% =========================================================================
    subgraph L6["Layer 6: Smartphone-First App (React Native / Expo)"]
        direction LR
        L6_TWIN["2D Mobile Digital Twin<br/>CPU, RAM, GPU, VRM Zones<br/>(Green / Yellow / Red)"]
        L6_CAM["QR / Serial Scanner<br/>Links Board to Repair History"]
        L6_XAI["XAI & Voice Alerts<br/>SHAP Breakdown + Hands-Free<br/>TTS Critical Warnings"]
        L6_PDF["PDF Report Exporter<br/>Shareable Screening<br/>Certificate"]
        L6_TWIN --> L6_XAI --> L6_PDF
    end

    %% =========================================================================
    %% CLEAN INTER-LAYER DATA FLOWS
    %% =========================================================================
    L1_SIG -->|"Isolated Test Leads"| L2_PROT
    L2_ESP -->|"BLE (JSON)"| L3_BLE
    L2_ESP -->|"Wi-Fi (JSON)"| L3_WIFI

    L3_BLE -->|"Live Bench Telemetry"| L6_TWIN
    L3_WIFI -->|"HTTPS / WSS"| L4_API

    L4_API -->|"Validated Telemetry"| L5_PREP
    L5_SHAP -->|"Risk Score & SHAP JSON"| L4_API

    L6_CAM <-->|"Board Lookup (REST)"| L4_API
    L4_API -->|"Risk, SHAP & PDF Payload"| L6_TWIN

    %% =========================================================================
    %% LAYER COLOR STYLING
    %% =========================================================================
    classDef l1Style fill:#FFF3E0,stroke:#E65100,stroke-width:1.5px,color:#3E2723
    classDef l2Style fill:#E3F2FD,stroke:#1565C0,stroke-width:1.5px,color:#0D47A1
    classDef l3Style fill:#E0F7FA,stroke:#00838F,stroke-width:1.5px,color:#004D40
    classDef l4Style fill:#E8F5E9,stroke:#2E7D32,stroke-width:1.5px,color:#1B5E20
    classDef l5Style fill:#F3E5F5,stroke:#6A1B9A,stroke-width:1.5px,color:#4A148C
    classDef l6Style fill:#FCE4EC,stroke:#AD1457,stroke-width:1.5px,color:#880E4F

    class L1_PCB,L1_SIG l1Style
    class L2_PROT,L2_SENS,L2_ESP l2Style
    class L3_BLE,L3_WIFI l3Style
    class L4_API,L4_DB l4Style
    class L5_PREP,L5_S1,L5_S2,L5_SHAP l5Style
    class L6_TWIN,L6_CAM,L6_XAI,L6_PDF l6Style

    style L1 fill:#FFF8E1,stroke:#E65100,stroke-width:2px,color:#BF360C
    style L2 fill:#EBF5FB,stroke:#1565C0,stroke-width:2px,color:#0D47A1
    style L3 fill:#E0F2F1,stroke:#00838F,stroke-width:2px,color:#006064
    style L4 fill:#F1F8E9,stroke:#2E7D32,stroke-width:2px,color:#1B5E20
    style L5 fill:#F8EAF6,stroke:#6A1B9A,stroke-width:2px,color:#4A148C
    style L6 fill:#FFF0F5,stroke:#AD1457,stroke-width:2px,color:#880E4F
```

---

## Quick Reading Guide

1. **DUT -> Hardware Protection -> ESP32 (Layers 1 -> 2):** Signals from the motherboard (`V_CPU`, `V_RAM`, `3.3V`, `5V`, `V_SYS`, `19V` current, cold resistance, thermals, and boot/POST state) are isolated and clamped safely below `3.3V`, measured by `INA219/226`, voltage probes, and thermistors, and packaged into JSON by the `ESP32`.
2. **Two Wireless Paths (Layer 3):**
   - **BLE:** Streams low-latency telemetry straight to the phone's **2D Digital Twin**.
   - **Wi-Fi:** Sends telemetry to the **FastAPI** backend for storage and AI analysis.
3. **Storage & Two-Stage AI (Layers 4 <-> 5):** `FastAPI` validates telemetry with `Pydantic`, saves it in `Supabase PostgreSQL`, runs **Stage 1** (unsupervised anomaly detection) + **Stage 2** (`Random Forest` / `XGBoost`), and computes **SHAP** risk explanations.
4. **Mobile Screening & PDF Report (Layer 6):** The `React Native / Expo` app scans the board QR/serial ID, highlights `Green` / `Yellow` / `Red` board zones, shows SHAP root-cause factors, speaks hands-free voice alerts, and exports a PDF diagnostic certificate.
