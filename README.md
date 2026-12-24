# Computer Architecture Lab

Digital logic circuits built in Logisim-evolution. Each adder uses the preceding circuit as a building block.

| Circuit | Design |
| --- | --- |
| [Half Adder](half_adder.circ) | Adds two bits. XOR produces the sum and AND produces the carry. |
| [Full Adder](full_adder.circ) | Adds two bits and a carry-in using two half adders and an OR gate. |
| [4-bit Ripple Carry Adder](ripple_carry_adder_4bit.circ) | Chains four full adders and checks the result against the built-in adder. See the [project README](docs/ripple_carry_adder_4bit/README.md) for the interface and test results. |

## Getting started

Clone or download the repository and open a `.circ` file in Logisim-evolution 5.1.0. Keep all three circuit files together. The ripple carry adder loads `full_adder.circ`, which in turn loads `half_adder.circ` from the same directory.
