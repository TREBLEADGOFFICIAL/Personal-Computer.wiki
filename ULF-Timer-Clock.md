# B3 ULF Watch Timer

**Introduction**

This is a clock or timer device clocked at around a single hertz. It outputs a relatively steady clock signal in the recent update of 6/11/2022.

See below for some hypothetical code upon how exactly one might use the effect to generate an incrementation for the variable time given, one hour.

`var a = 0`

`B3.adg = 1;`

`while a < 3600{`

`|    lazy while B3.adg => "OutputXYZ" => Engine Clock < 72{`

`|    |    WAIT 1s;`

`|    |    if B3.adg => "OutputXYZ" => Engine Clock > 72{`

`|    |    |    a += 1;`

`|    |    {`

`|    if a = 3599{`

`|    |    print("Immediately Stopping.")`

`|    }`

`}`

This clock would slowly drift in and out of phase, as it uses a one second wait and a non-integer second timing for the actual clock timer.

As is the simple `B3.adg = 1;` would give us an audio ticker but the attempt is made perhaps to show how the watch debugger could maybe be used.

**Description**

This is the virtual device modelled after the B3 diamond-encrusted-watch. It includes, of course, the timer plus an engine clock like the original.

As for its timekeeping pedigree there is some kerfuffle about skipped ticks, as well if using the engine clock, as above, then it is more unsteady.

Plus, there is concern about the loop used for timing in code, it might require some touch up by the end user to get that code working for runtime.

However, as for the actual device, it is a high-quality device that ticks well, produces realistic tick-tock audio as well as an internal clock debug.

I have not released all of the timekeeping devices made, only this B3. The others were less advanced in gearing and such so I chose not to release them.

**TALK PAGE**

What a wonder! This utilizes some amount of feedback technology to exploit intrinsic rise fall of envelope follower. Simply JSON, EF, plus utility is used!

To use at the ticking function just bring the winding high... To use more advanced access display then you have a pretty standard clock output from macro.

Used as the primary ticker in the code with a special declaration at runtime to allow for the function to continue on FOREVER as there is no end in days.

This where the effect triggers, function main, plus additional keybind dependent code runs also at the hour execution mark, plus there is additional timer.

Use in combination with an output from the water sounds (amplify clock), to note also this makes a realistic step hi-lo pulse, out of the audio at least.

I also forgot to mention there is an easter egg, an engine assembled a la the original B3 which is used at a debug output but not in the primary winding.