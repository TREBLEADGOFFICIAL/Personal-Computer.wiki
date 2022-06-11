# PRNG Generator

**Introduction**

In, regards to, the sixteen-sided dice, and how indeed to use them! See the example code below for some usage instructions on how to roll number seven.

This is, specifically, a routine which should try to roll the dice for approximately ten random cycles, and, can be repeated (mostly) to roll a number.

The general idea here is we bring the Wind control high, then low, and it will randomize the functions Macro output at one of two of the internal racks.

`D16.adg = "Wind";`

`WAIT 250ms;`

`D16.adg = "Wind";`

`if D16.adg => "Morty Dice" => OUTPUT_7 > 72{`

`|    print("jackpot");`

`}`

This protocol should result in a random number appearing each time the code is called. (The actual function call might be slightly different).

**Description**

This is the local bae's equivalent to elliptic curve cryptography, the stochastic dice or random engine, described herein as the D16 effect system.

If the code is run to infinity, then assuming all things else equal and functional, it will produce every of the numbers to sixteen, almost always.

As well the code generates numbers relatively quickly, 40HZ is the upper speed of swappage. Thus, if polled for specific number it goes low quickly.

Of note this code uses some feedforward random engine to generate random spiking of the final engine, making the overall random function more robust.

A purported attack upon this function is the phase time attack, where the time between phase is predicted by vurnerable network or analog loophole.

**TALK PAGE**

This includes the D16 plus also 2 others which are muddled in there somewhere which generate four numbers. The D16 of course gens sixteen.

You will have to debug the effect with ableton to find the 2 other usages which I have never learned, but the D16 usage is as follows, right below.

USAGE: bring "wind" high for some amount of time. Then poll MACRO_X (X = 1-16), one will be high. For example I think it reads MACRO_16 when it starts.

IF BROKEN: swap interior D16 Dice Sixteen Side LFO one per one (all of them). This will solve the insufficiency of the dual appearance of number in effect.

NOTES: This effect uses also some hidden interior engines which could be made availible as D4 and D8 with some chain polling swap otherwise they are 15HZ!