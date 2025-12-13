# Grid-Specific-Dynamic-Watermark-Analysis
📌 Overview

This repository accompanies the research paper:

Data Integrity and Cyberattack Detection using Dynamic Watermarking for Resilient Microgrids
Pradeep Kumar Mallaiah, Ankit Yadav, Gelli Ravikumar
IEEE PES Innovative Smart Grid Technologies (ISGT), 2024

The work proposes an Observer-System (OS)–based Grid-Specific Dynamic Watermarking (GSDW) framework for real-time detection of delay-induced cyberattacks (e.g., replay attacks, DoS) in DC microgrid (DCMG) systems.

The proposed method enhances data integrity, attack observability, and system resilience without affecting normal power system operation 

Data_Integrity_and_Cyberattack_…

.

🎯 Motivation

Modern microgrids increasingly rely on distributed control and communication networks, making them vulnerable to cyber-physical attacks, especially:

Replay attacks

Communication delay attacks

Data manipulation attacks

Traditional Consensus Control (CC) strategies fail to detect such attacks because:

Attacks mimic normal statistical behavior

Steady-state attacks remain undetected

Control actions are corrupted before instability is visible

This repository addresses these limitations by embedding Grid-Specific Dynamic Watermarks (GSDW) into power measurements and using an observer-based residual analysis for real-time attack detection.

🧠 Key Contributions

✔ Design of a zero-average-power Grid-Specific Dynamic Watermark (GSDW)
✔ Observer-based real-time cyberattack detection
✔ Detection during steady-state and load transitions
✔ Robust against replay and delay-induced attacks
✔ No impact on average power or voltage regulation
✔ Validated on interconnected DC microgrids (DCMGs)

🏗️ System Architecture

The implemented framework consists of:

DC Microgrid (DCMG) Models

Each MG uses a PID controller for voltage regulation

Supports multi-MG (MG-1 to MG-n) configurations

Watermarking Subsystem (WS)

Injects GSDW into voltage and current measurements

Ensures zero-mean power and periodicity (0.02 s)

De-Watermarking Subsystem (DWS)

Removes GSDW before control actions

Preserves control integrity

Observer System (OS)

Uses Kalman-filter-based state estimation

Generates non-zero residuals under attack

Consensus Control (CC)

Coordinates load sharing across MGs

This closed-loop CPS architecture enables early and reliable attack detection 

Data_Integrity_and_Cyberattack_…

.

🔐 Threat Model

The repository focuses on delay-induced replay attacks, where:

Communication signals are delayed and replayed

Attacks remain statistically similar to normal signals

System instability appears only after load changes

The attack model is implemented as:

Signal delay (t₀ = 0.1 s)

Attack initiation at t = 3 s

Load change at t = 4 s

Without GSDW, these attacks remain undetected until catastrophic instability occurs.

🧮 Grid-Specific Dynamic Watermark (GSDW)
Design Characteristics

Generated from signature-based images

Uses Discrete Wavelet Transform (DWT)

Converted into time-series watermark

Zero-average power

Periodic (0.02 s)

Difficult to predict or replicate

Watermark Injection
𝑉
𝑖
′
(
𝑡
)
=
𝑉
𝑖
(
𝑡
)
+
𝐺
𝑆
𝐷
𝑊
(
𝑡
)
𝐼
𝑖
′
(
𝑡
)
=
𝐼
𝑖
(
𝑡
)
+
𝐺
𝑆
𝐷
𝑊
(
𝑡
)
V
i
′
	​

(t)=V
i
	​

(t)+GSDW(t)I
i
′
	​

(t)=I
i
	​

(t)+GSDW(t)
Watermark Removal
𝑉
𝑖
(
𝑡
)
=
𝑉
𝑖
′
(
𝑡
)
−
𝐺
𝑆
𝐷
𝑊
(
𝑡
)
𝐼
𝑖
(
𝑡
)
=
𝐼
𝑖
′
(
𝑡
)
−
𝐺
𝑆
𝐷
𝑊
(
𝑡
)
V
i
	​

(t)=V
i
′
	​

(t)−GSDW(t)I
i
	​

(t)=I
i
′
	​

(t)−GSDW(t)

This guarantees no distortion of power measurements while enabling attack detection.

📊 Detection Principle

The observer system computes residuals:

𝑉
𝑒
𝑟
𝑟
(
𝑡
)
=
𝑉
𝑜
𝑢
𝑡
(
𝑡
)
−
𝑉
^
𝑜
𝑢
𝑡
(
𝑡
)
𝐼
𝑒
𝑟
𝑟
(
𝑡
)
=
𝐼
𝑜
𝑢
𝑡
(
𝑡
)
−
𝐼
^
𝑜
𝑢
𝑡
(
𝑡
)
V
err
	​

(t)=V
out
	​

(t)−
V
^
out
	​

(t)I
err
	​

(t)=I
out
	​

(t)−
I
^
out
	​

(t)

Residuals remain near zero during normal operation

Non-zero residuals appear immediately under attack

Enables detection before instability propagates

🧪 Simulation Setup

MATLAB / Simulink

Simscape Electrical

Control System Toolbox

Sample time: 50 μs

Two interconnected DC microgrids

Replay attack with communication delay

Three scenarios evaluated:

Normal operation

Replay attack without GSDW

Replay attack with GSDW

📈 Key Results
Feature	Without GSDW	With GSDW
Real-time detection	❌ No	✅ Yes
Steady-state detection	❌ No	✅ Yes
Residual observability	❌ No	✅ Yes
Power signal distortion	❌ High	✅ Low
Load-change resilience	❌ Poor	✅ Stable

The proposed GSDW converts stealthy attacks into detectable residuals within milliseconds 

Data_Integrity_and_Cyberattack_…

.

📂 Suggested Repository Structure
├── models/
│   ├── dcmg_model.slx
│   ├── pid_controller.slx
│
├── watermark/
│   ├── gsdw_generator.m
│   ├── dwt_processing.m
│
├── observer/
│   ├── kalman_filter.m
│   ├── residual_generator.m
│
├── attacks/
│   ├── replay_attack.m
│
├── simulations/
│   ├── scenario_normal.slx
│   ├── scenario_attack.slx
│   ├── scenario_gsdw.slx
│
├── results/
│
└── README.md

🚀 How to Run (High-Level)

Open MATLAB (R2023a or later)

Load the DCMG Simulink model

Select scenario (Normal / Attack / GSDW)

Run simulation

Observe voltage/current residuals

🧩 Practical Relevance

No additional hardware required

No modification to primary control

Scalable to multi-microgrid systems

Extendable to AC microgrids

Suitable for real-time CPS security


## Citation

If you use this work, please cite:

```bibtex
@inproceedings{Mallaiah2025MLMADS,
  title     = {ML-based Multiclass Anomaly Detection System for Charge Profile Manipulation Attacks in EV Charging Ecosystem},
  author    = {Mallaiah, Pradeep Kumar and Saqib, Nazmus and Purohit, Shaurya and Govindarasu, Manimaran},
  booktitle = {IEEE International Conference on Communications, Control, and Computing Technologies for Smart Grids (SmartGridComm)},
  year      = {2025}
}

📌 Citation

If you use this work, please cite:

@inproceedings{Mallaiah2024GSDW,
  title={Data Integrity and Cyberattack Detection using Dynamic Watermarking for Resilient Microgrids},
  author={Mallaiah, Pradeep Kumar and Yadav, Ankit and Ravikumar, Gelli},
  booktitle={IEEE PES Innovative Smart Grid Technologies (ISGT)},
  year={2024}
}

🔭 Future Work

Extension to AC microgrids

Coordinated multi-point attacks

Hardware-in-the-loop (HIL) validation

Adaptive watermark strength

Field deployment studies

🤝 Acknowledgment

This work was supported by NSF, DOE-CESER, and Iowa Energy Center, and conducted at Iowa State University.
