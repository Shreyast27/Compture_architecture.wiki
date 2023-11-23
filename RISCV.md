# Levels of Representation

<img width="645" alt="image" src="https://github.com/Shreyast27/Computer-architecture/assets/102989131/06415787-47a6-45b9-9831-8d547e91c8d8">

# Instructions
RISCV instructions are each 1 word = 4 bytes = 32bits

<img src="https://github.com/Shreyast27/Computer-architecture/assets/102989131/721f8f38-b561-44e6-80b6-94bfc3852edc" width=400>

## Base Instruction Format
There are 4 core instruction formats **(R/I/S/U)**, all are fixed 32 bit length and aligned to 4byte boundary in memory.

![image](https://github.com/Shreyast27/Computer-architecture/assets/102989131/ef53d220-8760-47f3-bbc2-280982b8ddf0)

* Every assembly language code is represented as patterns of 32 0's and 1's
* All instructions are of same size because of regularity
* Ideally we can have 1 instruction type, but some need more or less registers, so different types

### R - Type

3 register operands
* 2 source registers rs1, rs2
* 1 destination register rd

Other Fields
* opcode, funct7, funct3

The function (7 bits and 3 bits respectively) with opcode tells computer what operation to perform.

<img src="https://github.com/Shreyast27/Computer-architecture/assets/102989131/7e28b074-0bc7-49c3-a65c-f6a05523d1e9" width=700>

**R Format Example**

(Assembly code)

add $a1, $a2, $a3

(Field values in decimal)
|**funct7**| **rs2**| **rs1**| **funct3**| **rd**| **opcode**|
|:--------|:-------|:-------|:-------|:-------|:-------|
0|7|6|0|5|51

(Field values in binary)
|**funct7**| **rs2**| **rs1**| **funct3**| **rd**| **opcode**|
|:--------|:-------|:-------|:-------|:-------|:-------|
0000000|00111|00110|000|00101|0110011
7 bits|5 bits|5 bits|3 bits|5 bits|7 bits

Now group these binary digits in set of 4 we get:

0000 0000 0111 0011 0000 0010 1011 0011

The equivalent machine code in hexadecimal format will be:

0x 007302b3

### S-Type
3 register operands
* rs1 - base register
* rs2 - value to be stored to memory
* imm - 12 bit 2's complement immediate

Other Fields
* opcode, funct3

The function (3 bits) with opcode tells computer what operation to perform.
<img src="https://github.com/Shreyast27/Computer-architecture/assets/102989131/91be2f03-0f57-448d-af6a-21b01d3d591b" width=700>


### I-Type
* Similar to R-format.
* The key difference between R-format and I-format is that the rs2 and funct7 of R-format is replaced by 12-bit signed immediate i.e., imm[11:0] in I-format.
* Imm[x] bits are always sign extended and generally packed towards leftmost available bits.

![i-format drawio](https://github.com/Shreyast27/Computer-architecture/assets/109354926/2dbedc6f-3de9-45f3-8479-9b06b0e93701)

**opcode (7 bits):** uniquely specifies the instruction 

**rs1 (5 bits):** specifies a register source operand 

**rd (5 bits):** specifies destination register that receives result of computation

**immediate (12):** 12-bit immediate must be extended to 32 bits – always sign-extended to 32-bits before use in an arithmetic operation. We can represent 2^12 different immediates.

**Example:**
* addi x15, x1, -50
* for an addi instruction we have opcode as 0010011 and func3 field as 000.
* X15 is destination register, x1 is source register and -50 represents immediate bits.

![i format example drawio](https://github.com/Shreyast27/Computer-architecture/assets/109354926/ed858dfb-2888-45a7-8b2d-abd9748179e5)

Here -50 in binary form is 110010. Since it is signed number, the remaining bits of immediate field are sign extended(1 is inserted in remaining bit positions).

### U-Type:
* Sometimes the immediate value may extend 12 bits then we cannot use I-format.
* So to deal with this a new format called U-format is introduced.

![u-format drawio](https://github.com/Shreyast27/Computer-architecture/assets/109354926/d42116d2-149a-46f1-b2cd-33c030c715be)

It has 20-bits immediate, one destination register rd and opcode.
Used for two instructions
* **LUI** – Load Upper Immediate
* **AUIPC** – Add Upper Immediate to PC

**LUI:**
* lui writes the upper 20 bits of the destination with the immediate value, and clears the lower 12 bits 
* Together with an addi to set low 12 bits, can create any 32-bit value in a register using two instructions (lui/addi).
**lui x10, 0x87654                                      x10 = 0x87654000 **
**addi x10, x10, 0x321                                  x10 = 0x87654321**

**AUIPC:**
* Adds upper immediate value to PC and places result in destination register 
* Used for PC-relative addressing 
 **Label: auipc x10, 0** – Puts address of label into x10
