**RRCA - Rotate Right Through Carry Flag**

I was confused about the meaning of this operation since I am not that familiar with bit operations.

By examining multiple sources, I am fairly sure it means the following.

* Shift register A one byte to the right
* Put the bit in the carry flag on the left end of the register (byte 7).
* Put the byte that fall of the right end (byte 0) into the carry flag

Register A = 11001101 Carry Flag = 0

Shifting A gives: 01100110 + (1 falls of the right end)

After operation

Register A = 01100110 Carry Flag = 1


 