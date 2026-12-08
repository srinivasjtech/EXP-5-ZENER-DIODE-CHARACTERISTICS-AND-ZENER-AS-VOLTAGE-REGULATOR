# EXPERIMENT NO. 5 – ZENER DIODE AS VOLTAGE REGULATOR

| **Name:** | SRINIVAS J | **Reg. No.:** | 212225230276 |
|---|---|---|---|
| **Date:** |05-12-26 | **Batch / Section:** | 26OD2248|

---

## AIM

To study the Zener diode as a voltage regulator and to obtain its line regulation and load regulation characteristics.

## APPARATUS REQUIRED

| S. No. | Name of the apparatus | Range | Quantity |
|:---:|:---:|:---:|:---:|
| 1 | Zener diode | 1N4735A | 1 |
| 2 | Resistors | 1 kΩ, 10 kΩ | 1 each |
| 3 | Regulated power supply | (0–30) V DC | 1 |
| 4 | Breadboard | — | 1 |
| 5 | Digital ammeter | (0–200) mA | 1 |
| 6 | Digital voltmeter | (0–20) V DC | 1 |
| 7 | Decade resistance box (load RL) | — | 1 |
| 8 | Connecting wires | — | As required |
| 9 | Simulation software | Proteus Design Suite | 1 |

### A. Line regulation (RL = 10 Ω, constant)

| S. No. | Input voltage Vin (V) | Output voltage Vo (V) |
|:---:|:---:|:---:|
| 1 |12V | 6.29V|
| 2 |13V |6.29V |
| 3 |14V |6.30V |
| 4 |15V |6.30V |
| 5 |16V | 6.30V|
| 6 |17V |6.31V |


### B. Load regulation (Vin = 12V V, constant)

| S. No. | Load resistance RL (Ω) | Output voltage Vo (V) |
|:---:|:---:|:---:|
| 1 |100 |6.25 |
| 2 |200 |6.26 |
| 3 |300 |6.27 |
| 4 |400 |6.28 |
| 5 |500 |6.28 |
| 6 |600 |6.28 |


## FORMULAE

- **% Line regulation = (ΔVo / ΔVin) × 100**
- **% Load regulation = (VNL − VFL) / VFL × 100**
- **Series resistance Rs = (Vin − Vz) / (Iz + IL)**

ΔVo – change in output voltage; ΔVin – change in input voltage; VNL – no-load output voltage; VFL – full-load output voltage; Vz – Zener voltage; Iz – Zener current; IL – load current.

## MODEL GRAPH

### A. Line regulation (Vin vs Vo)

<img width="1600" height="1062" alt="WhatsApp Image 2026-12-06 at 22 25 45" src="https://github.com/user-attachments/assets/f2bfe870-cfff-4a12-a557-82fa40a37da8" />


**Figure 5:** Line regulation characteristics

### B. Load regulation (RL vs Vo)

<img width="1600" height="1482" alt="WhatsApp Image 2026-12-06 at 22 25 53" src="https://github.com/user-attachments/assets/e175287f-8952-43b3-b846-5c9052e036f5" />


**Figure 6:** Load regulation characteristics

## RESULT

Thus, the Zener diode was used as a voltage regulator, and its line regulation and load regulation characteristics were obtained.
