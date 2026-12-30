# 02 · Full Adder

[All projects](../../README.md) · [Open full_adder.circ](../../full_adder.circ)

![Adding 1, 0 and carry-in 1 produces binary 10.](../../assets/illustrations/full-adder.jpg)

Two half adders let each column accept a carry from its neighbor. An OR gate combines their carry outputs.

## Follow the signal

Start with `A = 1` and `B = 0`. Toggle `Carry_In` from `0` to `1`. The second half adder now adds two ones, so `Sum` falls and `Carry_Out` rises.

![A = 1    B = 0 → Half adder 1 → P = 1    C1 = 0. P = 1    Cin = 1 → Half adder 2 → Sum = 0    C2 = 1. C1 = 0    C2 = 1 → OR → Cout = 1](../../assets/diagrams/full-adder.svg)

## Inside the circuit

Keep [half_adder.circ](../../half_adder.circ) next to the full adder file. Open `Full_Adder_Testbench` in Logisim-evolution 5.1.0 and use the Poke tool to change the three one-bit inputs. Open `Full_Adder` to inspect the two instances of `Half_Adder`.

| Stage | Inputs | Outputs |
| --- | --- | --- |
| First half adder | A (`First_Operand`), B (`Second_Operand`) | P = A ⊕ B, C1 = A ∧ B |
| Second half adder | P, Cin (`Carry_In`) | `Sum` = P ⊕ Cin, C2 = P ∧ Cin |
| OR gate | C1, C2 | `Carry_Out` = C1 ∨ C2 |

P, C1 and C2 name intermediate signals in the diagram. When both operands are high, C1 generates the carry. When exactly one operand is high, P lets an incoming carry produce C2.

## Verification

All eight manual testbench checks matched the expected outputs. For every row, **2 × Cout + Sum = A + B + Cin**.

| A | B | Cin | Sum | Cout |
| --- | --- | --- | --- | --- |
| 0 | 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 1 | 0 |
| 0 | 1 | 0 | 1 | 0 |
| 0 | 1 | 1 | 0 | 1 |
| 1 | 0 | 0 | 1 | 0 |
| 1 | 0 | 1 | 0 | 1 |
| 1 | 1 | 0 | 0 | 1 |
| 1 | 1 | 1 | 1 | 1 |

The [four-bit adder](../ripple_carry_adder_4bit/README.md) passes each stage’s carry to the next column.

---

[← Half Adder](../half_adder/README.md) · [Lab home](../../README.md) · [4-bit Ripple Carry Adder →](../ripple_carry_adder_4bit/README.md)
