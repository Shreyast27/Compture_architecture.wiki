# INTRODUCTION











# MIPS Instruction Formats
* All MIPS instructions are encoded in binary.
* They are 32 bits long.

  Example:
>             001000 10011010100000000000000100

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
* I-format (Immediate-format) instructions in MIPS architecture are primarily designed for operations that involve immediate values (constants) and 
  memory access with offsets.
* It has  2 registers and a constant value immediately present in the instruction.

### Structure of I-Format Instructions:
![new1](https://github.com/Shreyast27/Computer-architecture/assets/126143349/1bc7ba45-f182-4a6f-9fbf-9f65c948b862)

The I-format instructions in MIPS consist of the following components:

1. Opcode (Operation Code): Specifies the operation to be performed.
2. Source Register (rs): Indicates the source register for the operation.
3. Destination Register (rt): Specifies the destination register for storing results.
4. Immediate Value (16 bits): Represents the immediate value or constant used in the operation.

### Advantages : 

* Memory Access: Specifically for accessing memory by using immediate values as offsets to load or store data.
* Simpler Arithmetic with Constants: Convenient for simpler arithmetic operations that include constants along with register values.

### Examples : addi $t2, $s3, 4


![i format](https://github.com/Shreyast27/Computer-architecture/assets/126143349/8e954579-a513-4020-9ad0-19b810edb32c)









## 2. J-format 
* The J format is often used for jump or branch instructions, which involve changing the program counter to jump to a different instruction.
* since the addressess are large in J format it has the most space for an immediate value compared to other formats. i.e 26 bits are allocated for immediate value, which is got by discarding the higher-order 4 bits and lower-order 2 bits(which will always be 00 since addresses are multiples of 4)of the 32bit address value.

J instructions have the following machine-code format:
                        opcode (address)

opcode:The 6 bit opcode corresponding to the particular jump command.
address:A 26-bit shortened address of the destination.

Example: jump to target address 1000
           
         J 1000

![j format](https://github.com/Shreyast27/Computer-architecture/assets/109361156/23bdb7f3-1654-40ec-99b9-0de0bb713c32)

## 3. R-format 

* R-format instructions in MIPS are used when all the data values used by the instruction are located in registers. They are identified by an opcode of 0, and are differentiated by their function values. 
* The format for R-type instructions is: OP, rd, rs, rt, shamt, funct
   * Opcode: A 6 bit operation code that is always zero
   * Funct: A 6 bit function code that identifies the specific R-format instruction
   * Shamt: A 5 bit shift amount
   * Rd: A 5 bit register destination
   * Rt: A 5 bit 2nd register operand
   * Rs: A 5 bit 1st register operand


**Example**
1. add $s0, $s1, $s2 (registers 16, 17, 18)

![rformat (1)](https://github.com/Shreyast27/Computer-architecture/assets/126799964/ba49e901-4a54-45bf-8e30-324dc381ee23)


### Representation in 3 different level
![Untitled Diagram drawio](https://github.com/Shreyast27/Computer-architecture/assets/126799964/f16494ab-4228-40f2-99aa-309560120c20)


# Mips Instruction Set
## 1.Arithmetic Instructions

Instruction |  Example| Meaning  
-- | -- | -- 
add | add  $1, $2, $3 | $1=$2+$3 
subtract | sub $1 , $2, $3 | $1=$2-$3 
add immediate | addi $1, $2, 100 | $1=$2+100 
add unsigned | addu $1,$2,$3 | $1=$2+$3 
subtract unsigned | subu $1,$2,$3 | $1=$2-$3 
Multiply | mult $2,$3 | $hi,$low=$2*$3 
Divide | div $2,$3 | $hi,$low=$2/$3 

## 2.Logical Instructions
Instruction |  Example| Meaning  
-- | -- | -- 
and | and  $1, $2, $3 | $1=$2&$3 
or | or $1, $2, $3 | $1=$2 | $3 
and immediate | andi $1, $2, 100 | $1=$2&100 
shift left logical | sll $1,$2,10 | $1=$2<<10
shift right logical | srl $1,$2,10  | $1=$2>>10 



