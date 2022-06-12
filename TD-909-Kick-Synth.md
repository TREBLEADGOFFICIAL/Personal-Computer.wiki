# Roland Modern Kick Synth

**Introduction**

This effect is a delay-based sequencer, as well, in its primary function generates a nice clean kick drum typical of a RD-XOX kit, specifically the 909.

In the primary code it is used to make a phase dependent random choice between checking twice more at high poll, checking normal amount at the low poll.

Example Usage below in, regards to, the primary function of the code to generate a phase dependent random signal with possible dropout exterior Macro 4.

`KICK9X9.adg = 5,7;`

`if KICK9X9 => "Macro 4" > 72{`

`|    KICK9X9.adg = 5,7;`

`}`

This will (now, idea) play the demo of the sequencer and then turn off again. Thus, the program could probably be used as singles audio low quality.

However, this will require the effect to communicate with swift, very difficult! In order for this to happen we see that some learn of API must happen.

This, on my or your part. This of course in order to stimulate the effect as well it is necessary to use it or lose it in RAM Load of the subcomponent.

**Description**

Load effect in and it plays a kick drum forever. Pretty dang easy! As well there is little faff about the nature of the effect to have rock heritage.

This effect was used to make byte run a little more random in time beyond his random variable acquisition time which is also random. Actual, maybe nil.

By querying four instead of the other one to five, our sequencer allows for an easy infinite play (at the cost of four played track) at a single knob.

As well, infinite play is accessible from `KICK9X9 = 5,7;` but, in reference to, the quality of music it requires quite some work to say the least!

**TALK PAGE**
I forgot mentioning this effect uses a tick low system at Macro 4. Thus, we can nullify examples offs, by simply changing '5,7' as-eithers-unitary (1).

Quality of music played is low, but the quality of kick is high, so it is provided as a kick drum primary purpose with the sequence function given also.

NO ability to play the kick drum exists but one could play a game, bring shaper depth high, which the timing of which generates berryblender minigame.

This requires additional work on comparators to generate a phase-based comparator that would make a sound when the predicted sound = player gen timing.