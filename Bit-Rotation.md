I was confused about the meaning of some of the bit rotation and shifts. Especially those related to the carry flag. Therefore, I have written down an explanation in plain text for each operation. At the moment this is easier for me to understand than the compact notation that is used in most sources. 

## RRA

* Shift register A one byte to the right
* Put the bit in the carry flag on the left end of the register (byte 7).
* Put the byte that fall of the right end (byte 0) into the carry flag

Register A = 11001101 Carry Flag = 0

Shifting A gives: 01100110 + (1 falls of the right end)

After operation

Register A = 01100110 Carry Flag = 1

## RLA

Rotate A right. Old bit 0 to carry flag

* Shift register A one byte to the left
* Put the bit in the carry flag on the right end of the register A (bit 0)
* Put the bit that falls of the left end (byte 7) into the carry flag

## RRCA

Rotate A right. Old bit 0 to Carry flag. 

In this case you don't append the carry flag to register A.

* Put bit 0 of register A into the carry flag
* Rotate register A one bit to the right

## RLCA

Rotate A left. Old bit 7 to carry flag 

* Put bit 7 of register A into the carry flag
* Rotate register A one bit to the left


 