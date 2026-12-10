# EXPERIMENT NO. 6
# CHARACTERISTICS OF LVDT

## Student Details

| Particulars | Details |
|---|---|
| Student Name | Anish K |
| Register Number | 26019032 |
| Date | 27/11/26 |
| Batch | 26ODJ088 |

## Aim

To study the characteristics of a Linear Variable Differential Transformer (LVDT) by observing how its output voltage changes with the displacement of the movable core in both positive and negative directions using a Virtual Lab.

## Apparatus Required

- LVDT kit
- Digital multimeter
- Virtual Lab setup

## Theory

A Linear Variable Differential Transformer (LVDT) is an electromechanical sensor used to measure linear displacement. It consists of one primary winding and two identical secondary windings placed on a hollow cylindrical former. A movable soft-iron core is positioned inside the former.

An alternating voltage is applied to the primary winding. This produces voltages in the two secondary windings through electromagnetic induction. The secondary windings are connected in series opposition, so the output voltage is the difference between their induced voltages.

When the core is at the central or null position, the voltages induced in both secondary windings are nearly equal. Therefore, the differential output is approximately zero, apart from a small residual null voltage.

When the core moves towards one secondary winding, the voltage induced in that winding increases while the voltage in the other winding decreases. The output voltage changes according to the direction and amount of displacement. Within its linear operating range, the output voltage is approximately proportional to core displacement.

## Circuit Diagram

The circuit, Virtual Lab, and graph images below are from the [provided EXP-6 example repository](https://github.com/aathish-16/EXP-6). The readings shown are reference values from that example, not measurements from this repository's own Virtual Lab run.

![LVDT construction and circuit diagram from the example](https://github.com/user-attachments/assets/4a5d83f9-9521-4f22-8e20-2111b40c09b7)

## Procedure

1. Open the LVDT experiment in the Virtual Lab.
2. Set the required excitation voltage and frequency.
3. Keep the movable core at the central null position.
4. Note the output voltage at the null position.
5. Move the core in the positive direction in equal steps.
6. Record the output voltage for each displacement.
7. Bring the core back to the null position.
8. Move the core in the negative direction in equal steps.
9. Record the output voltage for each negative displacement.
10. Arrange the readings in the observation table and plot the characteristic graph.

## Observation Table

The output values below are the example repository's reference readings, not measurements from your own Virtual Lab session.

### Positive Displacement

| S. No. | Core Displacement (mm) | Output Voltage (mV) |
|---|---|---|
| 1 | 1 | +3.79 |
| 2 | 2 | +7.56 |
| 3 | 3 | +11.26 |
| 4 | 4 | +14.88 |
| 5 | 5 | +18.39 |
| 6 | 6 | +21.76 |
| 7 | 7 | +24.95 |
| 8 | 8 | +27.95 |
| 9 | 9 | +30.71 |
| 10 | 10 | +33.22 |

### Negative Displacement

| S. No. | Core Displacement (mm) | Output Voltage (mV) |
|---|---|---|
| 1 | 1 | -3.79 |
| 2 | 2 | -7.56 |
| 3 | 3 | -11.26 |
| 4 | 4 | -14.88 |
| 5 | 5 | -18.39 |
| 6 | 6 | -21.76 |
| 7 | 7 | -24.95 |
| 8 | 8 | -27.95 |
| 9 | 9 | -30.71 |
| 10 | 10 | -33.22 |

## Virtual Lab Screenshots

![Virtual Lab LVDT setup from the example](https://github.com/user-attachments/assets/0a6c24e0-6546-4513-86bd-5660a904ce1b)

**Positive displacement**

![Positive core displacement screenshot from the example](https://github.com/user-attachments/assets/fdb8461b-3664-44a1-ba42-12efe226bd20)

**Negative displacement**

![Negative core displacement screenshot from the example](https://github.com/user-attachments/assets/47dd15aa-8d56-4c6e-9ae1-4ec1af788524)

## Model Graph

![Positive and negative LVDT characteristic graph from the example](https://github.com/user-attachments/assets/2a384db6-815f-4b3b-9cf9-2f136dd9b56b)

![Additional LVDT characteristic graph from the example](https://github.com/user-attachments/assets/d94fa98a-a229-4a7e-896f-e4c7fc019be5)

## Calculation

The sensitivity of the LVDT is calculated using:

**Sensitivity, S = ΔVo / Δx**

Where:

- ΔVo = Change in output voltage (V)
- Δx = Change in core displacement (mm)

Unit of sensitivity: V/mm.

## Precautions

1. Keep the excitation voltage and frequency constant throughout the experiment.
2. Start the readings from the null position.
3. Move the core carefully and use equal displacement steps.
4. Do not exceed the specified operating displacement range.
5. Record the output voltage carefully for both directions.

## Result

The characteristics of the LVDT were studied by observing the output voltage for positive and negative core displacements. The output voltage is approximately proportional to displacement within the linear operating range, with a small residual voltage at the null position.
