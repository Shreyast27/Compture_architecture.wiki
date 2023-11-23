# MIPS Instruction Formats
* All MIPS instructions are encoded in binary.
* They are 32 bits long.

  Example:
>             001000 10011010100000000000000100
>             000010 00000000000000000100000001
>             000000 10001100101000000000100000
>             100011 10011010000000000000100000
>             000100 01000000000000000000000101
* All instructions have an opcode (or op) that specifies the operation (first 6 bits).
* There are three instruction categories: 
  1. I-format 
  2. J-format
  3. R-format


## MIPS Register Set

Symbolic Name | Number | Usage
-- | -- | --
zero | 0 | Constant 0
at | 1 | Reserved for the assembler
v0 - v1 | 2 - 3 | Result Registers
a0 - a3 | 4 - 7 | Argument Registers 1 · · · 4
t0 - t9 | 8 - 15, 24 - 25 | Temporary Registers 0 · · · 9
s0 - s7 | 16 - 23 | Saved Registers 0 · · · 7
k0 - k1 | 26 - 27 | Kernel Registers 0 · · · 1
gp | 28 | Global Data Pointer.
sp | 29 | Stack Pointer
fp | 30 | Frame Pointer
ra | 31 | Return Address




## 1. I-format 





## 2. J-format 








## 3. R-format 

* R-format instructions in MIPS are used when all the data values used by the instruction are located in registers. They are identified by an opcode of 0, and are differentiated by their function values. 
* The format for R-type instructions is: OP, rd, rs, rt, shamt, funct
   * R-type instructions contain 6 fields: 
   * Funct: A 6 bit function code that identifies the specific R-format instruction
   * Shamt: A 5 bit shift amount
   * Rd: A 5 bit register destination
   * Rt: A 5 bit 2nd register operand
   * Rs: A 5 bit 1st register operand
   * Opcode: A 6 bit operation code that is always zero

**Example**
1. add $s0, $s1, $s2 (registers 16, 17, 18)

![rformat drawio](https://github.com/Shreyast27/Computer-architecture/assets/126799964/0e2eebce-9d47-442a-b34a-44115c4667ed)

### Representation in 3 different level
![Untitled Diagram drawio](https://github.com/Shreyast27/Computer-architecture/assets/126799964/f16494ab-4228-40f2-99aa-309560120c20)



