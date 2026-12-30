# 05 · Encoder & Priority Encoder

[All projects](../../README.md) · [Open encoder_systems.circ](../../encoder_systems.circ)

![D5 encodes as 101. With D2, D5 and D7 active, D7 wins and produces 111.](../../assets/illustrations/encoder.jpg)

An encoder converts an active input line into its binary index. This project implements 4-to-2 and 8-to-3 encoders with OR gates and uses Logisim's Priority Encoder component to resolve simultaneous requests. A fifth circuit places an 8-to-3 priority encoder beside a 3-to-8 decoder for integration.

## Follow the signal

In `Encoder_8to3`, raise D5 alone. Then try D2, D5 and D7 together in `Priority_Encoder_8to3` with `EN = 1`. The illustration calls `GS` **Valid**. A controller checks this bit before using the winning request index.

![D5 only → Encoder → Y2 Y1 Y0 = 101. D2, D5, D7 → Priority  ·  EN = 1 → Y = 111   GS = 1. No requests → Priority  ·  EN = 1 → GS = 0    EO = 1](../../assets/diagrams/encoder.svg)

## Learning objectives

- Derive each output bit from the indices of the input lines that set it.
- Predict the output of an OR-gate encoder when several lines are high.
- Use the enable and valid signals to distinguish a request on D0 from an idle encoder.
- Map a priority encoder's binary output back to a single decoder line.

## Circuits

| Circuit | Inputs | Outputs | Implementation |
| --- | --- | --- | --- |
| `Encoder_4to2` | D0–D3 | Y1, Y0 | Two two-input OR gates |
| `Encoder_8to3` | D0–D7 | Y2, Y1, Y0 | Three four-input OR gates |
| `Priority_Encoder_4to2` | D0–D3, `En` | `Y` (2 bits), `GS`, `EO` | Priority Encoder with two select bits |
| `Priority_Encoder_8to3` | D0–D7, `EN` | `Y` (3 bits), `GS`, `EO` | Priority Encoder with three select bits |
| `Encoder_Decoder_Integration` | No external pins | No external pins | One `Priority_Encoder_8to3` subcircuit and one 3-to-8 Decoder |

Each data input and control signal is one bit wide. Codes are written most significant bit first.

## Standard encoders

The OR gates combine the binary indices of all asserted inputs. For a one-hot input, the result is the index of the sole active line.

**4-to-2**

- Y1 = D2 ∨ D3
- Y0 = D1 ∨ D3

**8-to-3**

- Y2 = D4 ∨ D5 ∨ D6 ∨ D7
- Y1 = D2 ∨ D3 ∨ D6 ∨ D7
- Y0 = D1 ∨ D3 ∨ D5 ∨ D7

### Expected one-hot truth table

Each row assumes that all other inputs are low. The same codes apply to enabled priority encoders. A dash indicates an input outside the 4-to-2 circuit's range.

| Active input | 4-to-2 Y1Y0 | 8-to-3 Y2Y1Y0 |
| --- | --- | --- |
| D0 | 00 | 000 |
| D1 | 01 | 001 |
| D2 | 10 | 010 |
| D3 | 11 | 011 |
| D4 | — | 100 |
| D5 | — | 101 |
| D6 | — | 110 |
| D7 | — | 111 |

With all inputs low, both standard encoders output zero, the same code as D0. With D1 and D2 high, the 4-to-2 OR gates produce `11` (index 3). The enabled priority encoder selects D2 and produces `10` (index 2).

## Priority, enable, and validity

The highest-numbered active input wins. The active-high enable is labeled `En` in the 4-to-2 circuit and `EN` in the 8-to-3 circuit. The expressions below use E for either pin and R for the OR of all data inputs.

- R = D0 ∨ D1 ∨ … ∨ D(N−1), where N is 4 or 8.
- GS = E ∧ R. Group select indicates that `Y` contains a valid index.
- EO = E ∧ ¬R. Enable out can activate a lower-priority group when the current group is enabled and idle.
- Pᵢ = E ∧ Dᵢ ∧ ¬(Dᵢ₊₁ ∨ … ∨ Dₙ₋₁), where the OR of an empty set is zero. Pᵢ identifies the winning line.

For a valid code, substitute Pᵢ for each Dᵢ in the corresponding standard encoder equations. Read `Y` only when `GS` is high.

### Expected priority truth tables

Input patterns run from the highest index down to D0. Each `x` accepts either binary value. `U` denotes an undefined output bit in Logisim.

| E | D3…D0 | Y | GS | EO |
| --- | --- | --- | --- | --- |
| 0 | xxxx | 00 | 0 | 0 |
| 1 | 0000 | UU | 0 | 1 |
| 1 | 1xxx | 11 | 1 | 0 |
| 1 | 01xx | 10 | 1 | 0 |
| 1 | 001x | 01 | 1 | 0 |
| 1 | 0001 | 00 | 1 | 0 |

| E | D7…D0 | Y | GS | EO |
| --- | --- | --- | --- | --- |
| 0 | xxxxxxxx | 000 | 0 | 0 |
| 1 | 00000000 | UUU | 0 | 1 |
| 1 | 1xxxxxxx | 111 | 1 | 0 |
| 1 | 01xxxxxx | 110 | 1 | 0 |
| 1 | 001xxxxx | 101 | 1 | 0 |
| 1 | 0001xxxx | 100 | 1 | 0 |
| 1 | 00001xxx | 011 | 1 | 0 |
| 1 | 000001xx | 010 | 1 | 0 |
| 1 | 0000001x | 001 | 1 | 0 |
| 1 | 00000001 | 000 | 1 | 0 |

## Encoder–decoder integration

The saved `Encoder_Decoder_Integration` circuit contains two unconnected components and has no external pins. The following connections describe the intended architecture.

1. Connect the eight request inputs and `EN` to `Priority_Encoder_8to3`.
2. Connect the three-bit `Y` bus to the decoder's select input and `GS` to its active-high enable input.
3. Expose the eight decoder outputs as one-bit pins. With the decoder configured to drive zero when disabled, all lines should be low when `GS = 0`.

With `EN = 1` and D2 and D6 high, the expected code is `110` and only decoder output 6 should be high. This is an expected result for the proposed wiring.

## Open and test the project

1. Open [encoder_systems.circ](../../encoder_systems.circ) in Logisim-evolution 5.1.0. The project opens on `Encoder_4to2` and uses only built-in components and internal subcircuits.
2. Double-click a circuit in the project tree. Use the Poke tool to toggle the input pins.
3. For a standard encoder, assert one input at a time and compare the code with the one-hot table. Then assert D1 and D2 together.
4. For a priority encoder, enable the circuit and repeat the same inputs. Clear all requests to check `EO`, then disable the encoder with a request active to check `GS` and `Y`.

## Verified results

Logisim-evolution 5.1.0 generated truth tables for all four encoders. Every binary input combination matched the expected outputs, including simultaneous requests, disabled states, and undefined codes when enabled with no requests. The standard encoder checks used the bitwise OR of active indices. The priority checks used the highest active index and independently checked both status outputs.

| Circuit | Rows checked | Matching rows |
| --- | ---: | ---: |
| `Encoder_4to2` | 16 | 16 |
| `Encoder_8to3` | 256 | 256 |
| `Priority_Encoder_4to2` | 32 | 32 |
| `Priority_Encoder_8to3` | 512 | 512 |
| **Total** | **816** | **816** |

The integration circuit produced no truth-table rows because it lacks an external interface. Its end-to-end behavior remains unverified.

To reproduce the four tables, run this command from the repository root with the Logisim-evolution launcher on your path.

```sh
for circuit in Encoder_4to2 Encoder_8to3 Priority_Encoder_4to2 Priority_Encoder_8to3
do
  logisim-evolution --tty table --toplevel-circuit "$circuit" encoder_systems.circ
done
```

---

[← Decoder System](../decoder_systems/README.md) · [Lab home](../../README.md) · [Multiplexer System →](../multiplexer_systems/README.md)
