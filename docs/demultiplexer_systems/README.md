# 07 · Demultiplexer & Three-State Systems

[All projects](../../README.md) · [Open demultiplexer_systems.circ](../../demultiplexer_systems.circ) · [Three-state logic](#three-state-logic)

![Select 10 sends the high input to Y2 alone.](../../assets/illustrations/demultiplexer.jpg)

A demultiplexer sends one data input to the output chosen by a binary address. These circuits route either a single bit or a 4-bit word. A separate controlled buffer demonstrates how a device releases an output by entering its high-impedance state.

## Follow the signal

Open `DEMUX_1to4`. Hold `D` high and change `S` from `10` to `11`. The pulse moves from Y2 to Y3. Lower `D` to see why a selected destination can still read zero.

![D = 1    S = 10 → Route to Y2 → 0100. D = 1    S = 11 → Route to Y3 → 1000. D = 0    S = 11 → Route to Y3 → 0000](../../assets/diagrams/demultiplexer.svg)

## Learning objectives

- Derive the output equations for a demultiplexer from its select bits.
- Expand the number of destinations by arranging smaller demultiplexers in two stages.
- Distinguish an inactive output driven to zero from a high-impedance output.
- Route all four bits of a word to the same destination.

## Circuit architecture

| Circuit | Interface | Implementation |
| --- | --- | --- |
| `DEMUX_1to2` | D, S → Y0–Y1 | A NOT gate and two AND gates route one bit. |
| `DEMUX_1to4` | D, 2-bit S → Y0–Y3 | A built-in demultiplexer selects one of four destinations. |
| `DEMUX_1to8` | D, 3-bit S → Y0–Y7 | A built-in demultiplexer selects one of eight destinations. |
| `DEMUX_1to16_Cascaded` | D, HIGH, 3-bit LOW → 16 single-bit outputs | One `DEMUX_1to2` feeds two `DEMUX_1to8` instances. |
| `Three_State_Buffer` | D, EN → Y | A one-bit Controlled Buffer with an active-high enable. |
| `DEMUX_4bit_Data_Router` | 4-bit D, 2-bit S → four 4-bit outputs | A built-in demultiplexer with a data width of four bits. |

The file also contains an empty `Shared_Bus_4bit` placeholder reserved for future work.

## Boolean expressions and expected outputs

For the gate-level 1-to-2 circuit, **Y0 = D ∧ ¬S** and **Y1 = D ∧ S**.

| D | S | Y0 | Y1 |
| --- | --- | --- | --- |
| 0 | 0 | 0 | 0 |
| 0 | 1 | 0 | 0 |
| 1 | 0 | 1 | 0 |
| 1 | 1 | 0 | 1 |

For larger demultiplexers, **Y[k] = D ∧ [S = k]**, where the bracketed term is 1 when S equals k. With S1 as the high bit of a 2-bit select input, each row below gives the equation for one output.

| S1 S0 | Selected output | Equation |
| --- | --- | --- |
| 00 | Y0 | Y0 = D ∧ ¬S1 ∧ ¬S0 |
| 01 | Y1 | Y1 = D ∧ ¬S1 ∧ S0 |
| 10 | Y2 | Y2 = D ∧ S1 ∧ ¬S0 |
| 11 | Y3 | Y3 = D ∧ S1 ∧ S0 |

The selected output carries D. All other demultiplexer outputs are driven to zero. A high data bit produces a one-hot pattern. A low data bit produces all zeros for every select value.

## Hierarchical 1-to-16 routing

The first stage splits D into two bank inputs. **Lower bank = D ∧ ¬HIGH** and **upper bank = D ∧ HIGH**. Both 1-to-8 instances receive the same LOW bits. The output index is **8 × HIGH + LOW**.

The sixteen pins on the right of the cascade are unlabeled in the schematic. The table numbers them from top to bottom. The top group contains outputs 0–7 and the bottom group contains outputs 8–15.

| LOW (or S for 1-to-8) | 1-to-8 output carrying D | Cascade index with HIGH = 0 | Cascade index with HIGH = 1 |
| --- | --- | ---: | ---: |
| 000 | Y0 | 0 | 8 |
| 001 | Y1 | 1 | 9 |
| 010 | Y2 | 2 | 10 |
| 011 | Y3 | 3 | 11 |
| 100 | Y4 | 4 | 12 |
| 101 | Y5 | 5 | 13 |
| 110 | Y6 | 6 | 14 |
| 111 | Y7 | 7 | 15 |

## Three-state logic

![An enabled buffer drives 0 or 1. A disabled buffer releases its output.](../../assets/illustrations/three-state-gate.jpg)

Compare driving a zero with releasing a line. The distinction matters whenever more than one device can use a wire. Open `Three_State_Buffer` and leave D high while changing EN from 1 to 0.

![D = 0    EN = 1 → Drive low → Y = 0. D = 1    EN = 1 → Drive high → Y = 1. D = 1    EN = 0 → Release → Z  ·  undriven](../../assets/diagrams/three-state-gate.svg)

With EN high, the buffer drives Y to D. With EN low, the buffer releases Y. **Z** denotes high impedance. On an isolated output, Logisim-evolution's command-line truth table displays the undriven value as **U**. An external pull-up or pull-down can set the level on the released line.

| EN | D | Expected driver state | Isolated Y in Logisim |
| --- | --- | --- | --- |
| 0 | 0 | Z | U |
| 0 | 1 | Z | U |
| 1 | 0 | 0 | 0 |
| 1 | 1 | 1 | 1 |

## 4-bit data routing

The two select bits choose a destination for the entire word. For each bit j of output k, **Y[k][j] = D[j] ∧ [S = k]**. The expected outputs below use D = `1010`.

| S | Y0 | Y1 | Y2 | Y3 |
| --- | --- | --- | --- | --- |
| 00 | 1010 | 0000 | 0000 | 0000 |
| 01 | 0000 | 1010 | 0000 | 0000 |
| 10 | 0000 | 0000 | 1010 | 0000 |
| 11 | 0000 | 0000 | 0000 | 1010 |

## Open and test the project

1. Open [demultiplexer_systems.circ](../../demultiplexer_systems.circ) in Logisim-evolution 5.1.0. It opens on `DEMUX_1to2` and uses only built-in components and internal subcircuits.
2. Double-click a circuit in the project tree and use the Poke tool to set its inputs. For each single-bit demultiplexer, set D to 1 and sweep the select input. Expect only the selected output to be high. Set D to 0 and check that all outputs are low.
3. For the cascade, set D to 1 and LOW to `101`. Toggle HIGH from 0 to 1. The high output should move from index 5 to index 13.
4. For the buffer, set EN to 1 and toggle D. Y should follow D. Set EN to 0 and repeat. The line should remain undriven for either data value.
5. For the word router, set D to `1010` and compare all four outputs with the table above. With D = `0000`, every output should read `0000` for every S.

To print a truth table from the repository root, use the Logisim-evolution launcher on your path. Substitute any of the six circuit names to test that design.

```sh
logisim-evolution --tty table --toplevel-circuit Three_State_Buffer demultiplexer_systems.circ
```

## Verified results

Logisim-evolution 5.1.0 enumerated every binary input combination of the six functional circuits. All output pins, including the inactive destinations and all four bits of each router output, matched the expected values.

| Circuit | Input combinations checked | Matching rows |
| --- | ---: | ---: |
| `DEMUX_1to2` | 4 | 4 |
| `DEMUX_1to4` | 8 | 8 |
| `DEMUX_1to8` | 16 | 16 |
| `DEMUX_1to16_Cascaded` | 32 | 32 |
| `Three_State_Buffer` | 4 | 4 |
| `DEMUX_4bit_Data_Router` | 64 | 64 |
| **Total** | **128** | **128** |

Two additional simulations checked high impedance using temporary copies with a pull-down and a pull-up on Y. With EN low, Y followed the pull in both tests for either D. With EN high, Y followed D even when the pull was in the opposite direction.

---

[← Multiplexer System](../multiplexer_systems/README.md) · [Lab home](../../README.md)
