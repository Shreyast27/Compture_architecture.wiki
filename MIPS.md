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

### Examples : 

### 1. adding the contents of register with constant value and put it in the temporary register
addi $t2, $s3, 4


![i format](https://github.com/Shreyast27/Computer-architecture/assets/126143349/8e954579-a513-4020-9ad0-19b810edb32c)

### 2. loading the contents of the data from memory to temporary register

lw $t0, 4($s2) 

![load1 (1)](https://github.com/Shreyast27/Computer-architecture/assets/126143349/003dfb98-6a3e-443a-9760-e7a8b0ac23bc)

![load](https://github.com/Shreyast27/Computer-architecture/assets/126143349/f9d8a2b3-a1ce-45ea-8d25-50c851056f07)

### 3. storing the data from temporary register to a memory

sw $t0, 4($s1) 

![store1 (1)](https://github.com/Shreyast27/Computer-architecture/assets/126143349/c4993c81-92f8-4fdd-9fc7-9ddec3e08138)

![store (2)](https://github.com/Shreyast27/Computer-architecture/assets/126143349/289386ff-1e26-4ce6-bdbd-30cdcbee6354)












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
*  3 register operands are used

     * 2 source registers rs1, rs2
     * 1 destination register rd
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

| Instruction         | Example              | Meaning                                   | Explanation                                        |
|---------------------|----------------------|-------------------------------------------|----------------------------------------------------|
| add                 | `add $1, $2, $3`     | $1 = $2 + $3                              | Addition of values in registers $2 and $3           |
| subtract            | `sub $1, $2, $3`     | $1 = $2 - $3                              | Subtraction of value in register $3 from $2        |
| add immediate      | `addi $1, $2, 100`   | $1 = $2 + 100                             | Addition of immediate value 100 to register $2     |
| add unsigned       | `addu $1, $2, $3`    | $1 = $2 + $3                              | Addition of values in registers $2 and $3    |
| subtract unsigned  | `subu $1, $2, $3`    | $1 = $2 - $3                              | Subtraction of values in registers $2 and $3 |
| Multiply           | `mult $2, $3`        | $hi, $lo = $2 * $3 (result in $hi, $lo)   | Multiplies the values in registers $2 and $3 and stores the result in special registers $hi and $lo. The high-order bits go to $hi and the low-order bits to $lo |
| Divide             | `div $2, $3`          | $hi, $lo = $2 / $3 (result in $hi, $lo) | Division of value in $2 by $3, quotient in $lo, remainder in $hi|


## 2.Logical Instructions

| Instruction           | Example             | Meaning                  | Explanation                                            |
|-----------------------|---------------------|--------------------------|--------------------------------------------------------|
| and                   | `and $1, $2, $3`    | $1 = $2 & $3             | Bitwise AND of values in registers $2 and $3, result is stored in register $1     |
| or                    | `or $1, $2, $3`     | $1 = $2 \| $3           | Bitwise OR of values in registers $2 and $3, result is stored in register $1             |
| and immediate        | `andi $1, $2, 100`  | $1 = $2 & 100            | Bitwise AND of value in register $2 and immediate value 100 |
| shift left logical   | `sll $1, $2, 10`    | $1 = $2 << 10           | Logical left shift of the bits in register $2 by 10 positions |
| shift right logical  | `srl $1, $2, 10`    | $1 = $2 >> 10           | Logical right shift of the bits in register $2 by 10 positions |

## 3.Data Transfer

| Instruction              | Example            | Meaning                | Explanation                                               |
|--------------------------|--------------------|------------------------|-----------------------------------------------------------|
| load word (lw)           | `lw $1, 100($2)`   | $1 = Memory[$2 + 100]  | Loads a 32-bit word from memory at the address $2 + 100 into register $1|
| store word (sw)          | `sw $1, 100($2)`   | Memory[$2 + 100] = $1  | Stores the value in register $1 into memory at the address $2 + 100|
| load upper immediate (lui)| `lui $1, 100`      | $1 = 100 * 2^16       | it is used to load a 16-bit immediate value into the upper 16 bits of a 32-bit registerThe immediate value is 100. The immediate value is left-shifted by 16 bits (multiplied by 2^16), The result is stored in register $1, with the lower 16 bits set to zero |
| load address (la)        | `la $1, label`     | $1 = Address of label  | Loads the address of the specified label into register $1    |
| load immediate (li)      | `li $1, 100`       | $1 = 100              | Loads the immediate value (100) into register $1          |
| move (move)              | `move $1, $2`      | $1 = $2               | Moves the value from register $2 into register $1            |


## 4. Conditional Branch
Instruction |Example | Meaning
-- | -- | --
branch on equal | beq $1,$2,100 | if($1==$2) go to PC+4+100
branch on not equal | bne $1,$2,100 | if($1!=$2) go to PC+4+100
branch on greater than | bgt $1,$2,100 | if($1>$2) go to PC+4+100
branch on greater than or equal | bge $1,$2,100 | if($1>=$2) go to PC+4+100
branch on less than | blt $1,$2,100 | if($1<$2) go to PC+4+100
branch on less than or equal | ble $1,$2,100 | if($1<=$2) go to PC+4+100

## 5.Comparision 
Instruction |Example | Meaning
-- | -- | --
set on less than | slt $1,$2,$3 | if($2<$3)$1=1; else $1=0
set on less than immediate | slti $1,$2,100 | if($2<100)$1=1; else $1=0

## 6.Unconditional jump
Instruction |Example | Meaning
-- | -- | --
jump | j 1000 | go to address 1000
jump register | jr $1 | go to address stored in $1
jump and link | jal 1000 | $ra=PC+4; go to address 1000

## 7.system calls
Instruction | Meaning | Example 
-- | -- | --
print_int | Print integer number (32 bit) | $a0 = integer to be printed
print_float | Print floating-point number (32 bit) | $f12 = float to be printed
print_double | Print floating-point number (64 bit) | $f12 = double to be printed
print_string | Print null-terminated character string | $a0 = address of string in memory
read_int | Read integer number from user | -
read_float | Read floating-point number from user | -
read_double | Read double floating-point number from user | -
read_string | Works the same as Standard C Library fgets() function | $a0 = memory address of string input buffer $a1 = length of string buffer (n)
sbrk | Returns the address to a block of memory containing n additional bytes.(Useful for dynamic memory allocation) | $a0 = amount 
exit | Stop program from running | -
print_char | Print character | $a0 = character to be  printed
read_char | Read character from user | -
exit2 | Stops program from running and returns an integer | $a0 = result (integer number)

