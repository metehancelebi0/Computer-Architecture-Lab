![Computer Architecture Lab by Metehan Çelebi](assets/banners/hero-banner.jpg)

# Computer Architecture Lab

I built these seven **Logisim-evolution** projects to explore how a processor adds numbers, selects a register and moves data. Start with two gates or jump straight to the [four-bit adder](docs/ripple_carry_adder_4bit/README.md) to see how a carry crosses three bit positions.

[Arithmetic](#arithmetic) · [Decoding and encoding](#decoding-and-encoding) · [Data routing](#data-routing) · [Run the circuits](#run-the-circuits) · [Roadmap](#roadmap)

Select a picture to open its guide. Each guide pairs a worked example with the circuit file and instructions for reproducing the result.

## Arithmetic

### 01 · Half Adder

[![Two high inputs give Sum 0 and Carry 1.](assets/illustrations/half-adder.jpg)](docs/half_adder/README.md)

Why does adding two ones leave a zero in the sum column? The answer needs two bits. XOR gives the low bit and AND gives the carry.

[Project guide](docs/half_adder/README.md) · [Logisim source](half_adder.circ)

### 02 · Full Adder

[![Adding 1, 0 and carry-in 1 produces binary 10.](assets/illustrations/full-adder.jpg)](docs/full_adder/README.md)

Two half adders let each column accept a carry from its neighbor. An OR gate combines their carry outputs.

[Project guide](docs/full_adder/README.md) · [Logisim source](full_adder.circ)

### 03 · 4-bit Ripple Carry Adder

[![Adding 0111 and 0001 carries through three stages to produce 1000.](assets/illustrations/ripple-carry-adder.jpg)](docs/ripple_carry_adder_4bit/README.md)

Follow **7 + 1** through four full adders. The first column generates a carry, the next two pass it on, and the last turns it into the leading 1.

[Project guide](docs/ripple_carry_adder_4bit/README.md) · [Logisim source](ripple_carry_adder_4bit.circ)

## Decoding and encoding

### 04 · Decoder System

[![An enabled decoder selects D5 for address 101.](assets/illustrations/decoder.jpg)](docs/decoder_systems/README.md)

Repeat the same address with the enable pin low. A decoder can select one register or leave the whole bank idle.

[Project guide](docs/decoder_systems/README.md) · [Logisim source](decoder_systems.circ)

### 05 · Encoder & Priority Encoder

[![D5 encodes as 101. With D2, D5 and D7 active, D7 wins and produces 111.](assets/illustrations/encoder.jpg)](docs/encoder_systems/README.md)

Compare a single request with three simultaneous requests. A priority encoder picks one winner, just as an interrupt controller might.

[Project guide](docs/encoder_systems/README.md) · [Logisim source](encoder_systems.circ)

## Data routing

### 06 · Multiplexer System

[![Select 10 reads I2 and sends its high bit to Y.](assets/illustrations/multiplexer.jpg)](docs/multiplexer_systems/README.md)

Choose which source reaches a shared output. A CPU uses the same idea to select a register value or an immediate operand.

[Project guide](docs/multiplexer_systems/README.md) · [Logisim source](multiplexer_systems.circ)

### 07a · Demultiplexer

[![Select 10 sends the high input to Y2 alone.](assets/illustrations/demultiplexer.jpg)](docs/demultiplexer_systems/README.md)

Keep the input high and change the destination. Only the selected output receives the bit.

[Project guide](docs/demultiplexer_systems/README.md) · [Logisim source](demultiplexer_systems.circ)

### 07b · Three-State Buffer

[![An enabled buffer drives 0 or 1. A disabled buffer releases its output.](assets/illustrations/three-state-gate.jpg)](docs/demultiplexer_systems/README.md#three-state-logic)

Compare driving a zero with releasing a line. The distinction matters whenever more than one device can use a wire.

[Buffer guide](docs/demultiplexer_systems/README.md#three-state-logic) · [Logisim source](demultiplexer_systems.circ)

## Run the circuits

1. Download the repository with **Code → Download ZIP** and extract it, or clone it.

   ```sh
   git clone https://github.com/metehancelebi0/Computer-Architecture-Lab.git
   ```

2. In **Logisim-evolution 5.1.0**, open a `.circ` file from the repository root. Keep all three adder files together. The ripple carry adder loads the full adder, which loads the half adder.
3. Double-click a circuit in the project tree. Use the **Poke** tool to toggle an input. The multiplexer file opens on an empty `main` canvas, so choose `MUX_4to1` to start.

**A quick check.** Open `Ripple_Carry_Adder_Testbench` in the [ripple carry project](ripple_carry_adder_4bit.circ). Set `A = 1111`, `B = 0000` and `Cin = 1`. The four sum bits wrap to `0000` and `Cout` becomes `1`. The testbench compares both outputs with Logisim’s built-in adder. Look for `PASS = 1`.

## Roadmap

![Digital logic in progress. Sequential logic, CPU and cache, memory management, storage and DMA are planned.](assets/roadmap/roadmap.jpg)

| Stage | Scope | Status |
| --- | --- | --- |
| Digital logic | Arithmetic, decoding, encoding and routing | Seven projects available |
| Digital logic extensions | Comparator, adder-subtractor, mini ALU, encoder–decoder integration and shared bus | Planned |
| Sequential logic | Latches, flip-flops, registers, counters, finite state machines and memory | Planned |
| CPU and cache | Instruction execution, hit and miss counters, locality tests | Planned |
| Memory management | Page table, TLB, access permissions and faults | Planned |
| Storage and DMA | Sector transfers and controller timing | Planned |

## Repository layout

The root holds the Logisim sources. [Project guides](docs/) contain the interfaces, expected outputs and verification notes. The [signal diagrams](assets/diagrams/) trace specific input values. The Gemini illustrations show the concepts, with simplified hardware and decorative board traces. Use the circuit files for exact wiring.

**Metehan Çelebi** · [GitHub](https://github.com/metehancelebi0)
