# Food Item Requester

**Introduction**

This effect can be used to send a signal from input back to the effect, like a local request or the like.

In intent this is a food order system or also can be used to demonstrate the principle of a local ping to self and how it can spam messages.

See the below code for example on how one might use the effect with a control at MIDICC3. It will print the line as long as parameter is met.

`MIDICC3 = ChowMein.adg => "One";`

`MIDICC4 = ChowMein.adg => "Three,Four";`

`if ChowMein.adg => "Five" > 72{`

`|    print("Order One Made.");`

`|    ChowMein.adg = "One";`

`}`

`if ChowMein.adg => "Six" > 72{`

`|    print("Choiced order two!")`

`|    ChowMein.adg = "Three,Four;"`

`}`

`if ChowMein.adg => "Seven" > 72{`

`|    print("There is a double order.")`

`|    ChowMein.adg = "One,Three,Four;"`

`}`

Forgive the gerund in the print line section two which is meant to enhance the user's experience.

As well this effect can be used in other ways where the effect profiling at code level is different.

**Description**

These effect, send the signal back to the effect, uses integer which makes them lightweight.

Actually, in the direct future maybe possible in a few months, additional is possible as well.

With binary in and out we can fit a merged custom ALU (int 16 in - int 16 out) in the same rack.

However, the double/custom ALU has never been merged yet, by me Jake the Dog, but at least it could be possible.

But I have some qualms about making the INELEGANT 16 integer/4bit merger, which may even require a computer upgrade. 

**TALK PAGE**

In, reference to, the usage of the effect to order food, hopefully this does not fall under the designation of a Class III Medical device.

Ableton should not be used in the usage of these dangerous operations and is intended for recreational purposes only, not as a medical device.

Ultimately these racks are meant for example to provide an image screen of code text, or also simulated lifetime experience with VR in future usages.