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

The idea of this code is that we will open a chat communication between Audio Track 5 and Audio Track 6 with Audio Track 5 as the master voice provider.

However, we will do it only if the extension is dialed. In theory we could extend this code all the way to provide 63 different one-time use local calls.

**TALK PAGE**

This is a great one! It does not go all the way, to an overflow 64, but to the 63! To work the device, see above to convert between octal to decimal.

WORKAGE INSTRUCTION; (Knobs Count) provide leading integer (8-sub-1, or octal tens digit). Follow with zeroes place digit. Look to appropriate display.

When combined with additional assembly this can yield a telephone extension system where one call will be made with some amount of RSU being triggered.

This uses a natural next digit zero instead of a preceding zero so it might be less useful for the purpose of education for not being perfect enough.