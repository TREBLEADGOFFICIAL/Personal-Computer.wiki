# Revision Tracker

**Introduction**

This effect tracks how many times the signal has passed through the effect. For example, with a 1-2-3 forward assembly each effect has unique output.

See below for usage instructions upon how to set up the effect specifically with the remote sampling utility, in addition some query is seen within.

`DROP JSON WEATHER Sodium Benzoate PRE`;

`DROP AIR3 Sodium Benzoate POST;`

`DROP IT WEED Sodium Benzoate 2 PRE;`

`DROP AIR4 Sodium Benzoate 2 POST;`

`DROP IT COFFEE Sodium Benzoate 3 PRE;`

`if Sodium Benzoate.adg => "Macro 5" < 72{`

`|    JSON WEATHER WIND 11;`

`}`

`if Sodium Benzoate.adg => "Macro 7" > 72{`

`|    print(Sucessful Assembly!);`

`}`

This will assemble the effects with a 1-2-3 order of operations demonstrated by differential signal from each device.

What we are after here is a high macro five and macro seven from the third effect, which would demonstrate assembly.

As well we will have a unitary one from the first effect and a variable two from the second effect given good gain.

**Description**

This counts the number of the like effect. At least this will be when the effect is given serial (feedforward) audio communication between effects.

As well this requires a starter signal. This is because the Q-resonation of the OSR filter cannot start unless there already is audio in the buffer.

We might duplicate the effect twice, then give a starter signal. And just like that, almost magically we see the effect assemble into unique output.

These effects assume minus seven decibels of gain between the effect, otherwise they do not assemble correctly, which is unaccounted for in the code.

**TALK PAGE**

This goes (tested to) 3 deep. Simply dupe effect to use on one computer (audio starter signal required). Will make freq-y loud sounds, mute after all.

To get a clean, signal in repetition you actually need to apply -7dB of gain between one and two to make the nice clean signal that we expect.

To reiterate you will need to make 3 of the effect by drop, dupe, or multiple computers, then connect the audio between the effect to assemble 1-2-3.

NOTE: I am not sure if it works between computers as my computers don't have any audio card with input, but surely would require a high-fidelity link.

This where the self-assembly effect reads an output 5 on effect dupe one, dirty output 6 on two, and clean output Eight and Seven on the third.

There also is the possibility of assembling the effect with an RSU/RMT to join the effect instead of direct signal usage, mixing function of RSU.

This isn't accounted for in the primary code so it could sometimes fail due to excessive gain between its self-assembly parts, which is unaccounted for.