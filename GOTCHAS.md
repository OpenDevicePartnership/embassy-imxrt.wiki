# GOTCHAS

## PAC register write

Register write that do not write all of the bitfields of the register, sets other bitfields to the reset values from the SVD file instead of 000s like C.
 
For example, `p.clkctl0.adc0fclkdiv().write(|w| unsafe { w.div().bits(0x0) });` writes 0 to div bitfield (7:0) but reset halt bitfield (30) to 1.  
So to get the correct behavior, we should have called modify() or write all the bitfields instead.