# Mips Instruction Set
## 1.Arithmetic Instructions

Instruction |  Example| Meaning  |  Comments
-- | -- | -- | --
add | add  $1, $2, $3 | $1=$2+$3 |
subtract | sub $1 , $2, $3 | $1=$2-$3 |
add immediate | addi $1, $2, 100 | $1=$2+100 | "Immediate" means a constant number
add unsigned | addu $1,$2,$3 | $1=$2+$3 | Values are treated as unsigned integers, not two's complement integers
subtract unsigned | subu $1,$2,$3 | $1=$2-$3 | Values are treated as unsigned integers, not two's complement integers
Multiply | mult $2,$3 | $hi,$low=$2*$3 | Upper 32 bits stored in special register hi Lower 32 bits stored in special register lo
Divide | div $2,$3 | $hi,$low=$2/$3 | Remainder stored in special register hi Quotient stored in special register lo


