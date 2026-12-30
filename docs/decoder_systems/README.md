# 04 · Decoder System

[All projects](../../README.md) · [Open decoder_systems.circ](../../decoder_systems.circ)

![An enabled decoder selects D5 for address 101.](../../assets/illustrations/decoder.jpg)

A binary decoder selects one output line for each input code. This Logisim-evolution project uses five circuits to demonstrate one-hot decoding, active-high enable control, and the use of decoder outputs as Boolean minterms.

## Follow the signal

Open `Decoder_3to8_Enable`. Set `SLCT = 101` and toggle `En`. A register bank can use this enable to prevent any register from being selected.

![SLCT = 101 → En = 1 → D5 high only. SLCT = 101 → En = 0 → All outputs low](../../assets/diagrams/decoder.svg)

## Learning objectives

- Map a binary input to its corresponding output line and predict the disabled state.
- Reuse enabled decoders to expand a 3-bit address to a 4-bit address.
- Implement a sum of minterms by connecting selected decoder outputs to an OR gate.

## Circuits and components

| Circuit | Inputs | Outputs | Implementation |
| --- | --- | --- | --- |
| `Decoder_3to8` | `SLCT` (3 bits) | D0–D7 | One 3-to-8 Decoder with its enable input disabled in the component settings. |
| `Decoder_3to8_Enable` | `SLCT` (3 bits), `En` | D0–D7 | One 3-to-8 Decoder with active-high enable. |
| `Decoder_2to4_Enable` | `SLCT` (2 bits), `En` | D0–D3 | One 2-to-4 Decoder with active-high enable. |
| `Decoder_4to16_Cascaded` | `A`, `BCD` (3 bits) | D0–D15 | Two `Decoder_3to8_Enable` instances and one NOT gate. |
| `Decoder_Boolean_Functions` | `ABC` (3 bits) | F, G | One `Decoder_3to8` instance and two four-input OR gates. |

Each output, enable pin, and bank-select pin is one bit wide. The leftmost bit of each input code is the most significant bit.

## Decoder truth tables

The tables list the expected high output. Every other output is low. For both enabled designs, `En = 0` forces all outputs low for every value of `SLCT`.

| SLCT (2 bits) | En = 0 | En = 1 |
| --- | --- | --- |
| 00 | None | D0 |
| 01 | None | D1 |
| 10 | None | D2 |
| 11 | None | D3 |

The basic 3-to-8 decoder always follows the `En = 1` column.

| SLCT (3 bits) | En = 0 | En = 1 |
| --- | --- | --- |
| 000 | None | D0 |
| 001 | None | D1 |
| 010 | None | D2 |
| 011 | None | D3 |
| 100 | None | D4 |
| 101 | None | D5 |
| 110 | None | D6 |
| 111 | None | D7 |

## Cascading two 3-to-8 decoders

Both subcircuits receive the same three low-order bits on `BCD`. The most significant bit `A` drives the upper bank directly and passes through a NOT gate to enable the lower bank. Exactly one bank is active for each binary input.

For a value `k` on `BCD`, the selected output index is `8 × A + k`. The transition from `0111` to `1000` moves the active line from D7 to D8.

| BCD | A = 0 (lower bank) | A = 1 (upper bank) |
| --- | --- | --- |
| 000 | D0 | D8 |
| 001 | D1 | D9 |
| 010 | D2 | D10 |
| 011 | D3 | D11 |
| 100 | D4 | D12 |
| 101 | D5 | D13 |
| 110 | D6 | D14 |
| 111 | D7 | D15 |

## Boolean functions

The 3-to-8 decoder generates one minterm per output. With `A` as the most significant bit and `C` as the least significant bit, the active minterm index is `4 × A + 2 × B + C`. Each OR gate collects the minterms for one function.

- **F(A,B,C) = Σm(1,3,5,7) = D1 ∨ D3 ∨ D5 ∨ D7 = C**
- **G(A,B,C) = Σm(0,2,6,7) = D0 ∨ D2 ∨ D6 ∨ D7 = (¬A ∧ ¬C) ∨ (A ∧ B)**

| ABC | Active minterm | F | G |
| --- | --- | --- | --- |
| 000 | D0 | 0 | 1 |
| 001 | D1 | 1 | 0 |
| 010 | D2 | 0 | 1 |
| 011 | D3 | 1 | 0 |
| 100 | D4 | 0 | 0 |
| 101 | D5 | 1 | 0 |
| 110 | D6 | 0 | 1 |
| 111 | D7 | 1 | 1 |

## Open and test the project

1. Open [decoder_systems.circ](../../decoder_systems.circ) in Logisim-evolution 5.1.0. The project opens on `Decoder_3to8` and requires no external libraries.
2. Double-click a circuit in the project tree. Use the Poke tool to set the input pins and compare the outputs with the tables above.
3. For an enabled decoder, hold `SLCT` constant and toggle `En`. The selected line should turn off at 0 and return at 1.
4. For the cascade, hold `BCD = 101` and toggle `A`. Expect D5 at 0 and D13 at 1. For the Boolean circuit, `ABC = 111` should assert both functions.

## Verified results

Logisim-evolution 5.1.0 generated a truth table for each circuit. All 56 input combinations matched the expected outputs. The checks covered every decoder line, including all disabled states, and compared F and G independently against their minterm sets.

| Circuit | Rows checked | Matching rows |
| --- | ---: | ---: |
| `Decoder_3to8` | 8 | 8 |
| `Decoder_3to8_Enable` | 16 | 16 |
| `Decoder_2to4_Enable` | 8 | 8 |
| `Decoder_4to16_Cascaded` | 16 | 16 |
| `Decoder_Boolean_Functions` | 8 | 8 |

To reproduce the tables, run the following from the repository root with the Logisim-evolution launcher on your path.

```sh
for circuit in Decoder_3to8 Decoder_3to8_Enable Decoder_2to4_Enable Decoder_4to16_Cascaded Decoder_Boolean_Functions
do
  logisim-evolution --tty table --toplevel-circuit "$circuit" decoder_systems.circ
done
```

---

[← 4-bit Ripple Carry Adder](../ripple_carry_adder_4bit/README.md) · [Lab home](../../README.md) · [Encoder & Priority Encoder →](../encoder_systems/README.md)
