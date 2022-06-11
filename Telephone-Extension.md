# Extension System

**Introduction**

This effect allows access to sixty-three outputs from only sixteen inputs. Really, we only give it two inputs at a time.

Wherein we give knob count equal to desired extension. Also, the effect has intrinsic capability of octal to decimal convert.

See below for some example code on how to dial extension twenty-seven, as well below this some notes upon the code given right beneath.

`Octal.adg => "Inpins1" = 1,2,3,4 && "Inpins2" = 1,2,3;`

`if Octal.adg => "Display4" => 27 > 72{;`

`|    DROP AIR5 AUDIO5 POST;`

`|    DROP IT PHONECALL AUDIO6 POST;`

`};`

**TALK PAGE**

This is a great one! It does not go all the way, to an overflow 64, but to the 63! To work the device, see above to convert between octal to decimal.

WORKAGE INSTRUCTION; (Knobs Count) provide leading integer (8-sub-1, or octal tens digit). Follow with zeroes place digit. Look to appropriate display.

When combined with additional assembly this can yield a telephone extension system where one call will be made with some amount of RSU being triggered.

This uses a natural next digit zero instead of a preceding zero so it might be less useful for the purpose of education for not being perfect enough.