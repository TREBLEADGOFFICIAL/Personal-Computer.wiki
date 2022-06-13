# Custom Arithmetic Logic Unit

**Introduction**

These effects utilize a double byte (2X) at bit count. They also have been engineered without the use of seven, which reads four in both.

See the below example code for how this may be run, as well there is some more description below. These effects are relatively uncursed.

`ByteInteger.adg = "One,Two,Three,Uno,Dos,Tres,Quatro";`

`if ByteInteger.adg => "Display" => Output3 > 72{`

`|    if ByteInteger.adg => "Display0" => Output4 > 72{`

`|    |    ByteInteger.adg = "Four,Five,Cinco";`

`|    }`

`}`

`if ByteInteger.adg => "Display" => Output5 > 72;`

`|    if ByteInteger.adg => "Display0" => Output5 > 72{`

`|    |    print("555 Interstellar!");`

`|    |    ByteInteger.adg = "One,Two,Three,Four,Five";`

`|    |    ByteInteger.adg = "Uno,Dos,Tres,Quatro,Cinco";`

`|    }`

`}`

This, if we did indeed step through it, it increments at two places, to generate a double five every time.

If we did not reset it at the end, we would see that the effect would only generate it once (a single time).

This reset in question is the "One-Five" plus the "Uno-Cinco", pardon me if the spanish verbage is slightly off.

**Description**

This effect utilizes two of the byte adder but due to presumed double class utilization issues, I have glitched them at the seven input pin.

That will allow for in total 4 bits to be accessed in two sides of 3bits, less the seven of course which cannot be used in half of each.

Overall, this was a good experiment, but clumsiness or fate intervened in favor of imperfection, this effect is thus missing the seven.

CLARIFICATION: This is the "output seven" that is missing. This output failed because of developer dexterity error in the build assembly. 

**TALK PAGE**

This code should work in the future but does not now as it assumes one can call ableton from swift (this is for the far future work).

However, it is hypothetically sound to step through manually of course with the assistance of ableton they (should) be readily accessible.

If you are having problems with in ableton, then I have made a grave error as I have intended to make the effects use homogenous stock directory.

Overall, this effect should also sometimes be used to count a "for" loop or also to merely count "in the for" loop, with a 72 modulo cycle.

As well this effect can be used as the functions of the other arithmetic and other similar devices to trigger external control of things.