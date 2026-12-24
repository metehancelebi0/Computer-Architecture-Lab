# 4-bit Ripple Carry Adder

This circuit adds two unsigned 4-bit operands, `A` and `B`, and a 1-bit carry-in, `Cin`. The 4-bit `Sum` holds the low four bits of the result. The 1-bit `Cout` is high when the total is 16 or greater.

## Circuit hierarchy

| Circuit | Role |
| --- | --- |
| `Ripple_Carry_Adder_Core` | Four full adders operate on bits 0 through 3. Bit 0 receives `Cin`. Each stage passes its carry to the next, and bit 3 produces `Cout`. |
| `Ripple_Carry_Adder_4Bit` | Two splitters break the input buses into individual bits. A third splitter combines the four sum bits into the `Sum` bus. |
| `Ripple_Carry_Adder_Testbench` | Drives the custom circuit and Logisim's built-in 4-bit Adder with the same `A`, `B`, and `Cin`. |

## Run the testbench

1. Open [ripple_carry_adder_4bit.circ](../../ripple_carry_adder_4bit.circ) in Logisim-evolution 5.1.0 with [full_adder.circ](../../full_adder.circ) and [half_adder.circ](../../half_adder.circ) in the same directory.
2. Double-click `Ripple_Carry_Adder_Testbench` in the project tree. Use the Poke tool to set `A`, `B`, and `Cin`.
3. Read `Sum_Match` and `Carry_Match`. The Comparator's equality output checks `Custom_Sum` against `Reference_Sum`. An XNOR gate compares `Custom_Cout` with `Reference_Cout`. An AND gate sets `PASS` to 1 when both checks match.

## Verification

Logisim-evolution 5.1.0 simulated all 512 input combinations (16 × 16 × 2). For every row, the custom and reference outputs satisfied `16 × Cout + Sum = A + B + Cin`, and `Sum_Match`, `Carry_Match`, and `PASS` were all 1.

| A | B | Cin | Sum | Cout | PASS |
| --- | --- | --- | --- | --- | --- |
| `0000` | `0000` | 0 | `0000` | 0 | 1 |
| `0111` | `0000` | 1 | `1000` | 0 | 1 |
| `1111` | `0000` | 1 | `0000` | 1 | 1 |
| `1111` | `1111` | 1 | `1111` | 1 | 1 |

To reproduce the truth table, run this command from the repository root with the Logisim-evolution launcher on your path.

```sh
logisim-evolution --tty table --toplevel-circuit Ripple_Carry_Adder_Testbench ripple_carry_adder_4bit.circ
```
