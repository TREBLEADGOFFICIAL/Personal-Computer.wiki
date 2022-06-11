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

**Description**

These transistors were mastered-in-design on their first try! The system was further refined into a very small transistor, only 20KB right on the money.

They don't have a lot of breadth as bits. But they also have the quickest process latency of any of the effects, save the RSU/RMT. All in its place!

Work commenced on this transistor product maybe 6months to a year ago. It still isn't complete, but much stride has been gained in its development.

For example, all the basic assembly product exists to make the greater product. But still work remains to be done, for example the native 16 bit ALU.

In addition, the code is scratchy, and assumes the ability to use the device group outside of its client soft, or transmit to swift from its client soft.

**TALK PAGE**

This described multiple of the total global effects.

Call the transistor by macro knob one and two, could be by name.

Poll the transistor at macro 7 = 0, macro 4 = 2, macro 3 = 1.

You will have to open up the transistor to view the exact polling.

The transistor can be used to process a single bit of information.

Multiple transistors can be assembled into a markov chain with random.

Use the transistor with the North Bridge or keybind to form network transmission between systems.

For example the transistor reads single macro 3 high at either input high, and macro 4 high with 2 inputs.