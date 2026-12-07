## EXPERIMENT NO. 1 – VERIFICATION OF KIRCHHOFF'S LAWS

| **Name:** | yogeshwaran s | **Reg. No.:** | 26018415 |
|---|---|---|---|
| **Date:** |05/12/2026 | **Batch / Section:** |19EE305 |

---

## AIM

a. To verify Kirchhoff's Voltage Law (KVL) for the given circuit.

b. To verify Kirchhoff's Current Law (KCL) for the given circuit.

## APPARATUS REQUIRED

| S. No. | Component | Range / Rating | Quantity |
|:---:|:---:|:---:|:---:|
| 1 | Resistor | 1 kΩ | 3 |
| 2 | DC Voltmeter | 0–30 V | 3 |
| 3 | DC Ammeter | 0–0.2 A | 3 |
| 4 | Breadboard | — | 1 |
| 5 | Regulated Power Supply (RPS) | 0–30 V | 1 |
| 6 | Connecting wires | As required | As required |
| 7 | Simulation software | Proteus Design Suite | 1 |

## THEORY

**Kirchhoff's Voltage Law (KVL):** The algebraic sum of all voltage rises and voltage drops around any closed loop in an electrical circuit is zero.

**Kirchhoff's Current Law (KCL):** The algebraic sum of currents at any node is zero. In other words, the total current entering a node is equal to the total current leaving the node.

## PROCEDURE

### A. Verification of KVL

1. Connect the circuit as shown in the KVL circuit diagram.
2. Ensure that the RPS output is set to zero volts before switching it on.
3. Check that all meters are correctly connected and set to their zero positions.
4. Switch on the RPS and gradually set the required input voltage within the specified range.
5. Measure and record the voltage across each resistor using the voltmeters.
6. Repeat the measurements for different input-voltage values and tabulate the readings.

### B. Verification of KCL

7. Connect the circuit as shown in the KCL circuit diagram.
8. Ensure that the RPS output is set to zero volts before switching it on.
9. Check that all meters are correctly connected and set to their zero positions.
10. Switch on the RPS and gradually set the required input voltage within the specified range.
11. Measure and record the current in each branch using the ammeters.
12. Repeat the measurements for different input-voltage values and tabulate the readings.

## CIRCUIT DIAGRAMS

### A. KVL circuit diagram
<img width="1280" height="885" alt="WhatsApp Image 2026-12-07 at 7 44 19 PM" src="https://github.com/user-attachments/assets/78c2dac6-f1fe-4fe0-ac1d-6c256a91cc47" />


**Figure 1:** KVL verification circuit

### B. KCL circuit diagram
<img width="1268" height="1280" alt="WhatsApp Image 2026-12-07 at 7 45 31 PM" src="https://github.com/user-attachments/assets/699842e8-c2a0-4a68-bc74-a745254a72a6" />


**Figure 2:** KCL verification circuit

## SIMULATION USING PROTEUS

Build the KVL and KCL circuits in Proteus using the same resistor values and supply voltage as the hardware circuit. Place DC voltmeters and DC ammeters from the Virtual Instruments mode, run the simulation, and paste a screenshot showing the meter readings for each circuit.

### A. KVL simulation


<img width="616" height="462" alt="image" src="https://github.com/user-attachments/assets/c11b6478-968f-4a65-869a-11fc24238123" />


**Figure 3:** Proteus simulation of KVL circuit

### B. KCL simulation


<img width="665" height="366" alt="image" src="https://github.com/user-attachments/assets/233d6232-4c33-4e5c-8f46-fae1eca896f0" />


**Figure 4:** Proteus simulation of KCL circuit

## OBSERVATION AND TABULATION

### A. KVL – Voltage measurements

| S. No. | Supply voltage Vs (V) | VR1 (V) | VR2 (V) | VR3 (V) | VR1 + VR2 + VR3 (V) |
|:---:|:---:|:---:|:---:|:---:|:---:|
| Theoritical |100  |16.68  | 27.8 |55.6 |100.05 |
| Practical |100 | 16.7|27.8 |55.6 | 100.1|

### B. KCL – Current measurements

| S. No. | Supply voltage Vs (V) | Total current It (A) | Branch current I1 (A) | Branch current I2 (A) | Branch current I3 (A) | I1 + I2 + I3 (A) |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Theoritical |100 | 0|-1.48 | 1.85|0.56 | 52.63|
| Practical |100 |3.156 |1.58 |1.05 |0.53 |52.6 |

## CALCULATIONS

### A. KVL

According to KVL, **Vs = VR1 + VR2 + VR3**.

Substitute the observed values and verify that the algebraic sum of the voltage drops is approximately equal to the supply voltage.

<img width="1280" height="647" alt="WhatsApp Image 2026-12-07 at 7 47 47 PM" src="https://github.com/user-attachments/assets/95a64ab9-30d7-47f7-9bb7-09cbd8900677" />
<img width="1280" height="615" alt="WhatsApp Image 2026-12-07 at 7 47 48 PM" src="https://github.com/user-attachments/assets/3427cc7e-a32d-48bd-ba3d-ae8ee0ae03db" />

**Figure 5:** KVL calculation

### B. KCL

According to KCL, **It = I1 + I2 + I3**.

Substitute the observed values and verify that the total current entering the node is approximately equal to the sum of the branch currents.

<img width="1280" height="752" alt="WhatsApp Image 2026-12-07 at 7 47 48 PM (1)" src="https://github.com/user-attachments/assets/14655708-cab9-4278-9d11-906585579d72" />


<img width="1280" height="784" alt="WhatsApp Image 2026-12-07 at 7 47 49 PM" src="https://github.com/user-attachments/assets/35bd23ef-790f-42af-b333-d4aa275c1e73" />


**Figure 6:** KCL calculation

## RESULT

Thus, Kirchhoff's Voltage Law (KVL) and Kirchhoff's Current Law (KCL) were verified experimentally and through Proteus simulation for the given circuits.
