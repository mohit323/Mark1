
# Logic Gates

## 1. Introduction

Logic gates are the fundamental building blocks of digital electronic circuits. They perform logical operations on one or more binary inputs and produce a binary output.

Logic gates operate using two logical states:

- 0 — LOW / False / OFF
- 1 — HIGH / True / ON

Complex computer systems are constructed by combining simple logic gates into increasingly sophisticated circuits.

---

## 2. Classification of Logic Gates

### Basic Gates

- AND Gate
- OR Gate
- NOT Gate

### Universal Gates

- NAND Gate
- NOR Gate

### Exclusive Gates

- XOR Gate
- XNOR Gate

---

## 3. NOT Gate

The NOT gate accepts a single input and produces its complement. It is also known as an inverter.

### Boolean Expression

Y = A'

### Truth Table

| Input A | Output Y |
|---------|----------|
| 0 | 1 |
| 1 | 0 |

### Applications

- Signal inversion
- Complement generation
- Control circuits
- Digital arithmetic

---

## 4. AND Gate

The AND gate produces a HIGH output only when all its inputs are HIGH.

### Boolean Expression

Y = A · B

### Truth Table

| A | B | Y |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 1 |

### Applications

- Conditional operations
- Enable circuits
- Bit masking
- Control units

---

## 5. OR Gate

The OR gate produces a HIGH output when at least one input is HIGH.

### Boolean Expression

Y = A + B

### Truth Table

| A | B | Y |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 1 |

### Applications

- Interrupt handling
- Signal combination
- Control systems
- Decision-making circuits

---

## 6. NAND Gate

The NAND gate is the complement of the AND gate.

Its output is LOW only when all inputs are HIGH.

### Boolean Expression

Y = (A · B)'

### Truth Table

| A | B | Y |
|---|---|---|
| 0 | 0 | 1 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |

### Applications

- Universal logic implementation
- Memory circuits
- Processor construction
- Digital circuit design

NAND is a universal gate because every Boolean function can be implemented using NAND gates alone.

---

## 7. NOR Gate

The NOR gate is the complement of the OR gate.

Its output is HIGH only when all inputs are LOW.

### Boolean Expression

Y = (A + B)'

### Truth Table

| A | B | Y |
|---|---|---|
| 0 | 0 | 1 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 0 |

### Applications

- Universal logic implementation
- Latches
- Control circuits
- Memory systems

NOR is also a universal gate.

---

## 8. XOR Gate

The Exclusive OR gate produces a HIGH output when its two inputs are different.

### Boolean Expression

Y = A ⊕ B

Y = A'B + AB'

### Truth Table

| A | B | Y |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |

### Applications

- Binary addition
- Parity generation
- Error detection
- Bit manipulation
- Cryptography

---

## 9. XNOR Gate

The Exclusive NOR gate is the complement of the XOR gate.

It produces a HIGH output when its two inputs are identical.

### Boolean Expression

Y = (A ⊕ B)'

Y = AB + A'B'

### Truth Table

| A | B | Y |
|---|---|---|
| 0 | 0 | 1 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 1 |

### Applications

- Equality checking
- Digital comparators
- Error detection
- Pattern matching

---

## 10. Buffer Gate

A buffer produces an output identical to its input.

### Boolean Expression

Y = A

### Truth Table

| A | Y |
|---|---|
| 0 | 0 |
| 1 | 1 |

### Applications

- Signal strengthening
- Electrical isolation between circuit stages
- Increasing driving capability

---

## 11. Combined Truth Table

| A | B | AND | OR | NAND | NOR | XOR | XNOR |
|---|---|-----|----|------|-----|-----|------|
| 0 | 0 | 0 | 0 | 1 | 1 | 0 | 1 |
| 0 | 1 | 0 | 1 | 1 | 0 | 1 | 0 |
| 1 | 0 | 0 | 1 | 1 | 0 | 1 | 0 |
| 1 | 1 | 1 | 1 | 0 | 0 | 0 | 1 |

---

## 12. Universal Gate Implementation

Universal gates allow any Boolean function to be constructed using a single type of logic gate.

### 12.1 NOT Using NAND

Y = NAND(A, A)

Required NAND gates: 1

### 12.2 AND Using NAND

X = NAND(A, B)

Y = NAND(X, X)

Required NAND gates: 2

### 12.3 OR Using NAND

X = NAND(A, A)

Z = NAND(B, B)

Y = NAND(X, Z)

Required NAND gates: 3

### 12.4 NOR Using NAND

X = NAND(A, A)

Z = NAND(B, B)

P = NAND(X, Z)

Y = NAND(P, P)

Required NAND gates: 4

### 12.5 XOR Using NAND

P = NAND(A, B)

Q = NAND(A, P)

R = NAND(B, P)

Y = NAND(Q, R)

Required NAND gates: 4

### 12.6 XNOR Using NAND

P = NAND(A, B)

Q = NAND(A, P)

R = NAND(B, P)

S = NAND(Q, R)

Y = NAND(S, S)

Required NAND gates: 5

---

## 13. Implementation Using NOR Gates

### NOT Using NOR

Y = NOR(A, A)

### OR Using NOR

X = NOR(A, B)

Y = NOR(X, X)

### AND Using NOR

X = NOR(A, A)

Z = NOR(B, B)

Y = NOR(X, Z)

---

## 14. NAND-Based Gate Construction Summary

| Logic Gate | NAND Gates Used |
|------------|-----------------|
| NOT | 1 |
| AND | 2 |
| OR | 3 |
| NOR | 4 |
| XOR | 4 |
| XNOR | 5 |

These counts correspond to the two-input NAND implementations described above.

---

## 15. Multi-Input Logic Gates

Logic gates can accept more than two inputs.

### Three-Input AND

Y = A · B · C

### Three-Input OR

Y = A + B + C

### Three-Input NAND

Y = (A · B · C)'

### Three-Input NOR

Y = (A + B + C)'

For n input variables, a complete truth table contains 2^n input combinations.

---

## 16. Multi-Bit Logic Gates

Multi-bit logic gates perform operations on multiple bits in parallel.

### Example: 4-Bit AND

Input A = 1011

Input B = 1101

Output  = 1001

Each corresponding pair of bits is processed independently.

### Common Multi-Bit Components

- NOT8
- NOT16
- AND8
- AND16
- OR8
- OR16
- XOR8
- XOR16
- MUX16

Multi-bit gates are used extensively in processor datapaths and arithmetic logic units.

---

## 17. Multiplexer (MUX)

A multiplexer selects one input from multiple inputs based on a selection signal.

### 2-to-1 Multiplexer

Inputs:

- A
- B
- S — Selection input

Output:

Y = AS' + BS

### Selection Table

| S | Output |
|---|--------|
| 0 | A |
| 1 | B |

### Applications

- Data selection
- Register selection
- Processor datapaths
- ALU operation selection

---

## 18. Demultiplexer (DMUX)

A demultiplexer routes a single input to one of multiple outputs based on a selection signal.

### Boolean Expressions

Y0 = AS'

Y1 = AS

### Selection Table

| S | Y0 | Y1 |
|---|----|----|
| 0 | A | 0 |
| 1 | 0 | A |

### Applications

- Data distribution
- Memory selection
- Device addressing
- Control circuits

---

## 19. Hardware Description Language (HDL)

Hardware Description Languages are used to describe, construct, and simulate digital circuits.

The following examples use Nand2Tetris HDL syntax.

### NOT Gate

```hdl
CHIP Not {
    IN in;
    OUT out;

    PARTS:
    Nand(a=in, b=in, out=out);
}
```

### AND Gate

```hdl
CHIP And {
    IN a, b;
    OUT out;

    PARTS:
    Nand(a=a, b=b, out=n1);
    Nand(a=n1, b=n1, out=out);
}
```

### OR Gate

```hdl
CHIP Or {
    IN a, b;
    OUT out;

    PARTS:
    Nand(a=a, b=a, out=n1);
    Nand(a=b, b=b, out=n2);
    Nand(a=n1, b=n2, out=out);
}
```

### XOR Gate

```hdl
CHIP Xor {
    IN a, b;
    OUT out;

    PARTS:
    Nand(a=a, b=b, out=n1);
    Nand(a=a, b=n1, out=n2);
    Nand(a=b, b=n1, out=n3);
    Nand(a=n2, b=n3, out=out);
}
```

---

## 20. Physical Characteristics of Logic Gates

Real-world logic gates have electrical and timing limitations.

### Propagation Delay

The time required for a change in input to produce a corresponding change in output.

### Fan-In

The number of inputs accepted by a logic gate.

### Fan-Out

The number of compatible gate inputs that an output can reliably drive.

### Power Consumption

The electrical power consumed during circuit operation.

### Noise Margin

The amount of unwanted electrical noise a circuit can tolerate without interpreting a logical value incorrectly.

### Logic Levels

Voltage ranges used to represent logical HIGH and LOW states.

---

## 21. Logic Gate Technologies

Logic gates can be physically implemented using different electronic technologies.

- RTL — Resistor-Transistor Logic
- DTL — Diode-Transistor Logic
- TTL — Transistor-Transistor Logic
- CMOS — Complementary Metal-Oxide-Semiconductor
- ECL — Emitter-Coupled Logic

CMOS is widely used in modern processors and integrated circuits because of its scalability and low static power consumption.

---

## 22. Testing and Verification

Every logic gate must be verified against its expected truth table.

### Testing Procedure

1. Identify all possible input combinations.
2. Apply each input combination.
3. Record the generated output.
4. Compare it with the expected output.
5. Identify and correct implementation errors.
6. Repeat testing until all combinations pass.

For a gate with n inputs:

Total test combinations = 2^n

Exhaustive truth table testing verifies the logical behavior of small combinational circuits, but does not verify physical timing or electrical characteristics.

---

## 23. Implementation Checklist

### Fundamental Gates

- [ ] NAND
- [ ] NOT
- [ ] AND
- [ ] OR
- [ ] NOR
- [ ] XOR
- [ ] XNOR

### Data Routing Components

- [ ] MUX
- [ ] DMUX
- [ ] MUX4Way16
- [ ] MUX8Way16
- [ ] DMUX4Way
- [ ] DMUX8Way

### Multi-Bit Components

- [ ] NOT16
- [ ] AND16
- [ ] OR16
- [ ] XOR16
- [ ] MUX16
- [ ] OR8Way

---

## 24. Applications of Logic Gates

- Arithmetic Logic Units
- Central Processing Units
- Registers
- Memory systems
- Binary adders
- Binary subtractors
- Multiplexers
- Demultiplexers
- Encoders
- Decoders
- Digital comparators
- Counters
- Embedded systems
- Control units
- Graphics processing units

---

## 25. Role in MARK-1 Architecture

Logic gates represent the foundational hardware abstraction of the MARK-1 computer.

The initial objective is to construct reusable and independently verified hardware components from elementary NAND gates.

### Hardware Abstraction Hierarchy

Transistors
    |
    v
NAND Gate
    |
    v
Fundamental Logic Gates
    |
    v
Multi-Bit Logic Components
    |
    v
Combinational Circuits
    |
    v
Arithmetic Circuits
    |
    v
Arithmetic Logic Unit
    |
    v
Processor Datapath
    |
    v
Complete Computer System

Sequential circuits and memory components will introduce state into the architecture at later stages.

---

## 26. Design Principles

- Modularity
- Correctness
- Reusability
- Hardware abstraction
- Independent component testing
- Minimal unnecessary circuit complexity
- Clear documentation
- Incremental system construction

---

## 27. Learning Outcomes

- Understand the operation of fundamental logic gates.
- Construct and interpret truth tables.
- Implement logic gates using NAND and NOR.
- Understand multi-input and multi-bit gates.
- Design multiplexers and demultiplexers.
- Implement digital circuits using HDL.
- Verify hardware components through simulation.
- Understand the hardware foundation of computer architecture.

---

## 28. References

- Nand2Tetris — The Elements of Computing Systems
- Digital Design — M. Morris Mano
- Digital Fundamentals — Thomas L. Floyd
- Computer Organization and Architecture — William Stallings

---

## Conclusion

Logic gates are the fundamental computational components of digital computers.

By combining elementary gates, complex circuits capable of arithmetic, decision-making, data routing, and information storage can be constructed.

The implementation and verification of these components establish the foundation for the development of the MARK-1 computer architecture.

