# -Bowel-Sound-Monitoring-System-for-Analysing-Gut-Health-
# IoT-Based Bowel Sound Monitoring System for Gut Health Analysis

A low-cost, non-invasive Internet of Things (IoT) system designed for real-time monitoring and frequency analysis of gastrointestinal (GI) bowel sounds (100–1000 Hz) to assess digestive motility across meal types, timing, and BMI categories.

> **Published Research:** *Development of an Affordable Internet of Things-Based Bowel Sound Monitoring System for Analysing Gut Health* — **International Journal of Data Science and IoT Management System (IJDIM)**, Vol. 5, Issue 2(3), pp. 413–418, June 2026 (ISSN: 3068-272X).  
> 📄 **Full Paper:** [V5I2(3)055.pdf](./V5I2(3)055.pdf)

---

## 📌 Project Overview

Traditional assessment of gastrointestinal (GI) motility is often invasive or subjective. This project develops an affordable, reproducible hardware-and-cloud pipeline using off-the-shelf electronics to capture abdominal acoustic signals and visualize bowel sound frequency dynamics in real time.

### System Architecture
The system is organized into four core modules:
1. **Acoustic Sensor:** High-sensitivity Knowles condenser microphone placed externally on the abdomen to capture low-frequency bowel vibrations (100–1000 Hz).
2. **Signal Conditioning Circuit:** Amplifies weak biological signals and filters background noise while protecting the microcontroller ADC.
3. **Data Acquisition & Transmission:** Arduino-based microcontroller with built-in Wi-Fi and a 10-bit ADC samples and wirelessly transmits frequency data.
4. **Cloud-Based Visualization:** Real-time graphical interface plotting bowel sound frequency against time (`https://iotcloud22.in/3913_bowel/index.php`).

---

## 🛠️ Hardware Components

| Component | Specification / Details |
| :--- | :--- |
| **Microphone Sensor** | Knowles Condenser Microphone (100–1000 Hz range) |
| **Operational Amplifier** | LM386 |
| **Resistors** | 1 kΩ – 10 kΩ (gain control) |
| **Capacitors** | 10 µF – 100 µF (noise filtering) |
| **Protection Diodes** | IN4007 (reverse polarity protection) |
| **Voltage Regulator** | LM7805 (regulated 5V supply) |
| **Step-down Transformer** | Scales signal voltage within the 0–5V ADC input range |
| **Microcontroller** | Arduino with built-in Wi-Fi and 10-bit ADC |

---

## 🧪 Experimental Protocol

* **Cohort:** 20 male subjects aged 18–24, categorized into **Underweight**, **Normal**, and **Overweight** BMI groups.
* **Meal Types:**
  * **Solid:** Idly chutney, bread jam, chicken biriyani, paneer fried rice
  * **Semi-Solid:** Oats smoothie, white sauce pasta
  * **Liquid:** Apple juice, pineapple juice, watermelon juice
* **Recording Intervals (9 time points across 3 daily meals):**
  * **Pre-meal baseline:** 15 minutes before breakfast, lunch, and dinner
  * **Post-meal activity:** Immediately after breakfast; 15 minutes after lunch and dinner
  * **Post-absorption phase:** 2 hours after breakfast, lunch, and dinner (plus a 5-minute post-water intake check)

---

## 📊 Key Results & Findings

* **Cephalic & Diurnal Patterns:** Highest pre-meal baseline frequencies occurred before breakfast (~278 Hz) and lunch (~281 Hz), reflecting anticipatory cephalic-phase motility. Activity dipped immediately after eating (by ~20–30 Hz due to gastric accommodation), recovered transiently at 2 hours post-meal, and declined toward the evening (from ~265 Hz pre-dinner to ~180 Hz 2 hours post-dinner).
* **Meal Response:** Solid meals produced greater frequency spikes than liquid meals, particularly among overweight subjects.
* **BMI & Individual Variability:** Median frequencies stayed comparable across BMI groups (~265–278 Hz). The Overweight group showed the lowest variability (IQR ~80 Hz), whereas the Underweight group showed the highest variability (IQR ~110 Hz). Strong inter-individual differences confirm that acoustic bowel signatures are largely personalized biomarkers of digestive function.

---

## 👥 Authors

* **Arjun** (`aa2931@srmist.edu.in`)
* **Masikroshan MD** (`mm6848@srmist.edu.in`)
* **Mohamed Mishal M** (`mm1874@srmist.edu.in`)
* **Anitha Govindhan** (Assistant Professor, `anithag@srmist.edu.in`)

*Department of Biomedical Engineering, SRM Institute of Science and Technology, Chennai, India*

---

## 🚀 Future Work
This foundational single-sensor study directly led to the next-phase multimodal wearable GI health monitoring prototype (integrating MEMS acoustic, piezoelectric, EMG, and IR temperature sensing with ESP32 and ThingSpeak).
