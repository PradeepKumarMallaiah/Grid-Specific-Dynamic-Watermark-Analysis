# Grid-Specific-Dynamic-Watermark-Analysis

📌 **Overview**

This repository accompanies the research paper:

> **Data Integrity and Cyberattack Detection using Dynamic Watermarking for Resilient Microgrids**  
> Pradeep Kumar Mallaiah, Ankit Yadav, Gelli Ravikumar  
> *IEEE PES Innovative Smart Grid Technologies (ISGT), 2024*  
> https://ieeexplore.ieee.org/document/10454158

This work proposes an **Observer-System (OS)–based Grid-Specific Dynamic Watermarking (GSDW)** framework for **real-time detection of delay-induced cyberattacks** (e.g., replay attacks and denial-of-service attacks) in **DC microgrid (DCMG)** systems.

The proposed method enhances **data integrity, cyberattack observability, and system resilience** while **preserving normal power system operation**.

---

## 🎯 Motivation

Modern microgrids increasingly rely on **distributed control and communication networks**, making them vulnerable to **cyber-physical attacks**, particularly:

- Replay attacks  
- Communication delay attacks  
- Data manipulation attacks  

Traditional **Consensus Control (CC)** strategies fail to detect such attacks because:

1. Attacks mimic normal statistical behavior  
2. Steady-state attacks remain undetected  
3. Control actions are corrupted before instability becomes visible  

This repository addresses these limitations by embedding **Grid-Specific Dynamic Watermarks (GSDW)** into power measurements and performing **observer-based residual analysis** for early, real-time cyberattack detection.

---

## 🧠 Key Contributions

✔ Design of a **zero-average-power Grid-Specific Dynamic Watermark (GSDW)**  
✔ **Observer-based real-time cyberattack detection**  
✔ Detection during **steady-state and load-transition conditions**  
✔ Robustness against **replay and delay-induced attacks**  
✔ **No impact** on average power or voltage regulation  
✔ Validation on **interconnected DC microgrids (DCMGs)**  

---

## 🏗️ System Architecture

<p align="center">
  <img src="https://pradeepkumarmallaiah.github.io/images/Grid_Dyna/Architecture.png"
       alt="Observer-Based GSDW System Architecture"
       width="850">
</p>

<p align="center">
  <em>Figure 1. Architecture of the proposed observer-system-based grid-specific dynamic watermarking framework for resilient DC microgrids.</em>
</p>

The implemented framework consists of the following components:

### 🔹 DC Microgrid (DCMG) Models

- Each microgrid employs a **PID controller** for voltage regulation  
- Supports **multi-microgrid configurations** (MG-1 to MG-n)

<p align="center">
  <img src="https://pradeepkumarmallaiah.github.io/images/Grid_Dyna/circuit.png"
       alt="Equivalent DC Microgrid Circuit Model"
       width="750">
</p>

<p align="center">
  <em>Figure 2. Equivalent DC microgrid connected to the power system network.</em>
</p>

### 🔹 Watermarking Subsystem (WS)

- Injects **GSDW** into voltage and current measurements  
- Ensures:
  - Zero-mean power  
  - Periodicity of **0.02 s**

### 🔹 De-Watermarking Subsystem (DWS)

- Removes GSDW prior to control actions  
- Preserves control integrity and system stability

### 🔹 Observer System (OS)

- Uses **Kalman-filter–based state estimation**  
- Generates **non-zero residuals under cyberattack**

### 🔹 Consensus Control (CC)

- Coordinates proportional load sharing across microgrids  

This closed-loop **cyber-physical system (CPS)** architecture enables **early and reliable cyberattack detection**.

---

## 🔐 Threat Model

This repository focuses on **delay-induced replay attacks**, where:

- Communication signals are delayed and replayed  
- Attacked signals remain statistically similar to normal signals  
- System instability appears only after load disturbances  

### Attack Configuration

- Communication delay: `t₀ = 0.1 s`  
- Attack initiation: `t = 3 s`  
- Load change: `t = 4 s`

Without GSDW, such attacks remain **undetected until catastrophic instability occurs**.

---

## 🧮 Grid-Specific Dynamic Watermark (GSDW)

### Design Characteristics

- Generated from **signature-based images**  
- Uses **Discrete Wavelet Transform (DWT)**  
- Converted into a time-series watermark  
- Zero-average power  
- Periodic with **0.02 s** cycle  
- Difficult to predict or replicate by adversaries  

### 🔹 GSDW Signal Design Procedure

<p align="center">
  <img src="https://pradeepkumarmallaiah.github.io/images/Grid_Dyna/Design.png"
       alt="Grid-Specific Dynamic Watermark Design Procedure"
       width="850">
</p>

<p align="center">
  <em>Figure 3. Design procedure for generating the grid-specific dynamic watermark signal.</em>
</p>

### 🔹 MATLAB Representation of the GSDW Signal

<p align="center">
  <img src="https://pradeepkumarmallaiah.github.io/images/Grid_Dyna/Wm.png"
       alt="MATLAB Plot of the GSDW Signal"
       width="750">
</p>

<p align="center">
  <em>Figure 4. MATLAB representation of the generated grid-specific dynamic watermark signal.</em>
</p>

---

### 🔹 Watermark Injection

The watermark is injected into voltage and current measurements as:

$$
V_i'(t) = V_i(t) + GSDW(t)
$$

$$
I_i'(t) = I_i(t) + GSDW(t)
$$

where:

- $V_i(t)$, $I_i(t)$ are original voltage and current signals  
- $V_i'(t)$, $I_i'(t)$ are watermarked measurements  
- $GSDW(t)$ is the grid-specific dynamic watermark  

---

### 🔹 Watermark Removal

Before control action, the watermark is removed as:

$$
V_i(t) = V_i'(t) - GSDW(t)
$$

$$
I_i(t) = I_i'(t) - GSDW(t)
$$

This guarantees **no distortion of power measurements** while enabling robust cyberattack detection.

---

## 📊 Detection Principle

The observer system computes voltage and current residuals:

$$
V_{\text{err}}(t) = V_{\text{out}}(t) - \hat{V}_{\text{out}}(t)
$$

$$
I_{\text{err}}(t) = I_{\text{out}}(t) - \hat{I}_{\text{out}}(t)
$$

### Key Properties

- Residuals remain near zero during normal operation  
- **Non-zero residuals appear immediately under attack**  
- Enables detection **before instability propagates into the physical layer**

---

## 🧪 Simulation Setup

- **MATLAB / Simulink**  
- **Simscape Electrical**  
- **Control System Toolbox**  
- Sample time: **50 μs**  
- Two interconnected DC microgrids  

### 🔹 Interconnected DC Microgrid Case Study

<p align="center">
  <img src="https://pradeepkumarmallaiah.github.io/images/Grid_Dyna/Case.png"
       alt="Interconnected DC Microgrid GSDW Case Study"
       width="850">
</p>

<p align="center">
  <em>Figure 5. Proposed observer-system-based GSDW detection framework with two interconnected DC microgrids in the presence of a replay attack.</em>
</p>

### Evaluated Scenarios

1. Normal operation  
2. Replay attack without GSDW  
3. Replay attack with GSDW  

---

## 📈 Key Results

### 🔹 Scenario 1: Normal Operation

<p align="center">
  <img src="https://pradeepkumarmallaiah.github.io/images/Grid_Dyna/FinalNormal.png"
       alt="DC Microgrid Response During Normal Operation"
       width="850">
</p>

<p align="center">
  <em>Figure 6. Balanced load distribution in MG-1 and MG-2 during normal operation without attacks and GSDW, including a load change at t = 4 s.</em>
</p>

### 🔹 Scenario 2: Replay Attack Without GSDW

<p align="center">
  <img src="https://pradeepkumarmallaiah.github.io/images/Grid_Dyna/FinalAttack.png"
       alt="DC Microgrid Response Under Replay Attack Without GSDW"
       width="850">
</p>

<p align="center">
  <em>Figure 7. Existing system's inability to detect replay attack dynamics at t = 3 s, followed by undesirable behavior after a load change in the absence of GSDW.</em>
</p>

### 🔹 Scenario 3: Replay Attack With GSDW

<p align="center">
  <img src="https://pradeepkumarmallaiah.github.io/images/Grid_Dyna/FinalGSDW.png"
       alt="Real-Time Replay Attack Detection Using GSDW"
       width="850">
</p>

<p align="center">
  <em>Figure 8. Real-time detection of a replay attack through non-zero observer residuals at t = 3 s using the proposed GSDW signal.</em>
</p>

### 🔹 Comparative Observer System Performance

<p align="center">
  <img src="https://pradeepkumarmallaiah.github.io/images/Grid_Dyna/Result.png"
       alt="Comparative Observer System Performance"
       width="850">
</p>

<p align="center">
  <em>Figure 9. Observer system behavior for DCMG-1 and DCMG-2 across different operating and attack scenarios.</em>
</p>

### 🔹 Consensus Controller Performance

<p align="center">
  <img src="https://pradeepkumarmallaiah.github.io/images/Grid_Dyna/CCC.png"
       alt="Consensus Controller Voltage and Current Performance"
       width="850">
</p>

<p align="center">
  <em>Figure 10. Voltage and current responses at the consensus controller under different operating and attack scenarios.</em>
</p>

### 🔹 Comparative Performance Summary

| Feature | Without GSDW | With GSDW |
|------|--------------|-----------|
| Real-time detection | ❌ No | ✅ Yes |
| Steady-state detection | ❌ No | ✅ Yes |
| Residual observability | ❌ No | ✅ Yes |
| Power signal distortion | ❌ High | ✅ Low |
| Load-change resilience | ❌ Poor | ✅ Stable |

The proposed **GSDW converts stealthy cyberattacks into detectable residuals within milliseconds**.

---

## 🚀 How to Run (High-Level)

1. Open MATLAB (**R2023a or later**)  
2. Load the DCMG Simulink model  
3. Select scenario (Normal / Attack / GSDW)  
4. Run the simulation  
5. Observe voltage and current residuals  

---

## 🧩 Practical Relevance

- No additional hardware required  
- No modification to primary control loops  
- Scalable to multi-microgrid systems  
- Extendable to AC microgrids  
- Suitable for real-time CPS security deployment  

---

## 🤝 Acknowledgment

This work was conducted at **Iowa State University**, with valuable insights from collaborators in **cyber-physical systems security** and **smart grid research**.

---

## 📌 Citation

If you use this work, please cite:

```bibtex
@inproceedings{Mallaiah2024GSDW,
  title={Data Integrity and Cyberattack Detection using Dynamic Watermarking for Resilient Microgrids},
  author={Mallaiah, Pradeep Kumar and Yadav, Ankit and Ravikumar, Gelli},
  booktitle={IEEE PES Innovative Smart Grid Technologies (ISGT)},
  year={2024}
}
```
