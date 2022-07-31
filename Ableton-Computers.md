# Ableton Computers

_Arithmetic Logic Unit_

**Introduction**

The arithmetic logic unit counts numbers. It takes the count of the number of knobs that are at the high point.

FOR EXAMPLE: `ByteStaff.adg = 1,2,3;` returns a true if we then call `if ByteStaff.adg => "Display" => Output3 > 72`.

More advanced, we can use the similar split adder in incrementing and counting a "for" loop triggered exclusively by device.

`while BytePC.adg => "Display" => Output8 < 72{`

`|    if BytePC.adg => "Display" => Output4 > 72{`

`|    |    if BytePC.adg => "Display" => Output7 > 72{`

`|    |    |    BytePC.adg = "Eight";`

`|    |    }`

`|    |    if BytePC.adg => "Display" => Output6 > 72{`

`|    |    |    BytePC.adg = "Seven";`

`|    |    }`

`|    |    if BytePC.adg => "Display" => Output5 > 72{`

`|    |    |    BytePC.adg = "Six";`

`|    |    }`

`|    |    if BytePC.adg => "Display" => Output5 < 72 && Output6 < 72 && Output7 < 72 && Output8 < 72{`

`|    |    |    BytePC.adg = "Five";`

`|    |    }`

`|    |    if BytePC.adg => "Display" => Output4 > 72{`

`|    |    |    BytePC.adg = "One,Two,Three,Four";`

`|    |    }`

`|    }`

`|    if BytePC.adg => "Display" => Output3 > 72{`

`|    |    BytePC.adg = "Four";`

`|    }`

`|    if BytePC.adg => "Display" => Output2 > 72{`

`|        BytePC.adg = "Three";`

`|    }`

`|    if BytePC.adg => "Display" => Output1 > 72{`

`|    |    BytePC.adg = "Two";`

`|    }`

`|    if BytePC.adg => "Display" => Output1 < 72 && Output2 < 72 && Output3 < 72 && Output4 < 72{`

`|    |    BytePC.adg = "One";`

`|    }`

`}`

**DESCRIPTION**

These ALU effects variously use Meldas plus Transistors. This allows us to check from base transistor logic at the permutations.

The process of additive permutation check is more efficient than a naive permutation check which has to account for all possibility.

In addition, these meldas use a down pusher where integers are removed from reckoning by the high integer, pushing low all the lower integers.

Most of these ALUs are provided as the 2bit x 2bit which does not account for the final permutation check leaving two sets of ulterior variable.

**TALK PAGE**

Call the arithmetic logic unit at exterior macro-1, to macro-8.

For example it counts the bit, 1 + 2 + 3 input equals output 3.

Some ALU use two side technology, while other are fully melded at 8 outputs.

For four, wherein they have five to eight equal the equivalent of one to four, at plus (+) four.

Look at playground example for incrementing in for loop (you can look for it in directory repo main).

For the most part the ALU are around 240KB however some are larger, 440KB (double ALU in power supply).

A nice part about these ALU is they accept any order of input so could be used for voting in online games possibly!

_Binary Logic Unit_

**Introduction**

The binary system adds together two sets of three bits to three bits. Thus, it will crunch numbers if used alone!

For example, we can use this system to add together binary three and four, or any up combination to sum eight.

EXAMPLE CODE;

`RareDuope2.adg = "0x001,0x010,00x100"`

`if RareDuope2.adg => "Display" => Output7 > 72{`

`|    print("Expected Result.");`

`}`

As we can see if we could run it, it can think for itself, at least in some capacity.

However, like I said the breadth is half of what it may be to add each number in full.

**Description**

This effect is similar in nature to the Arithmetic Logic Unit but has additional input functionality that allows it to add.

Binary counts unique per actual number so a simple MAND gate is used to generate the initial bit input to the subinput system.

The subinput allows for the system to trigger knob count to eight. These feed the primary logic which is identical to the 3bit ALU.

To elaborate, the system triggers knob count in opposite order side one (0x000) for one to eight and side two (00x000) eight to one.

**TALK PAGE**

Use the binary logic unit at 0x and 0xx ABC, for example 0x010 (sic: 0x100) for a high bit four.

It can only add to eight, so it is definitely a junior effect not the master less elegant effect.

These specific macros are one to three and five to eight for the rightward incrementing bits of effect.

EXAMPLE COMBINATIONS: 0x001 + 0x001 = Output 2, 0x010 + 0xx001 = Output 3, 0x100 + 0x010 + 0x001 + 0xx001 = Output 8.

These actually are given as one word as output alphanumeric, one word, for the integers one to eight (zero is not fully calculated).

_Custom Arithmetic Logic Unit_

**Introduction**

These effects utilize a double byte (2X) at bit count. They also have been engineered without the use of seven, which reads four in both.

See the below example code for how this may be run, as well there is some more description below. These effects are relatively uncursed.

`ByteInteger.adg = "One,Two,Three,Uno,Dos,Tres,Quatro";`

`if ByteInteger.adg => "Display" => Output3 > 72{`

`|    if ByteInteger.adg => "Display0" => Output4 > 72{`

`|    |    ByteInteger.adg = "Four,Five,Cinco";`

`|    }`

`}`

`if ByteInteger.adg => "Display" => Output5 > 72;`

`|    if ByteInteger.adg => "Display0" => Output5 > 72{`

`|    |    print("555 Interstellar!");`

`|    |    ByteInteger.adg = "One,Two,Three,Four,Five";`

`|    |    ByteInteger.adg = "Uno,Dos,Tres,Quatro,Cinco";`

`|   }`

`}`

This, if we did indeed step through it, it increments at two places, to generate a double five every time.

If we did not reset it at the end, we would see that the effect would only generate it once (a single time).

This reset in question is the "One-Five" plus the "Uno-Cinco", pardon me if the spanish verbage is slightly off.

**Description**

This effect utilizes two of the byte adder but due to presumed double class utilization issues, I have glitched them at the seven input pin.

That will allow for in total 4 bits to be accessed in two sides of 3bits, less the seven of course which cannot be used in half of each.

Overall, this was a good experiment, but clumsiness or fate intervened in favor of imperfection, this effect is thus missing the seven.

CLARIFICATION: This is the "output seven" that is missing. This output failed because of developer dexterity error in the build assembly. 

**TALK PAGE**

This code should work in the future but does not now as it assumes one can call ableton from swift (this is for the far future work).

However, it is hypothetically sound to step through manually of course with the assistance of ableton they (should) be readily accessible.

If you are having problems with in ableton, then I have made a grave error as I have intended to make the effects use homogenous stock directory.

Overall, this effect should also sometimes be used to count a "for" loop or also to merely count "in the for" loop, with a 72 modulo cycle.

As well this effect can be used as the functions of the other arithmetic and other similar devices to trigger external control of things.

_Digital Lock Assembly_

**Introduction**

This effect requires specific activation. That is to say that the effect needs to be activated in an order.

FOR EXAMPLE; we can see the usage of this effect to not trigger the disagreement in the example code below.

`No Crime.adg = "Madran1"`

`No Crime.adg = "Angeline";`

`No Crime.adg = "Madran2" && "Corpulus";`

`if No Crime.adg => "Kajiht Trade" => Agree > 72{`

`|    print("Trade Confirmed");`

`}`

In additional usage one could also use the keybind in order to allow for even remote control over the trading.

If indeed, one participant readies early, then that is what will trigger the disagreement macro parameter control.

**Description**

This effect was one of the first created! It is a door lock system or variously a trading system, some form of security locking system.

In inclusion twenty of the locks were included with this effect, but they all require a device on. For example one is "Common Soul"...

In theme this effect is heavily kajiht themed, to the point. It also is known that there is an old revision of the effect with aggression.

This old revision was not provided as it disabled some of the intrinsic locking capability of the device and caused amethyst-induced aggression.

**TALK PAGE**

Ah, this one requires a bit of effort to use as it is heavyweight. As well some effects need to be turned on, the room lock.

USAGE NOTES: Unitary accessible at all hi. Trade one of low row high at a time as successful trade, some disagreement possible!

As well the individual cat actions of two each are availible from the cat action exterior, brits required for the trade success!

For example trigger One, Two to trigger QuestC1 and OneQues. Additional Three, Four to trigger QuestC2, OneQues. And TwoQues. All high.

This is for the internal effects. Like I said the main function, totally availible, of the locking mechanism proper exterior, works though.

NOTES: This would require a device on for the effect to result in any function appearing. Without, there is no way to get into internal effects.

NOTES2: Some other effects, the garlick aroma chemical effects, were also similar in function and call to the internal lock that is turned off here.

_Feedforward Resonance Audio_

**Introduction**

These effects generate wondrous wizarding audio. Load the effect to play the demo track.

ADVANCED USAGE: To modify the effect, patch parameters or modify tune and filter settings.

For example there might be controls: `TUNE Corpus XYZ 440.00` or `FILTERWIDTH Corpus ZBY 3.00`.

In theory this can produce quite a few noises when given patching (challenge: make humanlike voice).

**Description**

This effect utilizes zero-additional-latency structuring to keep the overall latency below 128, that is to say it was parallel-arranged.

In structure, it feeds corpuses into more corpuses, plus some amount of M4L modulation was added for musicality in the overall effect.

The overall tone of the radio requires some notching out in our build. To note it is very difficult overall to patch this radio apparatus.

To patch probably over two dozen corpus-tune-parameter need to be adjusted (and others). Thus, it is a high task to use beyond the demoed mode!

Additionally, I do not know if my challenge is possible natively with just the effect. To make humanistic voice in the first place is very difficult!

**TALK PAGE**

There is no integer system within these effects. Load the effect into debug in order to change its song played, some work required.

If simply loaded these effects will play audio, but they do not have specific processing heritage like most all the rest here.

However, they are still provided as the personal-computer's primary audio chip, a count of two feedforward resonance audio groups.

A, heirloom of mankind, the quantum harmonic radio! Lost to the ages of vampires or whatever. A modern take on old classics.

RAPPER'S USAGE TIPS: You can patch tune, filter parameters, and others in the arrangement menu accessible with the tab button.

To use as is it will play a demo track but requires some additional map with even the processors or what have you, to the tune.

Thus, it is a simple one-track radio without patch and can play arbitrary amounts of track with also in addition mode usage swappage.

However, 3 tracks were provided. An A side and B side which are similar, wizarding themed, while the other is a dance music attempt of someone.

Thus, you could use one live and one offline at a time to DJ just a little bit if one really were having the whole thing and limited to nothing but it.

_Keybind_

**Introduction**

The keybind is a client server apparatus. It works self-similarly, with the same effect at client and server.

To use the keybind see the example code below which shows how to set up the keybind to transmit a signal 1 deep.

`import AIR;`

`import KeybindX;`

`import KeybindY;`

`DROP AIR KeybindX POST;`

`DROP IT INTERNAL KeybindY PRE;`

`KeybindX = 3;`

`if KeybindY => "Display" => Output3 > 72{`

`|    KeybindY = "Three";`

`}`

`KeybindX = 3;`

This will, effectively, flash the keybind Y equal to X if input is equal to three, this which is our transmission.

Then, we have the number on the second device now not the first, which allows to it slow down and clean up errors.

Thus, in extension it allows for the transmission of up to an eight-signal across 300HZ by 14.5KHZ audio bandwidth.

**Description**

This is the major blockchain effect. When given appropriate tick-high information passing, it is hypothesized to carry signal to infinite iteration.

This star of the show gives us the ability for all kinds of functionality including keybind, feature accumulation, and as I said probably blockchain.

I have not hashed out the primary blockchain utilization code, this functionality of discrete-hash-based cryptography is merely purported function.

Rather, I focused upon heritage and build of effects themselves rather than ulterior utilization of effects in the, albeit unsupported, code mass.

That said, the code, if it was actualized, accepts input through Keybind. This wherein the depth of gem-collect utilization is given by control. 

**TALK PAGE**

Use keybind one with two! Client Input Pins = Server Output Pins. Self-similar wares! Carbon copy features of signal in excessive serial usage!

If audio is sent from effect with high pin = 3, when received at audio endpoint, same effect, output = 3 (would it dirty blockchain)?

Requires current revision of audio effect processing, might be unstable patch system with future audio engine constraints? Maybe dude.

TO ACTIVATE CLOCK: Only pin 7 KEYBINDA AUDIO>AUDIOIN KEYBINDB, then you have about second square clock which arises due to natural 6db beat.

Naively, chain goes maybe 10-20 deep to until the signal is distorted into having errors, and at least below 64 there is total signal destruction.

_PRNG Generator_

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

_Remote Sampling Utility_

**Introduction**

The remote sampling utility adds crosstalk between tracks at drop points. To use, drop internal rack where there are no feedback point availible.

FOR EXAMPLE: you might use the utility as following to add some crosstalk between points for example, to allow for a voice chat between tracks.

`DROP AIR2 AUDIO3 POST;`

`DROP IT HOLDER MIDI1 POST;`

`DROP IT SQUEEZER MIDI2 POST;`

`DROP IT TOUCHER AUDIO4 POST;`

This will mix between the four tracks allowing for voice communication, unfortunately it is a little dangerous with degree of possible feedback!

In addition, this effect is highly useful with revision tracker or keybind. This to form the connection between them, which otherwise is difficult!

But again, there is the danger here of feedback when used actively. Once set up, however, there is no additional danger of feedback beyond its setup.

**Description**

These AIR effects add crosstalk. Thus, this can be great for mixing audio, especially voice, but also has the danger of feedback as it is routing audio.

In addition, they can be used 1-2, where they provide a pre-post link between effects. This is very useful for communicating audio between other effects.

They, indeed, mix between the tracks at the portion where they are dropped between the initial track as well. They have three total drop points per each.

Always remember to watch for feedback regions! For example, should not drop internal at master/return, at least without first enabling "sends only" mode.

**TALK PAGE**

Use the remote sampling utility at XY drop point! Use only one pollen per effect chain.

DANGER: Do not cross pollinate! Extreme danger of feedback if using more than one per track.

Works with only compressor technology, be sure that you utilize the interior sub drop on advanced usage!

Use to cross sample Keybind or also the revision tracker which also uses audio that can be transmitted.

Sadly, this effect does not natively transmit map, only audio. Also, be sure you are not blowing speakers with it!

EXAMPLE CHAT USE: Drop RSU AUDIO3, internal then, Drop to MIDI1 "IT Drop Point", Drop to MIDI2 "IT Drop Point 2", Drop to AUDIO4 "IT Drop Point 3".

For Sub-Drop, drop unlabeled AER one to stealth sample. To kill signal drop AER two, also samples. For mute send or mix send drop compressor 2/3!

_Revision Tracker_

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

This where the self-assembly effect reads a clean output 5 on effect dupe one, dirty output 6 on two, and clean output Five and Seven on the third.

There also is the possibility of assembling the effect with an RSU/RMT to join the effect instead of direct signal usage, mixing function of RSU.

This isn't accounted for in the primary code so it could sometimes fail due to excessive gain between its self-assembly parts, which is unaccounted for.

_Telephone Extension System_

**Introduction**

This effect allows access to sixty-three outputs from sixteen inputs. Really, we only give it two sets of inputs at a time.

Wherein we give knob count equal to desired extension. Also, the effect has intrinsic capability of octal to decimal convert.

See below for some example code on how to dial extension twenty-seven, as well below this some notes upon the code given right beneath.

`Octal.adg => "Inpins1" = 1,2,3,4 && "Inpins2" = 1,2,3;`

`if Octal.adg => "Display4" => 27 > 72{;`

`|    DROP AIR5 AUDIO5 POST;`

`|    DROP IT PHONECALL AUDIO6 POST;`

`};`

The idea of this code is that we will open a chat communication between Audio Track 5 and Audio Track 6 with Audio Track 5 as the master voice provider.

However, we will do it only if the extension is dialed. In theory we could extend this code all the way to provide 63 different one-time use local calls.

**Description**

Octal uses retrograde addition logic. It doesn't use the classic ALU structure, but a skooma-addled structure. This lowers the global processing ratio.

This effect is the most powerful by breadth (6bits) of all of the ALU-like device provided. However, a lower specification processor is often desired.

In nature, it is going to be like a computer chip in the telephone extension system not the full extension system which would include some AIR component.

Effect was co-opted in the personal computer as databasesoft showing its natural octal capacity, as well as it's active memory to hold sixty-three int.

**TALK PAGE**

This is a great one! It does not go all the way, to an overflow 64, but to the 63! To work the device, see above to convert between octal to decimal.

WORKAGE INSTRUCTION; (Knobs Count) provide leading integer (8-sub-1, or octal tens digit). Follow with zeroes place digit. Look to appropriate display.

When combined with additional assembly this can yield a telephone extension system where one call will be made with some amount of RSU being triggered.

This uses a natural next digit zero instead of a preceding zero so it might be less useful for the purpose of education for not being perfect enough.

Some effects were lost in creation of the overall directory, given my poor organizational habits I lost some amount of component requiring above code.

Components were relatively trivial and superseded by the code system given which would allow for de novo creation of the link instead of pet linking.

_Transistor_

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

_B3 ULF Watch Timer_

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

_Audio Mixer For Voice_

**Introduction**

This effect is meant to give group chat to the local clients. To use it will require some dropping and such of the air to make the initial connection.

See the mock code below upon how, for example, it could be used to provide some amount of client lobbying as well as private lobbying and master sample.

`DROP AIR6 Ableton 4 "Tracks" CHAIN1 PRE;`

`DROP IT GROUPCHAT AUDIO7;`

`MASTERINPUT AUDIO7 IN;`

This protocol should add the ability to talk to at least four internal spaces, which could be filled by a similar protocol but for CHAIN "XYZ".

As well you will need master input tracks for the rest of the clients given, not very useful if you just go to the level of the example code given!

If you were having problems, it likely will be due to not connecting the audio input, this can be remedied with a dropdown menu acquisition of input.

**Description**

This is where we try to make the server in client. We have taken a typical group chat assembly, and HORRIBLY INEFFIECENTLY put it all to run on 1 track.

This of course because the ableton runs all the process on a single thread if given a single track, by design. So, we have one-upped the inefficiency.

This is meant as a tongue in cheek gesture to greater social forces, which desire ever greater functionality of products in a capitalist primary effort.

Thus, we have taken what could be function of entire system and put it all into just single effect! There are four of them, all be slightly different.

**TALK PAGE**

1. Drop single remote sample utility pre main chain. This connects you to up to 4 (or more) others as well as sends the voice to the master group out.

2. (Optional) drop internal component "IT" to individual recording track. This allows to log the comms of an individual for whatever reason wanted.

This is pretty easy to get wrong, however. It may lead to massive feedback appearing so make sure to get it right with just a single point drop!

Four group chat are provided each of which will provide a master recording track of all users but not individual which is specified above.

To note as far as I know ableton only provides a single recording track so you might have difficulty if you were using just a single live.

_Applied Writer Utility_

**Introduction**

This Utility is meant to provide the initial bits for the keybind chain. It does a lot also, in the personal-computer power supply.

See the example code below for how one may for example set an initial key of three for the blockchain. To note this code is spooky!

`Byte.adg => "Video Edit 17" = "One,Two,Three";`

`if Byte.adg => "Video Edit 17" => "Display" => Output3 > 72{`

`|    KeybindZ.adg = "Three";`

`}`

By spooky, barker, there is the concern that perhaps this effect even would be granted an adults only/AO ESRB rating if it were given.

That is to say that keep in mind that I am a human working as the best dorge I can and that I am not perfect so that there is some mat.

This Is Generally Given, As, Cool and Good, also given that one is taking the effect in earnest as a Dorge effect it should be OK by some.

**Description**

The effect has some 15+ individual audio processors which are assembled into a mega-microcontroller which is used primary in the power supply.

As well there is potential, beyond the usage to count the for loop, to use the effect as is to control some amount of lighting as was an original goal.

This wherein the effect is modified to give a trigger-oscillation-gain-high and used to control outboard lighting as for some kind of juggalo4life rave.

There is the possibility of controlling maybe a drink dispenser or other electric item with the byte output, but again this is modified capability here.

**TALK PAGE**

This effect is the most cursed out of all of them, that is to say I really put my all into it cursing this effect, which came joyously.

As well I think the possibility of inter-effect communication cannot be diminished as valid, that is to say patching within a single effect.

There are hundreds of total pins in this effect! However, they aren't all availible under the same root which is why this is the flash for single ALU.

By this I mean that really the intended capability when used in the blockchain is using a single effect out of all to give the initial write to block.

But like I said there is even the capacity to use the effect as a rudimentary microcontroller. As it is, I'm not really sure if effort was good or evil!

_Zenfalls™ Sound Effect Lite_

**Introduction**

Zenfalls™, by Jake Dog. The premium relaxing audio solution! Choose Zenfalls™ to fill for all your audio psychological needs! A Jake Dog Product.

This is the light edition of the Zenfalls™ effect. It generates soothing audio sounds. Generally, this effect is right on the border of realistic!

To use, call as follows: `WaterSound.adg = 1;`, this will turn on the effect less breakage, forever. Unless it was already on, then it goes off!

It is used in the main code to start the OSR's self-resonation in the duplication counter, which is also in the main directory of the git post.

`WaterSounds.adg = "Wind";`

**Description**

This was one of the first audio effect I ever made, almost a year ago. It is preserved in design but somewhat sadly the very initial effect is lost.

Also known as Fifteenflow in development, this was originally conceived as the sounds for a virtual Pepsi machine, but was good enough to release as is!

We enjoy drinking coffee and modifying our Zenfalls™ to duplicate, enhancing our audio surroundings with the magic of calming ambient cave relax track!

Generally, this pretty quiet effect so feel free to increase the gain at output with a utility if you are running on small speakers or what have you.

**TALK PAGE**

This creates a sound effect typical of a cave or athletic club, variously soothing audio.

To use bring Macro 1 high as desired sound level. Can also be used to soothe the emotions!

USAGE NOTES IN CODE: This is used to start the revision audio cascade in the beginning of code.

This is availible as Water Sound (one word) in the primary main directory of this corporation post.

_Food Item Requester_

**Introduction**

This effect can be used to send a signal from input back to the effect, like a local request or the like for food, food is the main purpose.

In intent this is a food order system or also can be used to demonstrate the principle of a local ping to self and how it can spam messages.

See the below code for example on how one might use the effect with a control at MIDI 3. It will print the line as long as parameter is met.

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

_Virtual Lock Individual_

**Introduction**

This is the descriptor for the virtual lock to release the warden in minecraft or whatever. Not for actual locking!

It is the garlicky heritage of the effect to have the aroma compound typical of garlick at its main threshold of text.

See directly below this for a link to the exact post of code in, regards to, the usage of variously (allyl) ISOTHIOCYANATE.

`Isothiocyanate.adg => "TargetScript" = "One,Two";`

`if Isothiocyanate.adg => "TargetScript" => "QuestC1" > 72{`

`|    print("Garlick Mash Prescribed");`

`}`

**Description**

This is the lock that has no failsafe, so it really isn't much of a lock more a training system to fail what our locking apparatus really is.

However, it still would train you to operate the room door even with the same function call used there just with its class variable used.

As well this lock has a hidden function, the Walmart/Walgreens script call as follows `Isothiocyanate.adg => "WaltonScript" = "Three,Four";`

**TALK PAGE**

There are no actual prescriptions this device makes. Rather this is a tongue in cheek reference to the Watson psychiatrist helper ai possible.

This would be a very long-term application of the effect in, regards to, it's stature to be turing complete when given en masse and alone in silico.

The Purported Turing Completeness is unproven and may remain unproven for the foresight-able future, but this may have changed in the interim term.

_Old Revision Fax Machine_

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

`if FaxMachine2 => "Fax Output" => Macro 6 > 72{`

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

_Roland Modern Kick Synth_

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

_Byte Counter_

**Introduction**

This is the byte counter which can be set up in a few ways including:

1. Watch Counter - 2. Arithmetic Logic Unit - 3. Keybind Across Audio

We will talk mainly about its usage as (solely) an arithmetic logic unit.

For example we can trigger a boolean count up to/for eight in the following code.

`if ByteStaff.adg => "Display" => Output8 < 72{`

`|    if ByteStaff.adg => "Display" => Output8 < 72{`

`|    |    if ByteStaff.adg => "Display" => Output7 > 72{`

`|    |    |    ByteStaff.adg = "Eight";`

`|    |    }`

`|    |    if ByteStaff.adg => "Display" => Output6 > 72{`

`|    |    |    ByteStaff.adg = "Seven";`

`|    |    }`

`|    |    if ByteStaff.adg => "Display" => Output5 > 72`

`|    |    |    ByteStaff.adg = "Six";`

`|    |    }`

`|    |    if ByteStaff.adg => "Display" => Output4 > 72{`

`|    |    |    ByteStaff.adg = "Five";`

`|    |    }`

`|    |    if ByteStaff.adg => "Display" => Output3 > 72{`

`|    |    |    ByteStaff.adg = "Four";`

`|    |    }`

`|    |    if ByteStaff.adg => "Display" => Output2 > 72{`

`|    |    |    ByteStaff.adg = "Three";`

`|    |    }`

`|    |    if ByteStaff.adg => "Display" => Output1 > 72{`

`|    |    |    ByteStaff.adg = "Two";`

`|    |    }`

`|    |    if ByteStaff.adg => "Display" => Output1 < 72 && Output2 < 72 && Output3 < 72 && Output4 < 72{`

`|    |    |    if ByteStaff.adg => "Display" => Output5 < 72 && Output6 < 72 && Output7 < 72 && Output8 < 72{`

`|    |    |    |    ByteStaff.adg = "One";|`

`|    |    |    }`

`|    |    }`

`|    }`

`}`

`ByteStaff.adg = 1,2,3,4,5,6,7,8;`

**Description**

What this basically accomplishes is a rapid output eight with sufficient code, where the sub code will run very quickly run below the count going high in some iterations, or also could pause to run code in more basic swift.

This is required as this will increment as fast as possible then trigger a device zero. As well you can run the code inside as it should run on its own loop if you put a func there like main so it will run then as it does!

This device is a 3 bit ALU that has an 8 by 8 breadth. Thus it is the byte processor and used to give the system various functions which it has. As well this byte processor has some turing capacity at en masse level at least.

**TALK PAGE**

This device is referred to in the ALU Section as well. It needs a page on it's own!

I am working on the wiki page and also posting this standalone as it is the core component used.

Work is finished I am posting now to the wiki, this will also be availible under the readme of byte staff

_Megaman AI_

**4Wag Keybind**

This effect takes audio in from itself or another effect and generates a rough keybind.

It skips some numbers on input (restoration) but does have every output technically there.

NOT INPUT. NOT THE KEYBIND USED ELSEWHERE, this is the keybind that uses only one of them.

`pack-import 4Wag Keybind C:\`

`import AIR Drop Point System`

`DROP IT AIR1 4Wag Keybind POST`

`pack-import 4Wag Keybind D:\`

`DROP IT AIR2 4Wag Keybind PRE`

`C:\`

`4Wag Keybind.adg = "1,2,3";`

`D:\`

`if 4Wag Keybind.adg => "Reese Ulti" => Output4 > 72{`

`|    print("Keybind Function Three/Four is Working");`

`}`

`C:\`

`4 Wag Keybind.adg = "1,2,3";`

The idea here is that we have remote instances of live with hi-fi connection that pass bytes between.

**GreenCube**

Call green cube at up to eights, within a single instance to provide integer to numeral eight.

This green cube is meant for locally storing a single variable like a minecraft door system.

That implementation is not used ANYWHERE, so there is just the concern of how to use it.

`pack-import GreenCube C:\`

`Greencube.adg = 1;`

`if GreenCube.adg => "Display" => Output8 < 72{`

`|    |    if Greencube.adg => "Display" => Output7 > 72{`

`|    |    |    print("final increment.");`

`|    |    |    Greencube.adg = "Eight";`

`|    |    }`

`|    |    if Greencube.adg => "Display" => Output1 > 72{`

`|    |    |    print("skipping to lucky integer numeral seven.")`

`|    |    |    Greencube.adg = "One,Two,Three,Four,Five,Six,Seven";`

`|    |    }`

`|    }`

`if GreenCube.adg => "Display" => Output8 > 72{`

`|    |    Greencube.adg = "One,Two,Three,Four,Five,Six,Seven,Eight";`

`|    }`

It is rather tedious to demonstrate the individual integers in code, put your inc code below 1-7!

**Duope**

This is the binary system, very useful to generate double increment with two-two-one-two-three+four.

As well we can use it to add between the binary and use both sides of the bit in this mini code system.

This gives us interbyte addition when used as the byte though it is relatively unkempt and inefficient...

`pack-import Duope C:\`

`Duope.adg = "0x010,00x010";`

`if Duope.adg => "Display" => Output4 > 72{`

`|    print("Internal double second bit equal four!");`

`|    Duope.adg = "0x010,00x010";`

`|    }`

`|pack-import Duope D:\`

`|Duope.adg = "0x100,00x001,00x010";`

`|if Duope.adg => "Display" => Output7 > 72{`

`|    print("Internal 3rd plus 2nd 1st equal seven!");`

`|    Duope.adg = "0x100,00x001,00x010";`

`}`

As you can see it is easy to add a little bit of binary to your disk with this great amazeballs effect!

**IntegerItem**

This includes two of the effects so triggers a duplicate function call for conv error checking.

In usage it is similar to usage as the others but polls two effects to confirm if it is true...

However, this breakage may not be seen at all and is only hypothesized within context.

`pack-import IntegerItem C:\`

`IntegerItem.adg = "One";`

`if IntegerItem.adg => "Display" => Output1 > 72{`

`|    IntegerItem.adg = "Two,Three";`

`|    if IntegerItem.adg => "Display" => Output3 > 72{`

`|    |    print("You are at count integer three.");`

`|    }`

`}`

`if IntegerItem.adg => "Display" => Output3 > 72{`

`|    IntegerItem.adg = "Four,Five,Six,Seven";`

`|    if IntegerItem.adg => "Display" => Output7 > 72{`

`|    |    print("You have counted to integer seven.");`

`|    }`

`}`

`if IntegerItem.adg => "Display" => Output7 > 72{`

`|    IntegerItem.adg = "One,Two,Three,Four,Five";`

`|    print("Deescalating integer attempted.");`

`}`

`if IntegerItem.adg => "Display" => Output2 > 72{`

`|    IntegerItem.adg = "Six,Seven";`

`|    print("Making for disabling effect outputs.");`

`}`

This code is finicky because it will load two... This triggering a UNIQUE ID CONSTRAINT FAILED at load.

**DoubleByte**

Effect generates two bytes, and can like others be loaded on two drives, double bilateral focus assist.

Like the others it is provided as a live pack so it is just like the others in that regard but is also bigger.

This is an attempt to get double power byte in one byte but only the spanish byte works entirely sadly.

`pack-import DoubleByte C:\`

`DoubleByte.adg => "Inpins1" = "One,Two,Three";`

`if DoubleByte.adg => "Display0" => Output3 > 72{`

`|    DoubleByte.adg => "Inpins1" = "One,Two,Three";`

`|    print("Counting to five in spanish due to being at three");`

`|    DoubleByte.adg => "Inpins2" = "Uno,Dos,Tres,Quatro,Cinco";`

`}`

`if DoubleByte.adg => "Display" => Output5 > 72{`

`|    DoubleByte.adg => "Inpins2" = "Uno,Dos,Tres,Quatro,Cinco";`

`|    print("De-escalating from spanish count numberal int five");`

`}`

This is the last of all of the effects, so we will see if this can be modified for more use in future!

_4Wag Keybind_

**Pack Usage**

Pack may be used as an import/apt-get, in order for this to work to pass numbers do the following.

Requires the folders to be there already as live cannot extract to a folder that does not exist already.

To make folders use a file manager like Windows Explorer, 7-Zip File Manager, or Al-Zip Professional.

`pack-import 4Wag Keybind C:\Keybind-1`

`import AIRDROPSYS`

`DROP AIRDROPSYS 4Wag Keybind POST;`

`pack-import 4Wag Keybind C:\Keybind0`

`REWIRE DROP IT AIRDROP1 4Wag Keybind PRE;`

`C:\Keybind-1`

`if 4Wag Keybind.adg => "Display" => Output1 > 72 && 1 > 72{`

`|    4Wag Keybind.adg = "One";`

`}`

`if 4Wag Keybind.adg => "Display" => Output1 > 72 && 2 > 72{`

`|    4Wag Keybind.adg = "Two";`

`}`

`C:\Keybind0`

`MIDICC3 = 4Wag Keybind.adg => "4Wag Keybind" => "One";`

`MIDICC4 = 4Wag Keybind.adg => "4Wag Keybind" => "Two";`

`if 4Wag Keybind.adg => "Display" => Output2 > 72{`

`|    C:\Keybind-1;`

`|    if 4Wag Keybind.adg => "4Wag Keybind" => 1 > 72{`

`|    |    4Wag Keybind.adg = "One";`

`|    }`

`|    if 4WagKeybind.adg => "4Wag Keybind" => 2 > 72{`

`|    |    4Wag Keybind.adg = "Two";`

`|    }`

`|    if 4WagKeybind.adg => "4Wag Keybind" => 1 > 72 && 2 > 72{`

`|    |    print("nonexpected usage!!!");`

`|    }`

`|    C:\Keybind0`

`|    4Wag Keybind.adg = "Two";`

`}`

Our example code tries to set up a one time usage bit communication between the two keybind sys.

Thus, this code would run every time on a different drive system or virtual machine per key click.

_IntegerItem_

**How to use**

To use integer item, you will trigger some code to run at the for loop in this implementation.

See below for the code mass required in theory (hypothetically) to make the thing increment.

As well we will change some variables of the effect to denote where the code would run.

`pack-import IntegerItem C:\IntegerItem`

`while IntegerItem.adg => "Display" => Output8 < 72{`

`|    if IntegerItem.adg => "Display" => Output7 > 72{`

`|    |    IntegerItem.adg = "Eight";`

`|    |    Reverb.adv => "DecayTime" = "400ms"`

`|    }`

`|    if IntegerItem.adg => "Display" => Output6 > 72{`

`|    |    IntegerItem.adg = "Seven";`

`|    |    Delay.adv => "FilterWidth" = "6.00Q"`

`|    |}`


`|    if IntegerItem.adg => "Display" => Output5 > 72{`

`|    |    IntegerItem.adg = "Six";`

`|    |    Reverb.adv => "Predelay" = "5.00ms"`

`|    |}`

`|    if IntegerItem.adg = "Display" => Output4 > 72{`

`|    |    IntegerItem.adg = "Five";`

`|    |    Reverb.adv => "Predelay" = "2.50ms";`

`|    |}`

`|    if IntegerItem.adg => "Display" => Output3 > 72{`

`|    |    IntegerItem.adg = "Four";`

`|    |    Delay.adv => "FilterWidth" = "3.14Q";`

`|    |}`

`|    if IntegerItem.adg => "Display" => Output2 > 72{`

`|    |    IntegerItem.adg = "Three";`

`|    |    Reverb.adv => "DecayTime" = "600ms";`

`|    }`

`|    if IntegerItem.adg => "Display" => Output1 > 72{`

`|    |    IntegerItem.adg = "Two";`

`|    |    Reverb.adv => "DecayTime" = "800ms";`

`|    }`

`|    if IntegerItem.adg => "Display" => Output1 < 72 && Output2 < 72{`

`|    |    if IntegerItem.adg => "Display" => Output3 < 72 && Output4 < 72{`

`|    |    |    if IntegerItem.adg => "Display" => Output5 < 72 && Output6 < 72{`

`|    |    |    |    if IntegerItem.adg => "Display" => Output7 < 72 && Output8 < 72{`

`|    |    |    |    |    IntegerItem.adg = "One";`

`|    |    |    |    |    Delay.adv => "FilterWidth" = "2.00Q";`

`|    |    |    |    }`

`|    |    |    }`

`|    |    }`

`|    }`

`}`

What this should do in theory is increment to eight (a single time) and then stay at the eight.

This denotes the code has been used, which is the one time usage profile this effect can achieve.

_Duplication Demo_

**Dupe Description**

This demonstrates self-assembly and is a crucial component of our duope, the revision tracker.

See below for how to demonstrate the initial signaling of the effect and how to assemble it!

`pack-import Duping Demo C:\Duping Demo`

`DUPLICATE Dupe Me && DROP Dupe Me Drop Here;`

`DUPLICATE => "Drop Here" => Dupe Me && DROP Dupe Me Drop Here2;`

`Duping Demo.adg = "Starter";`

`if Duping Demo.adg => "Drop Here2" => "Dupe Me" => "Macro 5" > 72 && "Macro 7" > 72{`

`|    print("third effect assembled.");`

`}`

`RENAME Duping Demo = Duping Demo2;`

`import AIRDROPSYS2`

`DROP AIRDROPSYS2 => "Duping Demo2" => "Drop Here2" => "Dupe Me" PRE;`

`pack-import Duping Demo C:\Duping Demo2`

`C:\Duping Demo`

`REWIRE DROP IT AIRDROP2 => C:\Duping Demo2 => "Duping Demo" => "Dupe Me" POST;`

`C:\Duping Demo2`

`if Duping Demo.adg => "Dupe Me" => "Macro 5" > 72 && "Macro 7" > 72{`

`|    print("rewire success!");`

`}`

What this tried to do is assemble the effect to three then check it with the same effect (unscientific).

What we could use this for is tracking revisions and some slight change to the code allows us 4 depth.

_Master Key_

**Usage Instruction**

This key is meant to be used with its own self as a master key, plus on input activate the junior key.

Also known as the master's keybind this is the primary effect used as the updated key which can...

Of course, without triple usage, the basement key can also open the basement locked areas.

`import Master Key 1`

`import Master Key 2`

`pack-import 4Wag Keybind C\:Team Rocket\KeyTwo`

`pack-import 4Wag Keybind C:\Team Rocket\KeyOne`

`import AIR 23`

`import AIRDROPS`

`import AIRSYSTEM`

`DROP IT AIRSYS3 4Wag Keybind PRE;`

`DROP 23 IT PRINCECD 4Wag Keybind PRE;`

`Master Key 1`

`DROP 23 IT QUEENCD Master Key POST;`

`DROP IT AIRDROPS Master Key PRE;`

`Master Key 2`

`DROP IT 2AIRDROP Master Key POST;`

`C:\TeamRocket\KeyTwo`

`DROP IT AIRSYS1 4Wag Keybind POST;`

`4Wag Keybind.adg = "One";`

`Master Key 1`

`Master Key.adg = "One";`

`C:\Team Rocket\KeyOne`

`if 4Wag Keybind => "Display" => "Output2" > 72{`

`|    print("logged on successfully");`

`}`

What this tries to do is send the basement door the signal from both the basement key and master.

This way if one goes dark the door stays open with just a single device still loaded or whatever have it.

_Master Key 2_

**Vulnerability Description**

This vulnerability in the system exists with the user having the items of, in the following statement.

Keybind, Master Key, 4Wag Keybind all these together generate the applied correct application of it.

Thus, in a small format USB format the assembly would put three separate USB device in serial order.

`import AIR 11`

`import AIR 10`

`import Master Key`

`import Keybind`

`pack-import 4Wag Keybind C:\Users\Public\4Wag`

`Master Key`

`DROP AIR11 ITEM1 Master Key PRE;`

`DROP AIR10 ITEM1 Master Key POST;`

`Keybind`

`DROP AIR11 ITEM2 Keybind POST;`

`C:\Users\Public\4Wag`

`DROP AIR10 ITEM2 4Wag Keybind PRE;`

`Keybind.adg = "Three";`

`if 4Wag Keybind => "Display" => Output4 > 72{`

`|    print("action successful!");`

`}`

This is the usage of the puzzle with the item obtained of the original key, master key, basement key.

This generates the correct signal for a door requiring the usage of two basement keys serially.

_New Keys_

**Usage Directions**

These keys may be used in triple parallel usage to activate the master key signal detection channel.

As well they may be used to activate the basement door on a different door channel than the first.

This wherein only one of the clients is able to activate the basement door but triple signal = master.

`pack-import Basement Key C:\BasementKey1`

`pack-import Basement Key C:\BasementKey2`

`C:\BasementKey1`

`import Grunt Key`

`import Magma Key`

`import Master Key`

`import Old Key`

`import AIR9`

`import AIR8`

`import AIR7`

`import AIR6`

`import AIR5`

`MIDICC1 => "Old Key" => "Two";`

`MIDICC3 => "Grunt Key" = "One";`

`MIDICC14 => "Magma Key" = "One";`

`MIDICC23 => "Master Key" = "Two";`

`MIDICC25 => "Master Key" = "Five";`

`MIDICC64 => "Basement Key" = "One";`

`DROP AIR8 Master Key POST;`

`DROP AIR6 Master Key POST;`

`DROP AIR9 Master Key PRE;`

`DROP AIR7 Master Key PRE;`

`DROP AIR7 ITEM1 Old Key POST;`

`DROP AIR9 ITEM1 Grunt Key POST;`

`DROP AIR9 ITEM2 Magma Key POST;`

`DROP AIR9 ITEM3 4Wag Keybind POST;`

`DROP AIR5 4Wag Keybind POST;`

`if Master Key.adg => "Display" => Output1 > 72{`

`|    print("door opened via triple.");`

`}`

`C:\BasementKey2`

`import Master Key`

`REWIRE DROP AIR5 ITEM1 4Wag Keybind PRE;`

`REWIRE DROP AIR6 Master Key PRE;`

`REWIRE DROP AIR8 ITEM3 4Wag Keybind PRE;`

`if Master Key.adg => "Display" => Output2 > 72{`

`|    print("master door opened.");`

`}`

`if Master Key.adg => "Display" => Output5 > 72{`

`|    print("food ordered by admin.");`

`}`

`if 4Wag Keybind.adg => "Display" => Output2 > 72{`

`|    print("basement door opened.");`

`}`

What this accomplishes is a lot. All three clients together can send a signal to print opened by triple.

Also, there is the capacity at one of the knobs for the master to send a food order at the control 24.

Basement key can open it. Whoever has the old key can also open the basement door with input two.

_96K Demo_

**Description**

Wow, this effect takes like a thread Ripper/i9 latest gen plus probably 64GB ram, not tested!

See below for a description and some example code for how this maybe could be run.

What it attempts to accomplish by default is a redundant system but can be used dually.

`pack-import Basement Key C:\DomainServices\`

`import Old Key`

`import Master Key`

`import 96K Demo`

`import 96K Demo C:\DomainServices\`

`import Magma Key`

`import Grunt Key`

`import AIR (100)`

`import AIR (11)`

`import AIR (77)`

`import AIR (14)`

`import AIR (15)`

`DROP Internal1 96K Demo PRE;`

`DROP AIR (100) AIR (11) PRE;`

`DROP AIRDROPS1 Grunt Key POST;`

`DROP AIRDROPS2 Magma Key POST;`

`DROP AIRDROPS3 4Wag Keybind POST;`

`DROP Lucky 7 96K Demo PRE;`

`DROP Kirtner 96K Demo POST;`

`C:\`

`DROP Magic 8 96K Demo POST;`

`DROP Kirsten Old Key PRE;`

`DROP Red Wine Old Key POST;`

`DROP Hooch Master Key PRE;`

`UNMAP "Ghost Image" = "1","2","3","4","5","6","7","8"`

`C:\DomainServices`

`UNMAP "Ghost Image" = "1","2","3","4","5","6","7","8"`

`C:\DomainServices`

`Magma Key.adg = "Three";`

`Grunt Key.adg = "Three";`

`C:\DomainServices`

`4Wag Keybind.adg = "Three";`

`C:\`

`if 96K Demo => "Chain1" => "Audio Effect Rack" => "Macro 3" > 72{`

`|    C:\DomainServices`

`|    Magma Key.adg = "Three";`

`|    Grunt Key.adg = "Three";`

`|    4Wag Keybind.adg = "Three";`

`|    C:\`

`|    96K Demo => "Ghost Image" = "Three";`

`}`

`if Old Key => "DisplayMain" = "Output3" > 72{`

`|    96K Demo => "Ghost Image" = "Three";`

`|    Old Key.adg = "Three";`

`|    print("Signal Three Passed to Old Key Often, At Least Once!");`

`}`

`MAP 96K Demo => "Ghost Image" 1 = "1" && 2 = "2" && 3 = "3" && 4 = "4";`

`MAP 96K Demo => "Ghost Image" 5 = "5" && 6 = "6" && 7 = "7" && 8 = "8";`

`C:\DomainServices`

`MAP 96K Demo => "Ghost Image" 1 = "1" && 2 = "2" && 3 = "3" && 4 = "4";`

`MAP 96K Demo => "Ghost Image" 5 = "5" && 6 = "6" && 7 = "7" && 8 = "8";`

`C:\`

`Old Key.adg = "Three";`

This tries to pass the signal between the three effects dependent on their chain activation.

It also tries to use the triple activation plus a dependent activation upon that triple activation.

__Tavern__

**Description**

This is the wiki for the tavern which can be assembled with some effects.

`lookup if Sucrose5.adg => Macro 7 > 72{`

`|    import Sucrose5;`

`}`

`if Sucrose5.adg => Macro 7 > 72{`

`|    var c = 1;`

`|    if Sucrose5.adg => Macro7 > 72{`

`|    |    Sucrose5.adg = 1;`

`|    }`

`}`

`var 3 == MIDICC3 = 1 && MIDICC4 = 2 && MIDICC5 = 3 && MIDICC6 = 4;`

`local var C:\GnomeraganAllegiance1 = C:\GnomeraganAllegiance'c+=1'`

`var x = 1;`

`var a = 1;`

`var b = |3|;`

`pack-import Keybind2 |C:\GnomeraganAllegiance1|`

`PREFERENCES`

`SAMPLERATE 96000KHZ`

`EXIT PREFERENCES`

`TOGGLE REC 4 AUDIO`

`REC 4 AUDIO 1;`

`KeybindA.adg = 1 && WAIT 10S;`

`KeybindA.adg = 1,2,|a'<2'| && WAIT 10S;`

`KeybindA.adg = 2,3 && WAIT 10S;`

`KeybindA.adg = 3,4 && WAIT 10S;`

`KeybindA.adg = 4,5|b'<5'| && WAIT 10S;`

`KeybindA.adg = 5,6 && WAIT 10S;`

`KeybindA.adg = 6,7 && WAIT 10S;`

`KeybindA.adg = 7,8 && WAIT 10S;`

`KeybindA.adg = 8;`

`GLOBAL STOP`

`DROP 4-AUDIO 00XY 3 AUDIO 1`

`PLAY 1 3 AUDIO`

`for 1 in x{`

`|    if KeybindA.adg => "Display" => "Output1" > 72{`

`|    |    print("Welcome to the tavern.");`

`|    |    WAIT |11S|;`

`|    }`

`|    if KeybindA.adg => "Display" => "Output2" > 72{`

`|    |    print("What kind of drink?");`

`|    |    WAIT |11S|;`

`|    }`

`|    if KeybindA.adg => "Display" => "Output3" > 72{`

`|    |    print("Food is availible.");`

`|    |    WAIT |11S|;`

`|    }`

`|    if KeybindA.adg => "Display" => "Output4" > 72{`

`|    |    print("Lodge in the cabin.");`

`|    |    WAIT |11S|;`

`|    }`

`|    if KeybindA.adg => "Display" => "Output5" > 72{`

`|    |    print("Do you take any pipe?");`

`|    |    WAIT |11S|;`

`|    }`

`|    if KeybindA.adg => "Display" => "Output6" > 72{`

`|    |    print("Lo, there is the drink.");`

`|    |    WAIT |11S|;`

`|    }`

`|    if KeybindA.adg => "Display" => "Output7" > 72{`

`|    |    print("Enter the tavern again!");`

`|    |    WAIT |11S|;`

`|    }`

`|    if KeybindA.adg => "Display" => "Output8" > 72{`

`|    |    print("Have some more bread!");`

`|    |    WAIT |11S|;`

`|    }`

`}`

Run this once per time expected of the ai scripting. It will script a single time played of the lines of text one after the other.

__Frostivius__

**Description**

Got to have christmas! This is the main effect for triggering christmas when a midi knob at blizzard hq is brought high.

As well they can't just trigger it without triggering it for a real long time unless they glitch it with less than 100s 4 input.

`var d = 0 && MIDICC7 == d = 1;`

`pack-import Digital Canyon Echo C:\Iron_Forge`

`C:\GnomeraganAllegiance'c';`

`C:\Iron_Forge Digital Canyon Echo.als DUPLICATE Digital Canyon Echo && DUPLICATE Digital Canyon Echo && DUPLICATE Digital Canyon Echo && DUPLICATE Digital Canyon Echo && DUPLICATE Digital Canyon Echo && DUPLICATE Digital Canyon Echo && RENAME DUPLICATE_BUFFER 6 1;`

`if d = 1;`

`|    Digital Canyon Echo => "Judy's Recorder" = 4 && WAIT 100S && Judy's Recorder.adg = "Four";`

`}`

`if 1 => "Display" => "Output4" > 72{`

`|    C:\GnomeraganAllegiance'c';`

`|    "11S" = "1111S";`

`|    C:\GnomeraganAllegiance'c';`

`|    import AIR121`

`|    DROP DPS1 KeybindA POST;`

`|    pack-import Keybind2 C:\GnomeraganAllegiance'c''c'`

`|    DROP AIR121 KeybindA PRE;`

`|    if KeybindA.adg => "Output1" > 72{`

`|    |    print("holiday event one");`

`|    |    WAIT 1112S;`

`|    }`

`|     if KeybindA.adg => "Output2" > 72{`

`|    |    print("holiday event two");`

`|    |    WAIT 1112S;`

`|    }`

`|    if KeybindA.adg => "Output3" > 72{`

`|    |    print("holiday event three");`

`|    |    WAIT 1112S;`

`|    }`

`|    if KeybindA.adg => "Output4" > 72{`

`|    |    print("holiday event four");`

`|    |    WAIT 1112S;`

`|    }`

`|    if KeybindA.adg => "Output5" > 72{`

`|    |    print("holiday event five");`

`|    |    WAIT 1112S;`

`|    }`

`|    if KeybindA.adg => "Output6" > 72{`

`|    |    print("holiday event six");`

`|    |    WAIT 1112S;`

`|    }`

`|    if KeybindA.adg => "Output7" > 72{`

`|    |    print("holiday event seven");`

`|    |    WAIT 1112S;`

`|    }`

`|    if KeybindA.adg => "Output8" > 72{`

`|   |    print("holiday event eight");`

`|   |    WAIT 1112S;`

`|   }`

`|    C:\Iron_Forge;`

`}`

`else if 1 => "Display" => "Output4" < 72{`

`|    C:\GnomeraganAllegiance'c';`

`|    "1111S" = "11S";`

`|    C:\Iron_Forge;`

`}`

Anyways this uses a runtime variable to modify the seconds timing of the running inf or very large loop.

__Chat Bot__

**Description**

This is the chat bot which works a million times and no more.

`lazy var d = -1000000`

`pack-import Digital Canyon Echo Trial C:\JudyHops|d+=1<1|`

`Judy's Recorder.adg = 2;`

`WAIT 5S;`

`Judy's Recorder.adg = 2 && Judy's Recorder.adg = 4;`

`WAIT 20S;`

`Judy's Recorder.adg = 4 && Judy's Recorder.adg = 6;`

`WAIT 20S;`

`Judy's Recorder.adg = 6 && Judy's Recorder.adg = 7;`

`WAIT 5S;`

`Judy's Recorder.adg = 7 && Judy's Recorder.adg = 8;`

`WAIT 5S;`

`Judy's Recorder.adg = 8;`

`WAIT 5S;`

`if Judy's Recorder.adg => "Display" => "Output8" < 72{`

`|    if Judy's Recorder.adg => "Display" => "Output2" > 72{`

`|    |    print("Yes.");`

`|    |   WAIT 5S;`

`|    }`

`    if Judy's Recorder.adg => "Display" => "Output4" > 72{`

`    |    print("Alternate.");`

`    |    WAIT 20S;`

`|    }`

`|    if Judy's Recorder.adg => "Display" => "Output6" > 72{`

`|    |    print("Nope.");`

`|    |    WAIT 20S;`

`|    }`

`|    if Judy's Recorder.adg => "Display" => "Output7 > 72"{`

`|    |    print("Feels.");`

`|    |    WAIT 5S;`

`|    }`

`}`

Will just take a little work for a million is all. Like live signal reloading and such.
