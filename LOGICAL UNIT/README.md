

# Boolean Logic

## 1. Introduction

Boolean Logic is a branch of mathematics introduced by George Boole that deals with binary values and logical operations.

Unlike traditional algebra, Boolean Logic operates using only two values:

- 0 — False / LOW / OFF
- 1 — True / HIGH / ON

Boolean Logic forms the mathematical foundation of digital electronics, computer architecture, processors, memory systems, and programming.

---

## 2. Boolean Variables

A Boolean variable can hold only one of two possible values.

Example:

A = 0
B = 1

Boolean variables are generally represented using uppercase letters such as A, B, C, and D.

---

## 3. Fundamental Logic Gates

Logic gates are the fundamental building blocks of digital circuits. They accept binary inputs and produce a binary output based on a logical operation.

### 3.1 NOT Gate

The NOT gate reverses the input value. It is also known as an inverter.

Boolean Expression:

Y = A'

Truth Table:

| A | Y |
|---|---|
| 0 | 1 |
| 1 | 0 |

### 3.2 AND Gate

The AND gate produces an output of 1 only when all inputs are 1.

Boolean Expression:

Y = A · B

Truth Table:

| A | B | Y |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 1 |

### 3.3 OR Gate

The OR gate produces an output of 1 when at least one input is 1.

Boolean Expression:

Y = A + B

Truth Table:

| A | B | Y |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 1 |

---

## 4. Derived Logic Gates

### 4.1 NAND Gate

The NAND gate is the complement of the AND gate.

Boolean Expression:

Y = (A · B)'

Truth Table:

| A | B | Y |
|---|---|---|
| 0 | 0 | 1 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |

### 4.2 NOR Gate

The NOR gate is the complement of the OR gate.

Boolean Expression:

Y = (A + B)'

Truth Table:

| A | B | Y |
|---|---|---|
| 0 | 0 | 1 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 0 |

### 4.3 XOR Gate

The Exclusive OR gate produces an output of 1 when its two inputs are different.

Boolean Expression:

Y = A ⊕ B

Y = A'B + AB'

Truth Table:

| A | B | Y |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |

### 4.4 XNOR Gate

The Exclusive NOR gate produces an output of 1 when its two inputs are identical.

Boolean Expression:

Y = (A ⊕ B)'

Y = AB + A'B'

Truth Table:

| A | B | Y |
|---|---|---|
| 0 | 0 | 1 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 1 |

---

## 5. Combined Truth Table

| A | B | AND | OR | NAND | NOR | XOR | XNOR |
|---|---|-----|----|------|-----|-----|------|
| 0 | 0 |  0  | 0  |  1   |  1  |  0  |  1   |
| 0 | 1 |  0  | 1  |  1   |  0  |  1  |  0   |
| 1 | 0 |  0  | 1  |  1   |  0  |  1  |  0   |
| 1 | 1 |  1  | 1  |  0   |  0  |  0  |  1   |

---

## 6. Laws of Boolean Algebra

Boolean algebra provides mathematical rules for manipulating and simplifying logical expressions.

### 6.1 Identity Law

- A + 0 = A
- A · 1 = A

### 6.2 Domination Law

- A + 1 = 1
- A · 0 = 0

### 6.3 Idempotent Law

- A + A = A
- A · A = A

### 6.4 Complement Law

- A + A' = 1
- A · A' = 0

### 6.5 Double Negation Law

- (A')' = A

### 6.6 Commutative Law

- A + B = B + A
- AB = BA

### 6.7 Associative Law

- (A + B) + C = A + (B + C)
- (AB)C = A(BC)

### 6.8 Distributive Law

- A(B + C) = AB + AC
- A + BC = (A + B)(A + C)

### 6.9 Absorption Law

- A + AB = A
- A(A + B) = A

### 6.10 Complement of Constants

- 0' = 1
- 1' = 0

---

## 7. De Morgan's Theorems

De Morgan's theorems allow logical expressions to be transformed between AND and OR operations.

### First Theorem

(AB)' = A' + B'

The complement of an AND operation is equal to the OR operation of the complemented inputs.

### Second Theorem

(A + B)' = A'B'

The complement of an OR operation is equal to the AND operation of the complemented inputs.

### Applications

- Boolean expression simplification
- Logic gate conversion
- Digital circuit optimization
- NAND and NOR implementations

---

## 8. Universal Logic Gates

NAND and NOR are called universal gates because any Boolean function can be implemented using only NAND gates or only NOR gates.

### 8.1 Implementing NOT Using NAND

NOT(A) = NAND(A, A)

### 8.2 Implementing AND Using NAND

X = NAND(A, B)

AND(A, B) = NAND(X, X)

### 8.3 Implementing OR Using NAND

X = NAND(A, A)

Y = NAND(B, B)

OR(A, B) = NAND(X, Y)

### 8.4 Implementing XOR Using NAND

P = NAND(A, B)

Q = NAND(A, P)

R = NAND(B, P)

XOR(A, B) = NAND(Q, R)

### 8.5 Implementing NOT Using NOR

NOT(A) = NOR(A, A)

### 8.6 Implementing OR Using NOR

X = NOR(A, B)

OR(A, B) = NOR(X, X)

### 8.7 Implementing AND Using NOR

X = NOR(A, A)

Y = NOR(B, B)

AND(A, B) = NOR(X, Y)

Universal gates demonstrate that complex digital systems can be constructed using a single type of logic gate.

---

## 9. Boolean Functions

A Boolean function is a mathematical expression that accepts Boolean inputs and produces a Boolean output.

Example:

F(A, B, C) = AB + C'

A Boolean function can be represented using:

- Boolean expressions
- Truth tables
- Logic circuits
- Hardware Description Languages

For n Boolean variables:

Number of possible input combinations = 2^n

Number of possible Boolean functions = 2^(2^n)

| Variables | Input Combinations | Boolean Functions |
|-----------|--------------------|-------------------|
| 1 | 2 | 4 |
| 2 | 4 | 16 |
| 3 | 8 | 256 |
| 4 | 16 | 65,536 |

---

## 10. Sum of Products (SOP)

SOP is a Boolean expression consisting of multiple AND terms connected through OR operations.

Example:

F = A'B + AB'

Canonical SOP contains every input variable in each product term.

A minterm corresponds to an input combination for which the function evaluates to 1.

Example:

F(A, B) = Σm(1, 2)

---

## 11. Product of Sums (POS)

POS is a Boolean expression consisting of multiple OR terms connected through AND operations.

Example:

F = (A + B)(A' + B')

Canonical POS contains every input variable in each sum term.

A maxterm corresponds to an input combination for which the function evaluates to 0.

Example:

F(A, B) = ΠM(0, 3)

---

## 12. Boolean Expression Simplification

Simplification reduces the complexity of a Boolean expression and can reduce the hardware required to implement it.

Example:

F = AB + AB'

Taking A as a common factor:

F = A(B + B')

Using the complement law:

F = A · 1

Therefore:

F = A

### Simplification Techniques

- Boolean algebra laws
- De Morgan's theorems
- Karnaugh Maps (K-Maps)
- Quine-McCluskey algorithm

### Advantages

- Reduced gate count
- Reduced circuit complexity
- Potentially lower power consumption
- Potentially lower propagation delay
- Reduced manufacturing cost

---

## 13. Karnaugh Maps

A Karnaugh Map is a graphical method used to simplify Boolean expressions.

K-Maps arrange truth table values using Gray code ordering so that adjacent cells differ by only one variable.

### Grouping Rules

- Groups must contain powers of two cells.
- Valid group sizes include 1, 2, 4, 8, and 16.
- Groups must be rectangular.
- Groups may overlap.
- Groups may wrap around the edges.
- Form the largest valid groups possible.
- Group 1s for SOP simplification.
- Group 0s for POS simplification.

---

## 14. Multiplexer (MUX)

A multiplexer selects one of multiple input signals and forwards it to a single output.

A 2-to-1 multiplexer consists of:

- Input A
- Input B
- Selection input S
- Output Y

Boolean Expression:

Y = AS' + BS

| Selection | Output |
|-----------|--------|
| 0 | A |
| 1 | B |

Applications:

- Data routing
- Processor datapaths
- Register selection
- ALU operation selection

---

## 15. Demultiplexer (DMUX)

A demultiplexer receives a single input and routes it to one of multiple outputs based on a selection signal.

For a 1-to-2 demultiplexer:

Y0 = AS'

Y1 = AS

| Selection | Y0 | Y1 |
|-----------|----|----|
| 0 | A | 0 |
| 1 | 0 | A |

Applications:

- Memory addressing
- Signal distribution
- Data routing
- Device selection

---

## 16. Multi-Bit Logic Gates

Logic gates can be extended to operate on multiple bits simultaneously.

For example, a 16-bit AND gate performs an independent AND operation on each corresponding pair of input bits.

Applications:

- NOT16
- AND16
- OR16
- XOR16
- MUX16

Multi-bit gates are essential for processing binary words inside a computer.

---

## 17. Combinational and Sequential Logic

### Combinational Logic

The output depends only on the current inputs.

Examples:

- Logic gates
- Multiplexers
- Demultiplexers
- Adders
- Decoders
- Encoders

### Sequential Logic

The output depends on the current inputs and the previously stored state.

Examples:

- Latches
- Flip-flops
- Registers
- Counters
- Memory circuits

Sequential logic introduces the concept of state into digital systems.

---

## 18. Boolean Logic in Programming

Boolean operations are extensively used in programming languages.

| Operation | C/C++ Logical Operator | Bitwise Operator |
|-----------|------------------------|------------------|
| AND | && | & |
| OR | Double vertical bar | Vertical bar |
| NOT | ! | ~ |
| XOR | Not directly available | ^ |

Example in C++:

```cpp
#include <iostream>
using namespace std;

int main() {
    bool A = true;
    bool B = false;

    cout << "AND: " << (A && B) << endl;
    cout << "OR: " << (A || B) << endl;
    cout << "NOT: " << (!A) << endl;
    cout << "XOR: " << (A != B) << endl;

    return 0;
}
```

Logical operators evaluate truth values, while bitwise operators operate on individual bits.

---

## 19. Applications of Boolean Logic

Boolean Logic is used in:

- Digital electronics
- Computer architecture
- Central Processing Units
- Arithmetic Logic Units
- Memory systems
- Embedded systems
- Operating systems
- Computer programming
- Database query processing
- Networking
- Hardware design
- Control systems

---

## 20. Hardware Implementation Roadmap

The following components represent the foundational hardware implementation sequence:

- [ ] NAND Gate
- [ ] NOT Gate
- [ ] AND Gate
- [ ] OR Gate
- [ ] NOR Gate
- [ ] XOR Gate
- [ ] XNOR Gate
- [ ] Multiplexer
- [ ] Demultiplexer
- [ ] NOT16
- [ ] AND16
- [ ] OR16
- [ ] MUX16
- [ ] OR8Way
- [ ] MUX4Way16
- [ ] MUX8Way16
- [ ] DMUX4Way
- [ ] DMUX8Way

Each component should be independently implemented, simulated, and tested against its expected Boolean behavior.

---

## 21. Computer Architecture Roadmap

Boolean Logic
      |
      v
Logic Gates
      |
      v
Combinational Circuits
      |
      v
Boolean Arithmetic
      |
      v
Arithmetic Logic Unit
      |
      v
Sequential Logic
      |
      v
Registers and Memory
      |
      v
Central Processing Unit
      |
      v
Complete Computer Architecture

---

## 22. Learning Objectives

- Understand binary representation.
- Understand fundamental and derived logic gates.
- Construct and interpret truth tables.
- Apply Boolean algebra laws.
- Apply De Morgan's theorems.
- Simplify Boolean expressions.
- Implement logic gates using universal gates.
- Design combinational circuits.
- Understand the foundations of computer hardware.

---

## 23. References

- Nand2Tetris — The Elements of Computing Systems
- Digital Design — M. Morris Mano
- Computer Organization and Architecture — William Stallings
- Digital Fundamentals — Thomas L. Floyd

---

## Conclusion

Boolean Logic is the foundation upon which modern digital computers are constructed.

Starting with simple binary operations and elementary logic gates, increasingly complex circuits can be developed to perform arithmetic, store information, execute instructions, and ultimately construct a programmable computer.

Understanding Boolean Logic is the first step toward understanding how computers work from the hardware level.
