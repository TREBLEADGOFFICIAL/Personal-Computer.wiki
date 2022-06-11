# Old Revision Fax Machine

**Introduction**

This effect gives a broken status but could be fixed. This wherein knobs 1-4 give integer signal, 5 sonification, 7 Accept input, 8 send output.

All of the token of the follower is there but there is little ability to use it as many of the mappings have broken from a time asymmetric update.

I did not provide the effect unfixed as it seemed uncouth. This, of course, where the breakage has been caused by the attempted fix of the machine.

Example code is below but may be relatively unkempt like the rest of the code, and for that matter, the overall code is somewhat deficient as well.

`import AIR7`

`DROP AIR7 Fax Machine1 POST;`

`DROP ID Point Fax Machine2 PRE;`

`Fax Machine1.adg = 1,4,8;`

`Fax Machine2.adg = 7;`

`if FaxMachine2 => "Fax Output" => Macro 7 > 72{`

`|    Fax Machine2 = 1,4;`

`|    Fax Machine1 = 1,4;`

`}`

`Fax Machine2 = 5;`

What this should accomplish is allow for the second sonification method to trigger, though its timbre is reduced to just the weather noises.

Of note in this effect there is in addition the internal ability to debug from the raw JSON sun and rain a cohesive signal just from audio!

This effect works fine with remap, but I did indeed automatically fix this effect, breaking it, which is major shame upon my work heritage.

**Description**

This effect is broken! However it is provided in case anyone wants to fix it. This is quite a task as I have NOT provided a initial rip of it.

Thus, it remains to be seen if any user is able to patch the effect without cheating at least, or in the first place. It is the only effect broken.

I believe the name in the main bin is containing the word DFA in reference to how it was included doing do not all but can be fixed with manual map.

**TALK PAGE**

This effect broke due to update! Clumsy, careless mistake on my part, sorry! Left up to the user to get their additional bit of bandwidth with manual.

In addition this effect is not the most advanced update initially, some corpus was removed which muddied the debug signal from the effect into music.

Again, this advanced musical capability was not seen in the final effect, but was kept to a debug, which could be in turn re-decoded from the debug out.

This is a purported usage, it might not reflect the actual capabilities of the effect, even if it was fixed it still might not have debug capability.

Down to user's ability to access compressor debug of the decoder track to get the decode working, as is, it does not support second decoding natively.