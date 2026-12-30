# Computer Architecture Lab

Digital logic circuits built in Logisim-evolution. The projects cover binary arithmetic, one-hot decoding, Boolean functions, priority encoding, data routing, and three-state logic.

## Project roadmap

| Project | Circuit | Design |
| --- | --- | --- |
| 01 | [Half Adder](half_adder.circ) | Adds two bits. XOR produces the sum and AND produces the carry. |
| 02 | [Full Adder](full_adder.circ) | Adds two bits and a carry-in using two half adders and an OR gate. |
| 03 | [4-bit Ripple Carry Adder](ripple_carry_adder_4bit.circ) | Chains four full adders and checks the result against the built-in adder. See the [project README](docs/ripple_carry_adder_4bit/README.md) for the interface and test results. |
| 04 | [Decoder System](decoder_systems.circ) | Uses active-high enables to cascade two 3-to-8 decoders and combines minterms with OR gates. See the [project README](docs/decoder_systems/README.md) for truth tables and verification. |
| 05 | [Encoder & Priority Encoder System](encoder_systems.circ) | Encodes one-hot inputs and resolves simultaneous requests by priority. See the [project README](docs/encoder_systems/README.md) for truth tables, verification, and the integration layout. |
| 06 | [Multiplexer System](multiplexer_systems.circ) | Selects a single bit or a 4-bit word, cascades multiplexers, and implements a Boolean function. See the [project README](docs/multiplexer_systems/README.md) for truth tables and verification. |
| 07 | [Demultiplexer & Three-State Systems](demultiplexer_systems.circ) | Routes a bit to one of sixteen outputs or a 4-bit word to one of four. A controlled buffer demonstrates high impedance. See the [project README](docs/demultiplexer_systems/README.md) for the circuits and test results. |

## Getting started

Clone or download the repository and open a `.circ` file in Logisim-evolution 5.1.0. Keep the three adder files together. The ripple carry adder loads `full_adder.circ`, which in turn loads `half_adder.circ` from the same directory.

The decoder and encoder projects use built-in components and internal subcircuits. Open `decoder_systems.circ` or `encoder_systems.circ` and select a circuit in the project tree.

For the multiplexer project, open `multiplexer_systems.circ` and double-click a `MUX_` circuit in the project tree. The default `main` circuit is empty.
