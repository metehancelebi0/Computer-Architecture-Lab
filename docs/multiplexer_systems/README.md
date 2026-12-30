# 06 · Multiplexer System

[All projects](../../README.md) · [Open multiplexer_systems.circ](../../multiplexer_systems.circ)

![Select 10 reads I2 and sends its high bit to Y.](../../assets/illustrations/multiplexer.jpg)

A multiplexer routes one of several inputs to a shared output. This project builds a 2-to-1 selector from logic gates, reuses smaller circuits in a 16-to-1 cascade, and uses an 8-to-1 multiplexer to implement a Boolean function. A separate data selector routes an entire 4-bit word.

## Follow the signal

Open `MUX_4to1` and raise only I2. Change `S` from `10` to `11` without touching the data pins. A CPU can use a selector like this to switch between operand sources.

![S = 10 → Read I2 → Y = 1. S = 11 → Read I3 → Y = 0](../../assets/diagrams/multiplexer.svg)

## Circuit architecture

| Circuit | Inputs | Output | Implementation |
| --- | --- | --- | --- |
| `MUX_2to1` | I0, I1, S | Y | One NOT, two AND, and one OR gate |
| `MUX_4to1` | I0–I3, 2-bit S | Y | Built-in 4-to-1 multiplexer |
| `MUX_8to1` | I0–I7, 3-bit S | Y | Built-in 8-to-1 multiplexer |
| `MUX_16to1_Cascaded` | I0–I15, 3-bit S_LOW, 1-bit S_HIGH | Y | Two `MUX_8to1` instances and one `MUX_2to1` |
| `MUX_Boolean_Function` | 3-bit ABC | F | One `MUX_8to1` and eight constants |
| `MUX_4bit_Data_Selector` | 4-bit A, B, C, D and 2-bit S | 4-bit Y | Built-in 4-to-1 multiplexer with a 4-bit data width |

The first five circuits use single-bit data paths. The project also contains an empty `main` circuit. Each of the six named designs can run independently. The cascade and Boolean function reuse the smaller circuits listed above.

## Boolean expressions and expected truth tables

For the 2-to-1 circuit, the NOT gate inverts S. The two AND gates pass the selected input to the OR gate.

**Y = (¬S ∧ I0) ∨ (S ∧ I1)**

| S | I0 | I1 | Y |
| --- | --- | --- | --- |
| 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 0 |
| 0 | 1 | 0 | 1 |
| 0 | 1 | 1 | 1 |
| 1 | 0 | 0 | 0 |
| 1 | 0 | 1 | 1 |
| 1 | 1 | 0 | 0 |
| 1 | 1 | 1 | 1 |

For the 4-to-1 circuit, S1 is the most significant select bit and S0 is the least significant bit.

**Y = (¬S1 ∧ ¬S0 ∧ I0) ∨ (¬S1 ∧ S0 ∧ I1) ∨ (S1 ∧ ¬S0 ∧ I2) ∨ (S1 ∧ S0 ∧ I3)**

The same rule extends to eight inputs. Each data input is ANDed with the select minterm for its index, then the terms are ORed together. For example, I5 contributes `S2 ∧ ¬S1 ∧ S0 ∧ I5`. The tables show the selected input for every control code, regardless of the values on the other inputs.

| S | 4-to-1 Y | 4-bit Y |
| --- | --- | --- |
| 00 | I0 | A |
| 01 | I1 | B |
| 10 | I2 | C |
| 11 | I3 | D |

## Hierarchical 16-to-1 selection

Both 8-to-1 instances receive the same `S_LOW` code. For its unsigned value k, the lower bank produces L = I[k] and the upper bank produces H = I[8 + k]. The final 2-to-1 stage uses `S_HIGH` to choose between them.

**Y = (¬S_HIGH ∧ L) ∨ (S_HIGH ∧ H)**

| S_LOW or 8-to-1 S | 8-to-1 Y | 16-to-1 Y with S_HIGH = 0 | 16-to-1 Y with S_HIGH = 1 |
| --- | --- | --- | --- |
| 000 | I0 | I0 | I8 |
| 001 | I1 | I1 | I9 |
| 010 | I2 | I2 | I10 |
| 011 | I3 | I3 | I11 |
| 100 | I4 | I4 | I12 |
| 101 | I5 | I5 | I13 |
| 110 | I6 | I6 | I14 |
| 111 | I7 | I7 | I15 |

## Boolean function

**F(A,B,C) = Σm(1,2,5,7) = (¬A ∧ ¬B ∧ C) ∨ (¬A ∧ B ∧ ¬C) ∨ (A ∧ ¬B ∧ C) ∨ (A ∧ B ∧ C)**

The `ABC` bus selects input `4A + 2B + C` on the reused 8-to-1 circuit. Constants drive I1, I2, I5, and I7 high and the remaining inputs low.

| ABC | Selected input | Expected F |
| --- | --- | --- |
| 000 | I0 | 0 |
| 001 | I1 | 1 |
| 010 | I2 | 1 |
| 011 | I3 | 0 |
| 100 | I4 | 0 |
| 101 | I5 | 1 |
| 110 | I6 | 0 |
| 111 | I7 | 1 |

## Multi-bit data routing

The 4-bit selector applies the same two select bits to all four positions of the chosen word. For each bit j from 0 to 3, the 4-to-1 equation applies with A[j], B[j], C[j], and D[j] in place of I0 through I3. With `S = 10` and `C = 1011`, the expected output is `1011`.

## Open and test the project

1. Open [multiplexer_systems.circ](../../multiplexer_systems.circ) in Logisim-evolution 5.1.0. The file uses built-in components and internal subcircuits. Double-click a named circuit in the project tree to leave the empty `main` canvas.
2. Use the Poke tool to change the input pins. For each single-bit selector, set one data input high and sweep the select code. Expect Y to be high only at that input's index.
3. For the cascade, set I7 high and I8 low. Change `S_HIGH:S_LOW` from `0:111` to `1:000` and expect Y to change from 1 to 0.
4. For the Boolean circuit, sweep `ABC` from `000` through `111` and compare F with the table.
5. Set A, B, C, and D to `0001`, `0010`, `0100`, and `1000`. Sweep S from `00` to `11` and check that Y reproduces each word in order.

## Verified results

Logisim-evolution 5.1.0 generated truth tables for the six functional circuits. Each row was checked against the selected input or, for F, membership in the specified minterm set. The checks also confirmed that each binary input combination appeared exactly once.

| Circuit | Rows checked | Matching rows |
| --- | ---: | ---: |
| `MUX_2to1` | 8 | 8 |
| `MUX_4to1` | 64 | 64 |
| `MUX_8to1` | 2,048 | 2,048 |
| `MUX_16to1_Cascaded` | 1,048,576 | 1,048,576 |
| `MUX_Boolean_Function` | 8 | 8 |
| `MUX_4bit_Data_Selector` | 262,144 | 262,144 |

To reproduce a table, run the following command from the repository root with the Logisim-evolution launcher on your path. Replace the circuit name to test another design.

```sh
logisim-evolution --tty table --toplevel-circuit MUX_Boolean_Function multiplexer_systems.circ
```

---

[← Encoder & Priority Encoder](../encoder_systems/README.md) · [Lab home](../../README.md) · [Demultiplexer & Three-State Systems →](../demultiplexer_systems/README.md)
