# Transistor

**Introduction**

This is our equivalent of a transistor. It is found as the RAMBYTE within directory main, as well similar effects are the Southbridge.

To use the transistor, see below for some example on how to use it for example to store a one and then poll the one for a print line.

`RAMBYTE.adg = 1;`

`if RAMBYTE.adg => 3 > 72{`

`|    print("Un.");`

`|    RAMBYTE.adg = 2;`

`}`

`if RAMBYTE.adg => 4 > 72{`

`|    print("Resetting to zed.");`

`|    RAMBYTE.adg = 1,2;`


`}`

As well as you can see in this sample, I use the valid increment remaining to trigger an end of cycle, a little like the reset in the main code.

Of note in the main code modulo zero spaced for loops are used to de facto reset the portions of the byte code, all things right, allowing for multiuse.

**TALK PAGE**

This described multiple of the total global effects.

Call the transistor by macro knob one and two, could be by name.

**Poll the transistor at macro 7 = 0, macro 4 = 2, macro 3 = 1**.

You will have to open up the transistor to view the exact polling.

1. The transistor can be used to process a single bit of information.

2. Multiple transistors can be assembled into a markov chain with random.

3. Use the transistor with the North Bridge or keybind to form network transmission between systems.

_For example the transistor reads single macro 3 high at either input high, and macro 4 high with 2 input_.