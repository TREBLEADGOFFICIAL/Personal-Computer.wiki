# Binary Logic Unit

**Introduction**

The binary system adds together two sets of three bits to three bits. Thus, it will crunch numbers if used alone!

For example, we can use this system to add together binary three and four, or any up combination to sum eight.

EXAMPLE CODE;

`RareDuope2.adg = "0x001,0x010,00x100"`

`if RareDuope2.adg => "Display" => Output7 > 72{`

`|    print("Expected Result.");`

`}`

As we can see if we could run it, it can think for itself, at least in some capacity.

However, like I said the breadth is half of what it may be to add each number in full.

**Description**

This effect is similar in nature to the Arithmetic Logic Unit but has additional input functionality that allows it to add.

Binary counts unique per actual number so a simple MAND gate is used to generate the initial bit input to the subinput system.

The subinput allows for the system to trigger knob count to eight. These feed the primary logic which is identical to the 3bit ALU.

To elaborate, the system triggers knob count in opposite order side one (0x000) for one to eight and side two (00x000) eight to one.

**TALK PAGE**

Use the binary logic unit at 0x and 0xx ABC, for example 0x010 for a high bit four.

It can only add to eight, so it is definitely a junior effect not the master less elegant effect.

These specific macros are one to three and five to eight for the rightward incrementing bits of effect.

EXAMPLE COMBINATIONS: 0x001 + 0x001 = Output 2, 0x010 + 0xx001 = Output 3, 0x100 + 0x010 + 0x001 + 0xx001 = Output 8.

These actually are given as one word as output alphanumeric, one word, for the integers one to eight (zero is not fully calculated).