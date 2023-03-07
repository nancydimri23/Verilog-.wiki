**Que1-This example presents the design of an add-subtract-shift unit that illustrates behavioral modeling for an 8-bit adder/subtractor together with shift left and shift right capabilities. The sensitivity list in the always statement contains the augend/minuend a and the addend/subtrahend b. When either a or b changes value, the sum and difference are obtained. The sum is then shifted to left four-bit positions for an**
**equivalent multiply-by-16 operation; the sum is also shifted right three-bit positions**
**for an equivalent divide-by-8 operation. The difference is shifted to left three-bit positions for an equivalent multiply-by-8 operation; the difference is also shifted to right two-bit positions for an equivalent divide-by-4 operation.**
**The add operation produces a 9-bit result to accommodate the sum plus carry-out.**
**The left_shift_add, right_shift_add, left_shift_sub, and right_shift_sub are 16-bit registers to allow for larger shift amounts. The module provides no information on the detailed design or architecture of the unit — it simply states the behavior.**  
_Key point = Left shift means doing multiplication and right shift means doing divison_  

**Answer**  
