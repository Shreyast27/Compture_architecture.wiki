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

add $a1, $a2, $a3

|**funct7**| **rs2**| **rs1**| **funct3**| **rd**| **opcode**|
|:--------|:-------|:-------|:-------|:-------|:-------|
0|7|6|0|5|51




