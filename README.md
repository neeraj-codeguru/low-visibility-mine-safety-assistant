# Low-Visibility Mine Vehicle Safety Assistant

A perception-driven obstacle detection and graded collision warning system designed to help heavy haul vehicles operate safely in fog and dust conditions in open-cast iron ore mines.

**Course:** CSE276 – Artificial Intelligence Foundations (CA-1 Project)  
**Section:** K3P25LH  
**Institution:** Lovely Professional University  
**Faculty Guide:** Piyush Sharma  

**Authors:**
- **Shaik Neeraj** (Reg. No. 12513358 | Roll No. 11)
- **Gabu Manas Sri Charan** (Reg. No. 12501491 | Roll No. 67)

---

## Overview
In open-cast iron ore mines, winter fog, monsoon mist, and airborne iron-ore dust frequently reduce visibility below 50 meters, leaving haul truck operators insufficient time to react to light vehicles or ground personnel. This project combines physics-based visibility restoration with real-time object detection and a graded collision warning engine.

### Pipeline Architecture (15 FPS Edge Target)
1. **Visibility Estimator:** Estimates atmospheric haze density (beta) from forward camera contrast attenuation.
2. **Adaptive Restoration:** Applies Dark Channel Prior (DCP) dehazing + luminance-channel CLAHE.
3. **Object Detection:** Runs lightweight `YOLOv8n` to detect haul trucks, light vehicles, and ground personnel.
4. **Temporal Filtering:** Uses 3-of-5 frame persistence gating to suppress transient dust backscatter false positives.
5. **Graded Warning & HMI:** Computes longitudinal distance and Time-to-Collision (TTC) to trigger tiered alerts (`Advisory`, `Caution`, `Critical`) on an in-cabin Operator Display.

---

## Graded Collision Warning Rule

| Alert Tier | Vehicles Trigger | Personnel Trigger (+15% Buffer) | Persistence Gate | Operator HMI Action |
| :--- | :--- | :--- | :--- | :--- |
| **Tier 1: ADVISORY (Amber)** | 35m < d <= 60m OR 4.5s < TTC <= 7.0s | 40m < d <= 65m OR 5.0s < TTC <= 7.5s | 3 of 5 frames | Amber proximity arc + soft chime |
| **Tier 2: CAUTION (Orange)** | 18m < d <= 35m OR 2.5s < TTC <= 4.5s | 22m < d <= 40m OR 3.0s < TTC <= 5.0s | 3 of 5 frames | Flashing orange banner + advise speed <15 km/h |
| **Tier 3: CRITICAL (Red)** | d <= 18m OR TTC <= 2.5s | d <= 22m OR TTC <= 3.0s | 2 of 3 frames (fast-path) | Red strobe + continuous alarm + BRAKE NOW cue |

---

## Benchmark Summary (30 km/h Haul Speed)

| Visibility Band | Baseline mAP@0.5 | Proposed mAP@0.5 | Baseline Lead Time | Proposed Lead Time | Baseline FA/hr | Proposed FA/hr |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Clear (>200m) | 0.938 | **0.967** | 7.52 s | **7.77 s** | 5.5 | **1.1** |
| Light Fog (100–200m) | 0.685 | **0.962** | 6.12 s | **7.57 s** | 16.6 | **3.0** |
| Moderate Fog (50–100m) | 0.224 | **0.709** | 2.96 s | **6.23 s** | 27.0 | **4.9** |
| Heavy Fog (<50m) | 0.021 | **0.279** | 1.86 s | **3.37 s** | 34.6 | **6.3** |

---

## How to Run the Project

### 1. Live AI Model Demo (Gradio + YOLOv8n)

    pip install -r requirements.txt
    python app.py

### 2. In-Cabin Operator Display (HMI)
Open `mine_safety_hmi.html` directly in any modern web browser to test the dark-mode proximity radar, fog density slider, speed controls, and graded audio-visual alerts.

---

## Repository Structure
- `app.py` — Live YOLOv8n + DCP/CLAHE Gradio demo
- `requirements.txt` — Python dependencies
- `mine_safety_hmi.html` — Interactive in-cabin Operator Display prototype
- `docs/` — IEEE-formatted project report and presentation slides
- `assets/` — Evaluation charts and live demo screenshots
