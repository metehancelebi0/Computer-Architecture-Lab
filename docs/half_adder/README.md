# 01 · Half Adder

[All projects](../../README.md) · [Open half_adder.circ](../../half_adder.circ)

![Two high inputs give Sum 0 and Carry 1.](../../assets/illustrations/half-adder.jpg)

Why does adding two ones leave a zero in the sum column? The answer needs two bits. XOR gives the low bit and AND gives the carry.

## Follow the signal

Set both operands to `1`. Read `Carry` first and `Sum` second to get `10`, or two in decimal.

![A = 1    B = 1 → XOR → Sum = 0. A = 1    B = 1 → AND → Carry = 1](../../assets/diagrams/half-adder.svg)

## Inside the circuit

Open `Half_Adder_Testbench` in Logisim-evolution 5.1.0. The two testbench inputs are interchangeable. Open `Half_Adder` to inspect the named pins. Each signal is one bit wide.

| Pin | Role | Operation |
| --- | --- | --- |
| `First_Operand`, `Second_Operand` | Inputs A and B | Both gates read the same pair |
| `Sum` | Low bit | A ⊕ B |
| `Carry` | High bit | A ∧ B |

## Verification

Use the Poke tool to set each input pair. The four manual testbench checks matched the expected outputs. Read the result as **Carry followed by Sum**.

| A | B | Sum | Carry | Binary result |
| --- | --- | --- | --- | --- |
| 0 | 0 | 0 | 0 | 00 |
| 0 | 1 | 1 | 0 | 01 |
| 1 | 0 | 1 | 0 | 01 |
| 1 | 1 | 0 | 1 | 10 |

A half adder works for the lowest column when there is no incoming carry. For every other column, the [full adder](../full_adder/README.md) adds that third input.

---

[Lab home](../../README.md) · [Full Adder →](../full_adder/README.md)
