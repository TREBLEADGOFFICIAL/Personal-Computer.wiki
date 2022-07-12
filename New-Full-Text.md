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

`No Crime.adg = "Madran2";`

`No Crime.adg = "Corpulus";`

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

__Neuron__

**Introduction**

This is the demo for using the paint as a neuron but it is more meant to prebake some image video net not act as neuron.

As well we may see this uses huge amounts of overall processing power and can't really be implemented easily in the current.

Maybe in the far future we can test if even this system works as it has no weighting besides manual hardcoded weighting at 3 and 5.

See the code below for the exact demo on assembly with the paint used about 100K paint total used but only 10K used in the deepness. 

`import 4Wag Keybind c:\1\`

`import Metallic Pearlescent 1 MIDI`

`GROUP Metallic Pearlescent`

`RENAME Chain 2 && DUPLICATE Audio Effect Rack => "Chain"`

`RENAME Chain 3 && DUPLICATE Audio Effect Rack => "2"`

`DUPLICATE Audio Effect Rack => "3" && DUPLICATE Audio Effect Rack => "3"`

`DUPLICATE Audio Effect Rack => "3" && DUPLICATE Audio Effect Rack => "2"`

`DUPLICATE Audio Effect Rack => "3" && DUPLICATE Audio Effect Rack => "3"`

`DUPLICATE Audio Effect Rack => "3" && DUPLICATE Audio Effect Rack => "3"`

`DUPLICATE Audio Effect Rack => "3" && RENAME 3 Weight1`

`RENAME Weight1 Weight2 && DUPLICATE Audio Effect Rack => "Weight1"`

`RENAME Audio Effect Rack Main Level One`

`MAP Main Level One.adg => Weight2 => "Device On" && 1,2,3,4,5,6,7,8 = 3`

`MAP Main Level One.adg => Weight1 => "Device On" && 1,2,3,4,5,6,7,8 = 5`

`MAP Main Level One.adg => "3" => 1 = 1 && 2 = 2 && 3 = 3 && 4 = 4 && 5 = 5`

`MAP Main Level One.adg => "3" => 6 = 6 && 7 = 7 && 8 = 8`

`MAP Main Level One.adg => "2" => 1 = 1 && 2 = 2 && 3 = 3 && 4 = 4 && 5 = 5`

`MAP Main Level One.adg => "2" => 6 = 6 && 7 = 7 && 8 = 8`

`GROUP Main Level One`

`RENAME Chain Neuron10s && DUPLICATE Audio Effect Rack => "Chain"`

`RENAME Neuron10s Neuron 11 && DUPLICATE Audio Effect Rack => "Neuron10s"`

`RENAME Neuron 11 Neuron 13 && DUPLICATE Audio Effect Rack => "Neuron 11"`

`RENAME Neuron 11 Neuron 14 && DUPLICATE Audio Effect Rack => "Neuron 11"`

`RENAME Neuron 14 Neuron 17 && DUPLICATE Audio Effect Rack => "Neuron 14"`

`RENAME Neuron 17 Neuron 21 && DUPLICATE Audio Effect Rack => "Neuron 17"`

`RENAME Neuron 21 Neuron 24 && DUPLICATE Audio Effect Rack => "Neuron 21"`

`RENAME Neuron 24 Neuron 27 && DUPLICATE Audio Effect Rack => "Neuron 24"`

`RENAME Neuron 27 Neuron 30 && DUPLICATE Audio Effect Rack => "Neuron 27"`

`RENAME Neuron 30 Neuron 33 && DUPLICATE Audio Effect Rack => "Neuron 30"`

`RENAME Neuron 33 Weight 4 && Duplicate Audio Effect Rack => "Neuron 33"`

`RENAME Weight 4 Weight 7 && Duplicate Audio Effect Rack => "Weight 4"`

`RENAME Audio Effect Rack Dua Mon Bruh`

`MAP Dua Mon Bruh.adg => "Weight 4" => "Main Level One" => 1,2,3,4,5,6,7,8 = 3`

`MAP Dua Mon Bruh.adg => "Weight 7" => "Main Level One" => 1,2,3,4,5,6,7,8 = 5`

`RENAME Dua Mon Bruh Dua Mon Bruh 2 && DUPLICATE Dua Mon Bruh`

`GROUP Dua Mon Bruh`

`RENAME Chain Chainz 2pac && DUPLICATE Audio Effect Rack => "Chain"`

`RENAME Chainz 2pac 2pacx && DUPLICATE Audio Effect Rack => "Chainz 2pac"`

`RENAME 2pacx 2pac monitor && DUPLICATE Audio Effect Rack => "2pacx"`

`RENAME 2pac monitor 2 Pakistani && DUPLICATE Audio Effect Rack => "2pac monitor"`

`RENAME 2 Pakistani rapper Tate && DUPLICATE Audio Effect Rack => "2 Pakistani"`

`RENAME rapper Tate Tatiana-tan && DUPLICATE Audio Effect Rack => "rapper Tate"`

`RENAME Tatiana-tan Blyat && DUPLICATE Audio Effect Rack => "Tatiana-tan"`

`RENAME Blyat Space Balls && DUPLICATE Audio Effect Rack => "Blyat"`

`RENAME Space Balls baby monitor && DUPLICATE Audio Effect Rack => "Space Balls"`

`RENAME baby monitor spy tan && DUPLICATE Audio Effect Rack => "Baby Monitor"`

`RENAME Audio Effect Rack Second Depth`

`RENAME Second Depth Second Depth 1 && DUPLICATE Second Depth`

`RENAME Second Depth Third Depth Int`

`GROUP Third Depth Int`

`RENAME Chain Splitter && DUPLICATE Audio Effect Rack => "Chain"`

`RENAME Splitter Boop && DUPLICATE Audio Effect Rack => "Splitter"`

`RENAME Boop Anchor && DUPLICATE Audio Effect Rack => "Boop"`

`RENAME Anchor Cuck && DUPLICATE Audio Effect Rack => "Anchor"`

`RENAME Cuck Cuckler && DUPLICATE Audio Effect Rack => "Cuck"`

`RENAME Cuckler Diaper && DUPLICATE Audio Effect Rack => "Cuckler"`

`RENAME Diaper Delicious && DUPLICATE Audio Effect Rack => "Diaper"`

`RENAME Delicious Disgustang && DUPLICATE Audio Effect Rack => "Delicious"`

`RENAME Disgustang Wiki Waka && DUPLICATE Audio Effect Rack => "Disgustang"`

`RENAME Wiki Waka Zim Zam && DUPLICATE Audio Effect Rack => "Wiki Waka"`

`RENAME Zim Zam Ricko && DUPLICATE Audio Effect Rack => "Zim Zam"`

`RENAME Ricko Snopes && DUPLICATE Audio Effect Rack => "Ricko"`

`MAP Audio Effect Rack => "Snopes" => "Third Depth Int" => 1,2,3,4,5,6,7,8 = 5`

`MAP Audio Effect Rack => "Ricko" => "Third Depth Int" => 1,2,3,4,5,6,7,8, = 3`

`RENAME Audio Effect Rack Third Depth`

`DUPLICATE Third Depth && RENAME Third Depth Third Depth 1`

`GROUP Third Depth && RENAME Third Depth Third Octave`

`RENAME Chain Former && DUPLICATE Audio Effect Rack => "Chain"`

`RENAME Former Woot Wot && DUPLICATE Audio Effect Rack => "Former"`

`RENAME Woot Wot Woot Woot && DUPLICATE Audio Effect Rack => "Woot Wot"`

`RENAME Woot Woot Kind Bud && DUPLICATE Audio Effect Rack => "Woot Woot"`

`RENAME Kind Bud Alfredo Sauce && DUPLICATE Audio Effect Rack => "Kind Bud"`

`RENAME Alfredo Sauce Pooping && DUPLICATE Audio Effect Rack => "Alfredo Sauce"`

`RENAME Pooping Peeing && DUPLICATE Audio Effect Rack => "Pooping"`

`RENAME Peeing Nanny Baby && DUPLICATE Audio Effect Rack => "Peeing"`

`RENAME Nanny Baby Herpes && DUPLICATE Audio Effect Rack => "Nanny Baby"`

`RENAME Herpes Cherry Ebola && DUPLICATE Audio Effect Rack => "Herpes"`

`RENAME Cherry Ebola Sjokaine && DUPLICATE Audio Effect Rack => "Cherry Ebola"`

`RENAME Sjokaine Methy && DUPLICATE Audio Effect Rack => "Sjokaine"`

`MAP Audio Effect Rack => "Sjokaine" => "Third Octave" => 1,2,3,4,5,6,7,8 = 3`

`MAP Audio Effect Rack => "Methy" => "Third Octave" => 1,2,3,4,5,6,7,8 = 5`

`RENAME Audio Effect Rack Maybe Smoking`

`DUPLICATE Maybe Smoking && RENAME Maybe Smoking Fourth Internal`

`GROUP Fourth Internal`

`RENAME Chain Woot Rax && DUPLICATE Audio Effect Rack => "Chain"`

`RENAME Woot Rax Woot Woot Woot && DUPLICATE Audio Effect Rack => "Woot Rax"`

`RENAME Woot Woot Woot fuckin what && DUPLICATE Audio Effect Rack => "Woot Woot Woot"`

`RENAME fuckin what woot woot kek && DUPLICATE Audio Effect Rack => "fuckin what"`

`RENAME woot woot kek Kegel Sheck && DUPLICATE Audio Effect Rack => "woot woot kek"`

`RENAME Kegel Sheck Woot Kek && DUPLICATE Audio Effect Rack => "Kegel Sheck"`

`RENAME Woot Kek Heckling Sheik && DUPLICATE Audio Effect Rack => "Woot Kek"`

`RENAME Heckling Sheik Zelda && DUPLICATE Audio Effect Rack => "Heckling Sheik"`

`RENAME Zelda Furry Friends Forever && DUPLICATE Audio Effect Rack => "Zelda"`

`RENAME Furry Friends Forever FFF && DUPLICATE Audio Effect Rack => "Zelda"`

`RENAME FFF Hentai && DUPLICATE Audio Effect Rack => "FFF"`

`RENAME Hentai Legal && DUPLICATE Audio Effect Rack => "Hentai"`

`MAP Audio Effect Rack => "Hentai" => "Fourth Internal" => 1,2,3,4,5,6,7,8 = 3`

`MAP Audio Effect Rack => "Legal" => "Fourth Internal" => 1,2,3,4,5,6,7,8 = 5`

`RENAME Audio Effect Rack Woot Woot Woot Woot`

What this tries to do is load 100K total paint and send the audio signal between them a la a neuron nerve/wand.

Anyways below further is the code mass and we can see it as well to demonstrate some unknown methods or knowledge.

__Code Mass__

`
import AiR (88)
import Mutesas
import ByteInteger
import Bugfrag (160)
import AiR (44)
import AiR (156)
import AiR (97)
import Muteraf
import AiR (47)
import Giff Paul Keely
import AiR (48)
import Give keely
import AiR (45)
import Mutea51
import AiR (49)
import Muteba
import Bugfrag (25)
import IT Sell Me Slut  
import Muteusaf
import RareDuope2
import TransactionMon
import AiR (11)
import AiR (73)
import AiR (29)
import Mutekegeler
import MACVSOG
import Mutefsb
import DupeCount1
import DupeCount2
import DupeCount3
import Mutegign
import Bugfrag (58)
import Muteuso
import VoiceChat
import AiR (46)
import Muteusa
import Foundation
import AiR (20)
import Keybind1
import Mutetamil
import Keybind2
import Muteruss
import Keybind3
import Muteussocom
import Keybind4
import Muterangers
import Keybind5
import Muteplo
import Keybind6
import Mutecho
import Keybind7
import Mutedavid
import Keybind8
import Mutez62
import Keybind9
import Mutems13
import KeybindA
import Mutema
import KeybindB
import Mutelz
import KeybindC
import Muteca
import KeybindD
import Mutenasa
import KeybindE
import Mutefl
import KeybindF
import Mutefaf
import KeybindG
import Mutecm
import KeybindH
import Mutemy
import AiR (100)
import AiR (36)
import Byte
import ByteStaff
import Core2Duo
import GreenCube
import Sevenless
import Sucrose1
import Sucrose2
import Sucrose3
import Sucrose4
import AllylNitrate
import Octal
import Pentium4
import Nibbler3
import NibblerPC
import Isothiocyanate
import ChowMein
import BytePC
import Malliard
import DoubleStaff
import IntegerItem
import B3
import AiR (28)
import AiR (111)
import AiR (112)
import AiR (124)
import Muteccp
import D16
import Mutensa
import Air Glitch
import Droid Build
import KICK9X9
import WaterSounds
import AiR (89)
import Muteusmc
import IT Preventer
import Mutebaf
import IT Shade Man
import Muterr
import IT Cast Iron Pan
import Mutecsp
import IT Halfling
import Mutera
import PC MalloRusk
guard
var rut = 0
var kookin = 0
var a = 0
var b = 0
var c = 0
var d = 0
var e = 0
var f = 0
var i = 1
var g = 0
var k = 1
var h = 0
var l = 0
var m = 1
var n = 1
var o = 0
var p = 0
var q = 1
var r = 3
var s = 0
var t = 0
var u = 0
var v = 0
var w = 0
var x = 0
var y = 0
var z = 0
MIDICC8 => "KeybindI" => "One,Two";
MIDICC7 => "KeybindG" => "One";
MIDICC4 => "KeybindB" => "One";
MIDICC5 => "KeybindC" => "One,Two";
MIDICC6 => "KeybindF" => "One,Two,Three";
MIDICC9 => "Keybind9" => "One,Two,Three,Four,Five";
MIDICC3 => "Keybind7" => "One,Two,Three,Four";
GROUP "KICK9X9";
DROP VM Breadware => "KICK9X9" POST;
GROUP "B3";
DROP IT Bush Wiz => "B3" POST;
GROUP "AiR (89)";
DROP IT Pons => "AiR (89)" PRE;
DROP AiR (28) => "IT Pons" PRE;
GROUP "IT Cast Iron Pan";
GROUP "VoiceChat";
GROUP "Keybind1";
GROUP "Keybind2";
GROUP "Keybind3";
GROUP "Keybind4";
GROUP "Keybind5";
GROUP "Keybind6";
GROUP "Keybind7";
GROUP "Keybind8";
GROUP "Keybind9";
GROUP "KeybindA";
GROUP "KeybindB";
GROUP "KeybindC";
GROUP "KeybindD";
GROUP "KeybindE";
GROUP "KeybindF";
GROUP "KeybindG";
GROUP "KeybindH";
GROUP "KeybindI";
GROUP "DupeCount1";
GROUP "DupeCount2";
GROUP "DupeCount3";
GROUP "WaterSounds";
DROP AiR (124) => "DupeCount3";
DROP IT Wattson => "Byte" => "Class Utilizer" PRE;
DROP AiR (97) => "KeybindI" POST;
DROP AiR (156) => "KeybindF" POST;
DROP IT Weed => "KeybindH" PRE;
DROP VM WakMachin => "KeybindH" PRE;
DROP AiR (44) => "KeybindG" POST;
DROP AiR (36) => "KeybindB" POST;
DROP AiR (100) => "KeybindC" POST;
DROP Bugfrag (140) => "Keybind9" POST;
DROP VM Venerable => "KeybindA" PRE;
DROP Bugfrag (25) => "Keybind7" POST;
DROP OK Christ => "Keybind8" PRE;
DROP AiR (73) => "Keybind5" POST;
DROP IT Redstone => "Keybind6" PRE:
DROP AiR (20) => "Keybind1" POST;
DROP IT Hazeddan => "Keybind2" PRE;
DROP AiR (29) => "Keybind3" POST;
DROP IT Rectal Butt => "Keybind4" PRE;
DROP AiR (11) => "WaterSounds" POST;
DROP 3Comms => "DupeCount1" PRE;
DROP AiR (111) => "DupeCount1" POST;
DROP AiR (112) => "DupeCount2" POST;
DROP VMDupe Bomb => "DupeCount2" PRE;
DROP VM Followers => "DupeCount3" PRE;
DROP WD Nigger => "KeybindD" PRE;
DROP IT Toloberone => "WD Nigger" PRE;
DROP AiR (45) => "KeybindD" POST;
DROP AiR (46) => "KeybindA" POST;
DROP AiR (47) => "Keybind8" POST;
DROP AiR (48) => "VoiceChat" POST;
DROP AiR (49) => "IT Cast Iron Pan" POST;
DROP IT Hazeddan => "KeybindE" PRE;
DROP IT Xotic Char => "KeybindE" PRE;
DROP IT Thermodyn => "KeybindE" PRE;
DROP SD caching Ingu => "KeybindE" PRE;
Keybind5.adg = 1,2,3;
Keybind1.adg = "One,Two,Three,Four,Five";
Keybind3.adg = "One,Two,Three,Four,Five,Six,Seven";
GROUP IT Preventer;
DROP IT Waka Waka => "IT Preventer" POST;
DROP IT Std Loaf => "KeybindH" PRE;
WaterSounds.adg = 1;
WAIT 1s;
WaterSounds.adg = 1;
func() maccadonaldz{
    ByteInteger.adg => "Inpins1" = "One";
    if ByteInteger.adg => "Display0" => Output1 > 72{
        ByteInteger.adg => "Inpins1" = "One";
        for 1 in 30{
            MoveForward();
        }
        TurnRight();
        ToggleSwitch();
        TurnLeft();
        TurnLeft();
        ToggleSwitch();
        for 1 in 72{
            MoveForward();
            CollectGem();
            if ByteInteger.adg => "Display0" => Output8 > 72{
                ByteInteger.adg = "One,Two,Three,Four,Five,Six,Seven,Eight";
                if ByteInteger.adg => "Display" => Int8 > 72{
                    ByteInteger.adg => "Inpins2" = "Uno,Dos,Tres,Quatro,Cinco,Ses,Siete,Ocho";
                }
                if ByteInteger.adg => "Display" => Int7 > 72{
                    ByteInteger.adg => "Inpins2" = "Ocho";
                }
                if ByteInteger.adg => "Display" => Int6 > 72{
                    ByteInteger.adg => "Inpins2" = "Siete";
                }
                if ByteInteger.adg => "Display" => Int5 > 72{
                    ByteInteger.adg => "Inpins2" = "Ses";
                }
                if ByteInteger.adg => "Display" => Int4 > 72{
                    ByteInteger.adg => "Inpins2" = "Cinco";
                }
                if ByteInteger.adg => "Display" => Int3 > 72{
                    ByteInteger.adg => "Inpins2" = "Quatro";
                }
                if ByteInteger.adg => "Display" => Int2 > 72{
                    ByteInteger.adg => "Inpins2" = "Tres";
                }
                if ByteInteger.adg => "Display" => Int1 > 72{
                    ByteInteger.adg => "Inpins2" = "Dos";
                }
                if ByteInteger.adg => "Display" => Int1 < 72 && Int2 < 72 && Int3 < 72 && Int4 < 72 && Int5 < 72 && Int6 < 72{
                    if ByteInteger.adg => "Display" => Int7 < 72 && Int8 < 72{
                        ByteInteger.adg => "Inpins2" = "Uno";
                    }
                }
            }
            if ByteInteger.adg => "Display0" => Output6 > 72{
                ByteInteger.adg => "Inpins1" = "Seven,Eight";
            }
            if ByteInteger.adg => "Display0" => Output5 > 72{
                ByteInteger.adg => "Inpins1" = "Six";
            }
            if ByteInteger.adg => "Display0" => Output4 > 72{
                ByteInteger.adg => "Inpins1" = "Five";
            }
            if ByteInteger.adg => "Display0" => Output3 > 72{
                ByteInteger.adg => "Inpins1" = "Four";
            }
            if ByteInteger.adg => "Display0" => Output2 > 72{
                ByteInteger.adg => "Inpins1" = "Three";
            }
            if ByteInteger.adg => "Display0" => Output1 > 72{
                ByteInteger.adg => "Inpins1" = "Two";
            }
            if ByteInteger.adg => "Display0" => Output1 < 72 && Output2 < 72 && Output3 < 72 && Output4 < 72{
                if ByteInteger.adg => "Display0" => Output5 < 72 && Output6 < 72 && Output7 < 72 && Output8 < 72{
                    ByteInteger.adg => "Inpins1" = "One";
                }
            }
            TurnLeft();
            TurnLeft();
            for 1 in 77{
                MoveForward();
                CollectGem();
            }
            TurnRight();
            TurnRight();
            for 1 in 5{
                MoveForward();
            }
            TurnLeft();
            for 1 in 30{
                MoveForward();
            }
            TurnLeft();
            TurnLeft();
        }
    }
}
func() byte{
    Byte.adg => "Goto Dickies" = 1,2,3,4;
    if Byte.adg => "Goto Dickies" => "Rad Display" => Output4 > 72{
        Byte.adg => "Goto Dickies" = 5,6,7,8;
    }
    if Byte.adg => "Goto Dickies" => "Rad Display" => Output8 > 72 && Output4 > 72{
        for 1 in 18{
            MoveForward();
        }
        TurnLeft();
        ToggleSwitch();
        while WhileToggleSwitch = false{
            ToggleSwitch();
            MoveForward();
        }
        else if WhileToggleSwitch = true{
            for 1 in 16{
                MoveForward();
                CollectGem();
                if Byte.adg => "Jack Dorge" => "Display" => Output4 > 72{
                    if Byte.adg => "Jack Dorge" => "Display" => Output8 > 72{
                        Byte.adg => "Jack Dorge" = "Five,Six,Seven,Eight";
                    }
                    if Byte.adg => "Jack Dorge" => "Display" => Output7 > 72{
                        Byte.adg => "Jack Dorge" = "Eight";
                    }
                    if Byte.adg => "Jack Dorge" => "Display" => Output6 > 72{
                        Byte.adg => "Jack Dorge" = "Seven";
                    }
                    if Byte.adg => "Jack Dorge" => "Display" => Output5 > 72{
                        Byte.adg => "Jack Dorge" = "Six";
                    }
                    if Byte.adg => "Jack Dorge" => "Display" => Output5 < 72 && Output6 < 72 && Output7 < 72 && Output8 < 72{
                        Byte.adg => "Jack Dorge" = "Five";
                    }
                    if Byte.adg => "Jack Dorge" => "Display" => Output4 > 72{ 
                        Byte.adg => "Jack Dorge" = "One,Two,Three,Four";
                    }
                }
                if Byte.adg => "Jack Dorge" => "Display" => Output3 > 72{
                    Byte.adg => "Jack Dorge" = "Four";
                }
                if Byte.adg => "Jack Dorge" => "Display" => Output2 > 72{
                    Byte.adg => "Jack Dorge" = "Three";
                }
                if Byte.adg => "Jack Dorge" => "Display" => Output1 > 72{
                    Byte.adg => "Jack Dorge" = "Two";
                }
                if Byte.adg => "Jack Dorge" => "Display" => Output1 < 72 && Output2 < 72 && Output3 < 72 && Output4 < 72{
                    Byte.adg => "Jack Dorge" = "One";
                }
            }
            TurnLeft();
            TurnLeft();
            for 1 in 16{
                MoveForward();
            }
            ToggleSwitch();
            while WhileToggleSwitch = true{
                MoveForward();
                ToggleSwitch();
            }
            ToggleSwitch();
            if WhileToggleSwitch = false{
                TurnRight();
                for 1 in 18{
                    MoveForward();
                }
                TurnLeft();
                TurnLeft();
            }
            else if WhileToggleSwitch = true{
                ToggleSwitch();
                MoveForward();
                if Byte.adg => "Jack Dorge" => "Display" => Output5 > 72{
                    for 1 in 4{
                        MoveForward();
                        CollectGem();
                        if Byte.adg => "Jack Dorge" => "Display" => Output8 > 72{
                            Byte.adg => "Jack Dorge" = "Six,Seven,Eight";
                        }
                        if Byte.adg => "Jack Dorge" => "Display" => Output7 > 72{
                            Byte.adg => "Jack Dorge" = "Eight";
                        }
                        if Byte.adg => "Jack Dorge" => "Display" => Output6 > 72{
                            Byte.adg => "Jack Dorge" = "Seven";
                        }
                        if Byte.adg => "Jack Dorge" => "Display" => Output5 > 72{
                            Byte.adg => "Jack Dorge" = "Six";
                        }
                    }
                    MoveForward();
                    TurnRight();
                    TurnRight();
                    for 1 in 5{
                        MoveForward();
                    }
                    TurnLeft();
                    for 1 in 18{
                        MoveForward();
                    }
                    TurnLeft();
                    TurnLeft();
                }
            }
        }
    }
    Byte.adg => "Goto Dickies" = 1,2,3,4,5,6,7,8;
    Byte.adg => "Video Edit 17" = "One";
    if Byte.adg => "Video Edit 17" => "Outputdisp" => Output1 > 72{
        for 1 in 19{
            MoveForward();
        }
        TurnRight();
        ToggleSwitch();
        while WhileToggleSwitch = false{
            MoveForward();
            ToggleSwitch();
            if WhileToggleSwitch = true{
                MoveForward();
                for 1 in 4{
                    MoveForward();
                    CollectGem();
                    if Byte.adg => "Video Edit 17" => "Outputdisp" => Output4 > 72{
                        Byte.adg => "Video Edit 17" = "Two,Three,Four";
                    }
                    if Byte.adg => "Video Edit 17" => "Outputdisp" => Output3 > 72{
                        Byte.adg => "Video Edit 17" = "Four";
                    }
                    if Byte.adg => "Video Edit 17" => "Outputdisp" => Output2 > 72{
                        Byte.adg => "Video Edit 17" = "Three";
                    }
                    if Byte.adg => "Video Edit 17" => "Outputdisp" => Output1 > 72{
                        Byte.adg => "Video Edit 17" = "Two";
                    }
                }
            }
            TurnLeft();
            TurnLeft();
            for 1 in 4{
                MoveForward();
                ToggleSwitch();
                if WhileToggleSwitch = true{
                    MoveForward();
                    TurnLeft();
                    for 1 in 19{
                        MoveForward();
                    }
                    TurnRight();
                    TurnRight();
                }
            }
            for 1 in 19{
                MoveForward();
            }
            TurnLeft();
            ToggleSwitch();
            while WhileToggleSwitch = false{
                MoveForward();
                ToggleSwitch();
                if WhileToggleSwitch = true{
                    for 1 in 16{
                        MoveForward();
                        CollectGem();
                        if Byte.adg => "Neopets" => "Hazed Kidz Bop" => Output4 > 72{
                            Byte.adg => "Neopets" = "One,Two,Three,Four";
                            if Byte.adg => "Neopets" => "Hazed Kidz Bop" => Output8 > 72{
                                Byte.adg => "Neopets" = "Five,Six,Seven,Eight";
                            }
                            if Byte.adg => "Neopets" => "Hazed Kidz Bop" => Output7 > 72{
                                Byte.adg => "Neopets" = "Eight";
                            }
                            if Byte.adg => "Neopets" => "Hazed Kidz Bop" => Output6 > 72{
                                Byte.adg => "Neopets" = "Seven";
                            }
                            if Byte.adg => "Neopets" => "Hazed Kidz Bop" => Output5 > 72{
                                Byte.adg => "Neopets" = "Six";
                            }
                            if Byte.adg => "Neopets" => "Hazed Kidz Bop" => Output4 > 72 && Output5 < 72{
                                if Byte.adg => "Neopets" => "Hazed Kidz Bop" => Output6 < 72 && Output7 < 72 && Output8 < 72{
                                    Byte.adg => "Neopets" = "Five";
                                }
                            } 
                        }
                        if Byte.adg => "Neopets" => "Hazed Kidz Bop" => Output3 > 72{
                            Byte.adg => "Neopets" = "Four";
                        }
                        if Byte.adg => "Neopets" => "Hazed Kidz Bop" => Output2 > 72{
                            Byte.adg => "Neopets" = "Three";
                        }
                        if Byte.adg => "Neopets" => "Hazed Kidz Bop" => Output1 > 72{
                            Byte.adg => "Neopets" = "Two";
                        }
                        if Byte.adg => "Neopets" => "Hazed Kidz Bop" => Output1 < 72 && Output2 < 72 && Output3 < 72 && Output4 < 72{
                            Byte.adg => "Neopets" = "One";
                        }
                    }
                    Byte.adg => "Neopets" = "One,Five";
                }
                TurnLeft();
                TurnLeft();
                ToggleSwitch();
                while WhileToggleSwitch = false{
                    ToggleSwitch();
                    if WhileToggleSwitch = true{
                        MoveForward();
                        MoveForward();
                        MoveForward();
                        ToggleSwitch();
                        if WhileToggleSwitch = true{
                            MoveForward();
                            ToggleSwitch();
                            if WhileToggleSwitch = false{
                                MoveForward();
                                TurnRight();
                                for 1 in 19{
                                    MoveForward();
                                }
                                TurnLeft();
                                TurnLeft();
                                }
                            }
                        }
                    }
                    else if WhileToggleSwitch = false{
                        for 1 in 5{
                            MoveForward();
                        }
                        ToggleSwitch();
                        MoveForward();
                        MoveForward();
                        TurnRight();
                        for 1 in 19{
                            MoveForward();
                        }
                        TurnLeft();
                        TurnLeft();
                    }
                }
            }
        }
    }
    Byte.adg => "Video Edit 17" = "One";
    Byte.adg => "Neopets" = "Five";
    if Byte.adg => "Neopets" => "Hazed Kidz Bop" => Output5 > 72{
        for 1 in 20{
            MoveForward();
        }
        TurnLeft();
        ToggleSwitch();
        for 1 in 5{
            MoveForward();
            CollectGem;
            if Byte.adg => "Video Edit 17" => "Outputdisp" => Output8 > 72{
                Byte.adg => "Video Edit 17" = "Five,Six,Seven,Eight";
            }
            if Byte.adg => "Video Edit 17" => "Outputdisp" => Output7 > 72{
                Byte.adg => "Video Edit 17" = "Eight";
            }
            if Byte.adg => "Video Edit 17" => "Outputdisp" => Output6 > 72{
                Byte.adg => "Video Edit 17" = "Seven";
            }
            if Byte.adg => "Video Edit 17" => "Outputdisp" => Output5 > 72{
                Byte.adg => "Video Edit 17" = "Six";
            }
            if Byte.adg => "Video Edit 17" => "Outputdisp" => Output5 < 72 && Output6 < 72 && Output7 < 72 && Output8 < 72{
                Byte.adg => "Video Edit 17" = "Five";
            }
        }
        TurnLeft();
        TurnLeft();
        for 1 in 3{
            ToggleSwitch();
            MoveForward();
        }
        ToggleSwitch();
        MoveForward();
        MoveForward();
        ToggleSwitch();
        MoveForward();
        for 1 in 5{
            MoveForward();
            CollectGem();
            if Byte.adg => "Core 2 Duo" => "boards.420chan.org/hooch" => Output4 > 72{
                Byte.adg => "Core 2 Duo" = "One,Two,Three,Four";
            }
            if Byte.adg => "Core 2 Duo" => "boards.420chan.org/hooch" => Output3 > 72{
                Byte.adg => "Core 2 Duo" = "Four";
            }
            if Byte.adg => "Core 2 Duo" => "boards.420chan.org/hooch" => Output2 > 72{
                Byte.adg => "Core 2 Duo" = "Three";
            }
            if Byte.adg => "Core 2 Duo" => "boards.420chan.org/hooch" => Output1 > 72{
                Byte.adg => "Core 2 Duo" = "Two";
            }
            if Byte.adg => "Core 2 Duo" => "boards.420chan.org/hooch" => Output1 < 72 && Output2 < 72 && Output3 < 72 && Output4 < 72{
                Byte.adg => "Core 2 Duo" = "One";
            }
        }
        TurnLeft();
        for 1 in 20{
            MoveForward();
        }
        TurnLeft();
        TurnLeft();
        Byte.adg => "Neopets" = "Five";
    }
    if Byte.adg => "Optimus" => "TD-Display" => Output1 < 72  && Output2 < 72 && Output3 < 72 && Output4 < 72{
        Byte.adg => "Optimus" = "One";
        for 1 in 21{
            MoveForward();
        }
        TurnLeft();
        ToggleSwitch();
        while WhileToggleSwitch = true{
            MoveForward();
            ToggleSwitch();
        }
        for 1 in 20{
            MoveForward();
            CollectGem();
            if Byte.adg => "Optimus" => "TD-Display" => Output4 > 72{
                Byte.adg => "Optimus" = "Four,Three,Two,One";
            }
            if Byte.adg => "Optimus" => "TD-Display" => Output3 > 72{
                Byte.adg => "Optiumus" = "Four";
            }
            if Byte.adg => "Optimus" => "TD-Display" => Output2 > 72{
                Byte.adg => "Optimus" = "Three";
            }
            if Byte.adg => "Optimus" => "TD-Display" => Output1 > 72{
                Byte.adg => "Optimus" = "Two";
            }
            if Byte.adg => "Optimus" => "TD-Display" => Output1 < 72 && Output2 < 72 && Output3 < 72 && Output4 < 72{
                Byte.adg => "Optimus" = "One";
            }
        }
        Byte.adg => "Optimus" = "One,Two";
        TurnLeft();
        TurnLeft();
        ToggleSwitch();
        while WhileToggleSwitch = true{
            ToggleSwitch();
            if WhileToggleSwitch = true{
                MoveForward();
            }
            else if WhileToggleSwitch = true{
                ToggleSwitch();
            }
        }
        MoveForward();
        ToggleSwitch();
        while WhileToggleSwitch = true{
            MoveForward();
            ToggleSwitch();
            if WhileToggleSwitch = false{
                for 1 in 25{
                    MoveForward();
                    CollectGem();
                    if Byte.adg => "Optimus" => "TD-Display" => Output8 > 72{
                        Byte.adg => "Optimus" = "Five,Six,Seven,Eight";
                    }
                    if Byte.adg => "Optimus" => "TD-Display" => Output7 > 72{
                        Byte.adg => "Optimus" = "Eight";
                    }
                    if Byte.adg => "Optimus" => "TD-Display" => Output6 > 72{
                        Byte.adg => "Optimus" = "Seven";
                    }
                    if Byte.adg => "Optimus" => "TD-Display" => Output5 > 72{
                        Byte.adg => "Optimus" = "Six";
                    }
                    if Byte.adg => "Optimus" => "TD-Display" => Output5 < 72 && Output6 < 72 && Output7 < 72 && Output8 < 72{
                        Byte.adg => "Optimus" = "Five";
                    }
                }
                Byte.adg => "Optimus" = "Five";
                TurnRight();
                TurnRight();
                ToggleSwitch();
                while WhileToggleSwitch = true{
                    MoveForward();
                    ToggleSwitch();
                }
                MoveForward();
                ToggleSwitch();
                if WhileToggleSwitch = false{
                    for 1 in 6{
                        MoveForward();
                    }
                    TurnLeft();
                    for 1 in 21{
                        MoveForward();
                    }
                    TurnLeft();
                    TurnLeft();
                }
            }
        }
    }
    Byte.adg => "Drumlogic" = "One";
    if Byte.adg => "Drumlogic" => "Outputdisp" => Output1 > 72{
        Byte.adg => "Drumlogic" = "One";
        for 1 in 22{
            MoveForward();
        }
        TurnLeft();
        ToggleSwitch();
        TurnLeft();
        TurnLeft();
        ToggleSwitch();
        for 1 in 16{
            MoveForward();
            CollectGem();
            if Byte.adg => "Drumlogic" => "Outputdisp" => Output4 > 72{
                if Byte.adg => "Drumlogic" => "Outputdisp" => Output8 > 72{
                    Byte.adg => "Drumlogic" => "Five,Six,Seven,Eight";
                }
                if Byte.adg => "Drumlogic" => "Outputdisp" => Output7 > 72{
                    Byte.adg => "Drumlogic" = "Eight";
                }
                if Byte.adg => "Drumlogic" => "Outputdisp" => Output6 > 72{
                    Byte.adg => "Drumlogic" = "Seven";
                }
                if Byte.adg => "Drumlogic" => "Outputdisp" => Output5 > 72{
                    Byte.adg => "Drumlogic" = "Six";
                }
                if Byte.adg => "Drumlogic" => "Outputdisp" => Output4 > 72{
                    Byte.adg => "Drumlogic" = "One,Two,Three,Four";
                    if Byte.adg => "Drumlogic" => "Outputdisp" => Output5 < 72 && Output6 < 72 && Output7 < 72 && Output8 < 72{
                        Byte.adg => "Drumlogic" = "Five";
                    }
                }
            }
            if Byte.adg => "Drumlogic" => "Outputdisp" => Output3 > 72{
                Byte.adg => "Drumlogic" = "Four";
            }
            if Byte.adg => "Drumlogic" => "Outputdisp" => Output2 > 72{
                Byte.adg => "Drumlogic" = "Three";
            }
            if Byte.adg => "Drumlogic" => "Outputdisp" => Output1 > 72{
                Byte.adg => "Drumlogic" = "Two";
            }
            if Byte.adg => "Drumlogic" => "Outputdisp" => Output1 < 72 && Output2 < 72 && Output3 < 72 && Output4 < 72{
                Byte.adg => "Drumlogic" = "One";
            }
        }
        for 1 in 21{
            MoveForward();
            CollectGem();
        }
        TurnRight();
        TurnRight();
        for 1 in 5{
            MoveForward();
        }
        TurnRight();
        for 1 in 22{
            MoveForward();
        }
        TurnLeft();
        TurnLeft();
    }
    if Byte.adg => "Class Utilizer" => "Former" => "EuphorX" => Dota2 > 72{
        Byte.adg => "Class Utilizer" = "One,Two,Three";
    }
    if Byte.adg => "Class Utilizer" => "Display1" => Output3 > 72{
        TurnLeft();
        TurnLeft();
        ToggleSwitch();
        TurnRight();
        TurnRight();
        for 1 in 23{
            MoveForward();
        }
        TurnLeft();
        ToggleSwitch();
        TurnRight();
        TurnRight();
        ToggleSwitch();
        for 1 in 5{
            MoveForward();
            CollectGem();
            if Byte.adg => "Class Utilizer" => "Display1" => Output8 > 72{
                Byte.adg => "Class Utilizer" = "Five,Six,Seven,Eight";
            }
            if Byte.adg => "Class Utilizer" => "Display1" => Output7 > 72{
                Byte.adg => "Class Utilizer" = "Eight";
            }
            if Byte.adg => "Class Utilizer" => "Display1" => Output6 > 72{
                Byte.adg => "Class Utilizer" = "Seven";
            }
            if Byte.adg => "Class Utilizer" => "Display1" => Output5 > 72{
                Byte.adg => "Class Utilizer" = "Six";
            }
            if Byte.adg => "Class Utilizer" => "Display1" => Output5 < 72 && Output6 < 72 && Output7 < 72 && Output8 < 72{
                Byte.adg => "Class Utilizer" = "Five";
            }
        }
        TurnLeft();
        TurnLeft();
        for 1 in 6{
            MoveForward();
        }
        for 1 in 4{
            MoveForward();
            CollectGem();
        }
        TurnLeft();
        TurnLeft();
        for 1 in 5{
            MoveForward();
            ToggleSwitch();
        }
        ToggleSwitch();
        TurnRight();
        for 1 in 23{
            MoveForward();
        }
        TurnLeft();
        TurnLeft();
        Byte.adg => "Class Utilizer" = "Three";
    }
    Byte.adg => "Asphyxiate" = "One";
    if Byte.adg => "Asphyxiate" => "Display" => Output1 > 72{
        for 1 in 24{
            MoveForward();
        }
        TurnLeft();
        ToggleSwitch();
        TurnRight();
        TurnRight();
        ToggleSwitch();
        for 1 in 4{
            MoveForward();
            CollectGem();
        }
        TurnLeft();
        TurnLeft();
        for 1 in 12{
            MoveForward();
            CollectGem();
            if Byte.adg => "Asphyxiate" => "Display" => Output4 > 72{
                Byte.adg => "Asphyxiate" = "Two,Three,Four";
                if Byte.adg => "Asphyxiate" => "Display" => Output8 > 72{
                    Byte.adg => "Asphyxiate" = "Five,Six,Seven,Eight";
                }
                if Byte.adg => "Asphyxiate" => "Display" => Output7 > 72{
                    Byte.adg => "Asphyxiate" = "Eight";
                }
                if Byte.adg => "Asphyxiate" => "Display" => Output6 > 72{
                    Byte.adg => "Asphyxiate" = "Seven";
                }
                if Byte.adg => "Asphyxiate" => "Display" => Output5 > 72{
                    Byte.adg => "Asphyxiate" = "Six";
                }
                if Byte.adg => "Asphyxiate" => "Display" => Output4 > 72{
                    if Byte.adg => "Asphyxiate" => "Display" => Output5 < 72 && Output6 < 72 && Output7 < 72{
                        if Byte.adg => "Asphyxiate" => "Display" = Output8 > 72{
                            Byte.adg => "Asphyxiate" = "Five,Six,Seven,Eight";
                        }
                        else if Byte.adg => "Asphyxiate" => "Display" => Output5 < 72 && Output6 < 72 && Output7 < 72 && Output8 < 72{
                            Byte.adg => "Asphyxiate" = "Five";
                        }
                    }
                }
            }
            if Byte.adg => "Asphyxiate" => "Display" => Output3 > 72{
                Byte.adg => "Asphyxiate" => "Four";
            }
            if Byte.adg => "Asphyxiate" => "Display" => Output2 > 72{
                Byte.adg => "Asphyxiate" => "Three";
            }
            if Byte.adg => "Asphyxiate" => "Display" => Output1 > 72{
                Byte.adg => "Asphyxiate" = "Two";
            }
        }
        TurnRight();
        TurnRight();
        for 1 in 17{
            MoveForward();
        }
        TurnRight();
        for 1 in 24{
            MoveForward();
        }
        TurnLeft();
        TurnLeft();
    }
    if Byte.adg => "Asphyxiate" => "Display" => Output1 > 72{
        Byte.adg => "Nibbler" = "One";
        if Byte.adg => "Nibbler" => "Display" => Output1 > 72{
            for 1 in 25{
                MoveForward();
            }
            TurnLeft();
            ToggleSwitch();
            TurnRight();
            TurnRight();
            ToggleSwitch();
            for 1 in 12{
                MoveForward();
                CollectGem();
                if Byte.adg => "Nibbler" => "Display" => Output4 > 72{
                    if Byte.adg => "Nibbler" => "Display" => Output8 > 72{
                        Byte.adg => "Nibbler" = "Five,Six,Seven,Eight";
                    }
                    if Byte.adg => "Nibbler" => "Display" => Output7 > 72{
                        Byte.adg => "Nibbler" = "Eight";
                    }
                    if Byte.adg => "Nibbler" => "Display" => Output6 > 72{
                        Byte.adg => "Nibbler" = "Seven";
                    }
                    if Byte.adg => "Nibbler" => "Display" => Output5 > 72{
                        Byte.adg => "Nibbler" = "Six";
                    }
                    if Byte.adg => "Nibbler" => "Display" => Output5 < 72 && Output6 < 72 && Output7 < 72 && Output8 < 72{
                        Byte.adg => "Nibbler" = "Five";
                    }
                    if Byte.adg => "Nibbler" => "Display" => Output4 > 72{
                        Byte.adg => "Nibbler" = "Two,Three,Four";
                    }
                }
                if Byte.adg => "Nibbler" => "Display" => Output3 > 72{
                    Byte.adg => "Nibbler" = "Four";
                }
                if Byte.adg => "Nibbler" => "Display" => Output2 > 72{
                    Byte.adg => "Nibbler" = "Three";
                }
                if Byte.adg => "Nibbler" => "Display" => Output1 > 72{
                    Byte.adg => "Nibbler" = "Two";
                } 
            }
            TurnLeft();
            TurnLeft();
            for 1 in 17{
                MoveForward();
                CollectGem();
            }
            TurnRight();
            TurnRight();
            for 1 in 5{
                MoveForward();
            }
            TurnRight();
            for 1 in 24{
                MoveForward();
            }
            TurnRight();
            TurnRight();
        }
    }
    Byte.adg => "Nibbler" = "One";
    Byte.adg => "Asphyxiate" = "One";
    Byte.adg => "SETHPROC" = "One";
    if Byte.adg => "SETHPROC" => "HassDisplay" => Output1 > 72{
        Byte.adg => "SETHPROC" = "One";
        for 1 in 25{
            MoveForward();
        }
        TurnLeft();
        ToggleSwitch();
        TurnRight();
        TurnRight();
        ToggleSwitch();
        for 1 in 16{
            MoveForward();
            CollectGem();
            if Byte.adg => "SETHPROC" => "Display" => Output4 > 72{
                if Byte.adg => "SETHPROC" => "Display" => Output8 > 72{
                    Byte.adg => "SETHPROC" = "Five,Six,Seven,Eight";
                }
                if Byte.adg => "SETHPROC" => "Display" => Output7 > 72{
                    Byte.adg => "SETHPROC" = "Eight";
                }
                if Byte.adg => "SETHPROC" => "Display" => Output6 >  72{
                    Byte.adg => "SETHPROC" = "Seven";
                }
                if Byte.adg => "SETHPROC" => "Display" => Output5 > 72{
                    Byte.adg => "SETHPROC" = "Six";
                }
                if Byte.adg => "SETHPROD" => "Display" => Output4 > 72{
                    Byte.adg => "SETHPROC" = "One,Two,Three,Four";
                }
            }
            if Byte.adg => "SETHPROC" => "Display" => Output3 > 72{
                Byte.adg => "SETHPROC" = "Four";
            }
            if Byte.adg => "SETHPROC" => "Display" => Output2 > 72{
                Byte.adg => "SETHPROC" = "Three";
            }
            if Byte.adg => "SETHPROC" => "Display" => Output1 > 72{
                Byte.adg => "SETHPROC" = "Two";
            }
            if Byte.adg => "SETHPROC" => "Display" => Output1 < 72 && Output2 < 72 && Output3 < 72 && Output4 < 72{
                Byte.adg => "SETHPROC" = "One";
            }
        }
        Byte.adg => "SETHPROC" = "One,Five";
        TurnLeft();
        TurnLeft();
        for 1 in 21{
            MoveForward();
            CollectGem();
        }
        TurnRight();
        TurnRight();
        for 1 in 5{
            MoveForward();
        }
        TurnRight();
        for 1 in 25{
            MoveForward();
        }
        TurnLeft();
        TurnLeft();
    }
    Byte.adg => "Processor" = "One";
    if Byte.adg => "Processor" => "Display2" => Output1 > 72{
        for 1 in 26{
            MoveForward();
        }
        TurnLeft();
        ToggleSwitch();
        TurnRight();
        TurnRight();
        ToggleSwitch();
        for 1 in 12{
            MoveForward();
            CollectGem();
            if Byte.adg => "Processor" => "Display2" => Output4 > 72{
                if Byte.adg => "Processor" => "Display2" => Output8 > 72{
                    Byte.adg => "Processor" = "Five,Six,Seven,Eight";
                }
                if Byte.adg => "Processor" => "Display2" => Output7 > 72{
                    Byte.adg => "Processor" = "Eight";
                }
                if Byte.adg => "Processor" => "Display2" => Output6 > 72{
                    Byte.adg => "Processor" = "Seven";
                }
                if Byte.adg => "Processor" => "Display2" => Output5 > 72{
                    Byte.adg => "Processor" = "Six";
                }
                if Byte.adg => "Processor" => "Display2" => Output4 > 72{
                    Byte.adg => "Processor" = "Two,Three,Four";
                }
            }
            if Byte.adg => "Processor" => "Display2" => Output3 > 72{
                Byte.adg => "Processor" = "Four";
            }
            if Byte.adg => "Processor" => "Display2" => Output2 > 72{
                Byte.adg => "Processor" = "Three";
            }
            if Byte.adg => "Processor" => "Display2" => Output1 > 72{
                Byte.adg => "Processor" = "Two";
            }
        }
        Byte.adg => "Processor" = "Two,Five";
        TurnLeft();
        TurnLeft();
        for 1 in 17{
            MoveForward();
            CollectGem();
        }
        TurnLeft();
        TurnLeft();
        for 1 in 5{
            MoveForward();
            CollectGem();
        }
        TurnRight();
        for 1 in 26{
            MoveForward();
            CollectGem()'
        }
        TurnLeft();
        TurnLeft();
    }
    Byte.adg => "Processor" = "One";
    Byte.adg => "Upgrader" = "One";
    if Byte.adg => "Upgrader" => "Display1" => Output1 > 72{
        Byte.adg => "Upgrader" = "One";
        for 1 in 27{
            MoveForward();
        }
        TurnLeft();
        ToggleSwitch();
        TurnRight();
        TurnRight();
        ToggleSwitch();
        for 1 in 16{
            MoveForward();
            CollectGem();
            if Byte.adg => "Upgrader" => "Display1" => Output4 > 72{
                if Byte.adg => "Upgrader" => "Display1" => Output8 > 72{
                    Byte.adg => "Upgrader" = "Five,Six,Seven,Eight";
                }
                if Byte.adg => "Upgrader" => "Display1" => Output7 > 72{
                    Byte.adg => "Upgrader" = "Eight";
                }
                if Byte.adg => "Upgrader" => "Display1" => Output6 > 72{
                    Byte.adg => "Upgrader" => "Seven";
                }
                if Byte.adg => "Upgrader" => "Display1" => Output5 > 72{
                    Byte.adg => "Upgrader" => "Six";
                }
                if Byte.adg => "Upgrader" => "Display1" => Output5 < 72 && Output6 < 72 && Output7 < 72 && Output8 < 72{
                    Byte.adg => "Upgrader" => "Five";
                }
                if Byte.adg => "Upgrader" => "Display" => Output4 > 72{
                    Byte.adg => "Upgrader" = "One,Two,Three,Four";
                }
            }
            if Byte.adg => "Upgrader" => "Display1" => Output3 > 72{
                Byte.adg => "Upgrader" => "Four";
            }
            if Byte.adg => "Upgrader" => "Display1" => Output2 > 72{
                Byte.adg => "Upgrader" => "Three";
            }
            if Byte.adg => "Upgrader" => "Display1" => Output1 > 72{
                Byte.adg => "Upgrader" => "Two";
            }
            if Byte.adg => "Upgrader" => "Display1" => Output1 < 72 && Output2 < 72 && Output3 < 72 && Output4 < 72{
                Byte.adg => "Upgrader" => "One";
            }
        }
        Byte.adg => "Upgrader" = "One,Five";
        TurnLeft();
        TurnLeft();
        for 1 in 21{
            MoveForward();
            CollectGem();
            if Byte.adg => "Upgrader" => "Display1" => Output4 > 72{
                if Byte.adg => "Upgrader" => "Display1" => Output8 > 72{
                    Byte.adg => "Upgrader" = "Five,Six,Seven,Eight";
                }
                if Byte.adg => "Upgrader" => "Display1" => Output7 > 72{
                    Byte.adg => "Upgrader" = "Eight";
                }
                if Byte.adg => "Upgrader" => "Display1" => Output6 > 72{
                    Byte.adg => "Upgrader" = "Seven";
                }
                if Byte.adg => "Upgrader" => "Display1" => Output5 > 72{
                    Byte.adg => "Upgrader" = "Six";
                }
                if Byte.adg => "Upgrader" => "Display1" => Output4 > 72{
                    Byte.adg => "Upgrader" = "One,Two,Three,Four";
                }
                if Byte.adg => "Upgrader" => "Display1" => Output5 < 72 && Output6 < 72 && Output7 < 72 && Output8 < 72{
                    Byte.adg => "Upgrader" = "Five";
                }
            }
            if Byte.adg => "Upgrader" => "Display1" => Output3 > 72{
                Byte.adg => "Upgrader" = "Four";
            }
            if Byte.adg => "Upgrader" => "Display1" => Output2 > 72{
                Byte.adg => "Upgrader" = "Three";
            }
            if Byte.adg => "Upgrader" => "Display1" => Output1 > 72{
                Byte.adg => "Upgrader" = "Two";
            }
            if Byte.adg => "Upgrader" => "Display1" => Output1 < 72 && Output2 < 72 && Output3 < 72 && Output4 < 72{
                Byte.adg => "Upgrader" = "One";
            }
        }
        Byte.adg => "Upgrader" = "One,Five";
        TurnRight();
        TurnRight();
        for 1 in 5{
            MoveForward();
        }
        TurnRight();
        for 1 in 27{
            MoveForward();
        }
        TurnLeft();
        TurnLeft();
    }
    Byte.adg => "Ryzen2" = "One";
    if Byte.adg => "Ryzen2" => "Display" => Output1 > 72 && s = 0{
        Byte.adg => "Ryzen2" = "One";
        for 1 in 28{
            MoveForward();
        }
        TurnRight();
        ToggleSwitch();
        TurnLeft();
        TurnLeft();
        ToggleSwitch();
        for 1 in 16{
            MoveForward();
            CollectGem();
            if Byte.adg => "Ryzen2" => "Display" => Output4 > 72{
                if Byte.adg => "Ryzen2" => "Display" => Output8 > 72{
                    Byte.adg => "Ryzen2" = "Five,Six,Seven,Eight";
                }
                if Byte.adg => "Ryzen2" => "Display" => Output7 > 72{
                    Byte.adg => "Ryzen2" = "Eight";
                }
                if Byte.adg => "Ryzen2" => "Display" => Output6 > 72{
                    Byte.adg => "Ryzen2" = "Seven";
                }
                if Byte.adg => "Ryzen2" => "Display" => Output5 > 72{
                    Byte.adg => "Ryzen2" = "Six"; 
                }
                if Byte.adg => "Ryzen2" => "Display" => Output5 < 72 && Output6 < 72 && Output7 < 72 && Output8 < 72{
                    Byte.adg => "Ryzen2" = "Five";
                }
            }
            if Byte.adg => "Ryzen2" => "Display" => Output3 > 72{
                Byte.adg => "Ryzen2" = "Four";
            }
            if Byte.adg => "Ryzen2" => "Display" => Output2 > 72{
                Byte.adg => "Ryzen2" = "Three";
            }
            if Byte.adg => "Ryzen2" => "Display" => Output1 > 72{
                Byte.adg => "Ryzen2" = "Two";
            }
            if Byte.adg => "Ryzen2" => "Display" => Output1 < 72 && Output2 < 72 && Output3 < 72 && Output4 < 72{
                Byte.adg => "Ryzen2" = "One";
            }
        }
        Byte.adg => "Ryzen2" = "One,Five";
        TurnLeft();
        TurnLeft();
        for 1 in 21{
            MoveForward();
            CollectGem();
            if Byte.adg => "Ryzen2" => "Display" => Output4 > 72{
                if Byte.adg => "Ryzen2" => "Display" => Output8 > 72{
                    Byte.adg => "Ryzen2" = "Five,Six,Seven,Eight";
                }
                if Byte.adg => "Ryzen2" => "Display" => Output7 > 72{
                    Byte.adg => "Ryzen2" = "Eight";
                }
                if Byte.adg => "Ryzen2" => "Display" => Output6 > 72{
                    Byte.adg => "Ryzen2" = "Seven";
                }
                if Byte.adg => "Ryzen2" => "Display" => Output5 > 72{
                    Byte.adg => "Ryzen2" = "Six";
                }
                if Byte.adg => "Ryzen2" => "Display" => Output4 > 72{
                    Byte.adg => "Ryzen2" = "One,Two,Three,Four;"
                }
                if Byte.adg => "Ryzen2" => "Display" => Output5 < 72 && Output6 < 72 && Output7 < 72 && Output8 < 72{
                    Byte.adg => "Ryzen2" = "Five";
                }
            }
            if Byte.adg => "Ryzen2" => "Display" => Output3 > 72{
                Byte.adg => "Ryzen2" => "Four";
            }
            if Byte.adg => "Ryzen2" => "Display" => Output2 > 72{
                Byte.adg => "Ryzen2" => "Three";
            }
            if Byte.adg => "Ryzen2" => "Display" => Output1 > 72{
                Byte.adg => "Ryzen2" => "Two";
            }
            if Byte.adg => "Ryzen2" => "Display" => Output1 < 72 && Output2 < 72 && Output3 < 72 && Output4 < 72{
                Byte.adg => "Ryzen2" => "One";
            }
        }
        Byte.adg => "Ryzen2" = "Five";
        TurnLeft();
        TurnLeft();
        for 1 in 5{
            MoveForward();
        }
        TurnRight();
        for 1 in 28{
            MoveForward();
        }
        TurnLeft();
        TurnLeft();
        s = 1;
    }
    Byte.adg => "Ryzen1" = "One";
    if Byte.adg => "Ryzen1" => "Daft Grief" = "One" && s = 1{
        Byte.adg => "Ryzen1" = "One";
        for 1 in 29{
            MoveForward();
        }
        TurnLeft();
        ToggleSwitch();
        TurnRight();
        TurnRight();
        ToggleSwitch();
        for 1 in 16{
            if Byte.adg => "Ryzen1" => "Daft Grief" => Output4 > 72{
                if Byte.adg => "Ryzen1" => "Daft Grief" => Output8 > 72{
                    Byte.adg => "Ryzen1" = "Five,Six,Seven,Eight";
                }
                if Byte.adg => "Ryzen1" => "Daft Grief" => Output7 > 72{
                    Byte.adg => "Ryzen1" = "Eight";
                }
                if Byte.adg => "Ryzen1" => "Daft Grief" => Output6 > 72{
                    Byte.adg => "Ryzen1" = "Seven";
                }
                if Byte.adg => "Ryzen1" => "Daft Grief" => Output5 > 72{
                    Byte.adg => "Ryzen1" = "Six";
                }
                if Byte.adg => "Ryzen1" => "Daft Grief" => Output4 > 72{
                    Byte.adg => "Ryzen1" = "One,Two,Three,Four";
                }
                if Byte.adg => "Ryzen1" => "Daft Grief" => Output5 < 72 && Output6 < 72 && Output7 < 72 && Output8 < 72{
                    Byte.adg => "Ryzen1" = "Five";
                }
            }
            if Byte.adg => "Ryzen1" => "Daft Grief" => Output3 > 72{
                Byte.adg => "Ryzen1" = "Four";
            }
            if Byte.adg => "Ryzen1" => "Daft Grief" => Output2 > 72{
                Byte.adg => "Ryzen1" = "Three";
            }
            if Byte.adg => "Ryzen1" => "Daft Grief" => Output1 > 72{
                Byte.adg => "Ryzen1" = "Two";
            }
            if Byte.adg => "Ryzen1" => "Daft Grief" => Output1 < 72 && Output2 < 72 && Output3 < 72 && Output4 < 72{
                Byte.adg => "Ryzen1" = "One";
            }
        }
        Byte.adg => "Ryzen1" = "One,Five";
        TurnLeft();
        TurnLeft();
        for 1 in 21{
            MoveForward();
            CollectGem();
        }
        TurnRight();
        TurnRight();
        for 1 in 5{
            MoveForward();
        }
        TurnRight();
        for 1 in 29{
            MoveForward();
        }
        TurnLeft();
        TurnLeft();
    }
}
func() antiseventeen{
    IntegerItem.adg = 1;
    if IntegerItem.adg => "Display" => Output1 > 72{
        IntegerItem.adg = 2;
    }
    if IntegerItem.adg => "Display" => Output2 > 72{
        IntegerItem.adg = 1,2;
        for 1 in 17{
            MoveForward();
        }
        TurnRight();
        ToggleSwitch();
        MoveForward();
        for 1 in 3{
            MoveForward();
            CollectGem();
        }
        TurnLeft();
        TurnLeft();
        for 1 in 3{
            MoveForward();
        }
        ToggleSwitch();
        while WhileToggleSwitch = true{
            ToggleSwitch();
            MoveForward();
        }
        else if WhileToggleSwitch = false{
            TurnLeft();
        }
        for 1 in 17{
            MoveForward();
        }
        TurnLeft();
        TurnLeft();
    }
}
TransactionMon.adg => "Kajiht Clan" = "Angeline";
TransactionMon.adg => "Kajiht Clan" = "Madra1";
TransactionMon.adg => "Kajiht Clan" = "Corpulus";
TransactionMon.adg => "Kajiht Clan" = "Madra2";
TransactionMon.adg => "Kajiht Clan" = "Assist1";
TransactionMon.adg => "Kajiht Clan" = "Assist2";
TransactionMon.adg => "Kajiht Clan" = "Zhinda1";
TransactionMon.adg => "Kajiht Clan" = "Zhinda2";
if TransactionMon.adg => "Kajiht Clan" => "Kajiht Trade" => Unitary > 72{
    KICK9X9.adg = 8;
}
TransactionMon.adg => "Kajiht Clan" = "Angeline";
TransactionMon.adg => "Kajiht Clan" = "Madra1";
TransactionMon.adg => "Kajiht Clan" = "Corpulus";
TransactionMon.adg => "Kajiht Clan" = "Madra2";
TransactionMon.adg => "Kajiht Clan" = "Assist1";
TransactionMon.adg => "Kajiht Clan" = "Assist2";
TransactionMon.adg => "Kajiht Clan" = "Zhinda1";
TransactionMon.adg => "Kajiht Clan" = "Zhinda2";
TransactionMon.adg => "Kajiht Clan" => "Kajiht Trade" => "Common Soul" = "Device On";
TransactionMon.adg => "Kajiht Clan" => "Kajiht Trade" => "Common Soul" = "One,Two";
if TransactionMon.adg => "Kajiht Clan" => "Common Soul" => QuestC1 > 72{
    WaterSounds.adg = 1;
    WAIT 3s
    WaterSounds.adg = 1;
}
TransactionMon.adg => "Common Soul" = "One,Two" && "Device On";
func() berenstein{
    DoubleStaff.adg = "One";
    if DoubleStaff.adg => "Display0" => Output1 > 72{
        DoubleStaff.adg = "Uno";
        DoubleStaff.adg = "Five";
    }
    if DoubleStaff.adg => "Display0" => Output2 > 72 && "Display-1" => Output1 > 72{
        Doublestaff.adg => "Five,Uno,One";
        for i in 17{
            MoveForward();
            if i = 17{
                TurnLeft();
                ToggleSwitch();
            }
        }
        for 1 in 4{
            MoveForward();
            CollectGem();
        }
        TurnLeft();
        TurnLeft();
        for 1 in 3{
            MoveForward();
        }
        ToggleSwitch();
        while WhileToggleSwitch = true{
            ToggleSwitch();
            MoveForward();
            ToggleSwitch();
            while WhileToggleSwitch = false{
                TurnRight();
            }
        }
        for 1 in 17{
            MoveForward();
        }   
        TurnLeft();
        TurnLeft();
    }
}
if DupeCount3.adg =>  "DupeCount3" => Macro 7 > 72 && Macro 5 > 72{
    if DupeCount2.adg => "DupeCount2" => Macro 6 > 72{
        if DupeCount1.adg => "DupeCount1" => Macro 5 > 72{
            berenstein;
            if Keybind2.adg => "Display" => Output5 > 72{
                KICK9X9.adg = 6,8;
            }
        }
    }
}
DoubleStaff.adg = "One,Five";
DoubleStaff.adg = "One";
if DoubleStaff.adg => "Display0" => Output1 > 72{
    DoubleStaff.adg = "One";
}
if DoubleStaff.adg => "Display0" => Output2 > 72{
    DoubleStaff.adg = "Uno,Dos,Tres,Quatro";
}
if DoubleStaff.adg => "Display-1" => Output4 > 72{
    Doublestaff.adg = "Cinco,Ses,Siete";
}
if DoubleStaff.adg => "Display-1" => Output7 > 72{
    DoubleStaff.adg = "Siete,Ses,Cinco,Quatro,Tres,Dos,Uno";
}
if DoubleStaff.adg => "Display0" => Output2 > 72{
    DoubleStaff.adg = "One";
}
if DoubleStaff.adg => "Display0" => Output1 > 72{
    B3.adg = "Wind";
}
DoubleStaff.adg = "Five";
for m in k{
    lazy while B3.adg => "Master CLock" => Clock One < 72{
        m += 1 && k += 1 && l += 1;
    }
    if l = 60{
        B3.adg = "Wind" && B3.adg = "Wind";
        if B3.adg => 1 < 64{
            B3.adg = "Wind";
        }
        l = 0;
        h += 1;
    }
    if h = 60{
        B3.adg = "Wind" && B3.adg = "Wind";
        h = 0;
        n += 1;
        B3.adg = "Wind";
        lazy for i in 600{
           while Keybind4.adg => "Display" => Output7 < 72{
               i += 1;
               r += 1;
               if r = 30{
                   r = 0;
                   checker;
                   checker;
                   checker;
                   checker;
                   checker;
                   checker;
                   checker;
                   checker;
               }
               if i = 599{
                    i = 600;
               }
           }
        }
        if Keybind6.adg => "Display" => Output3 > 72{
            print("First action confirmed.");
            shpee;
        }
        if Keybind8.adg => "Display" => Output4 > 72{
            if KeybindE.adg => "Display" => Output4 > 72{
                print("Successful following action.");
            }
            if KeybindH => "Display" => Output3 > 72{
                ByteStaff.adg = 1;
                checker;
                checker;
                checker;
                checker;
                checker;
                checker;
            }
            shpee;
        }
        while KeybindA.adg => "Display" => Output5 > 72{
            if KeybindE.adg => "Display" => Output5 > 72{
                print("Action secondary made at CC3.")
            }
            if KeybindH => "Display" => Output1 > 72{
                print("Making a redundancy check.")
                ByteStaff.adg = 1;
                checker;
                checker;
                checker;
                checker;
                checker;
                checker;
            }
            shpee;
        }
        lazy for i in 3{
            if KeybindD.adg => "Display" => Output1 > 72{
                if KeybindE.adg => "Display" => Output1 > 72{
                    print("Beginning retrieval protocol.");
                }
                if KeybindH.adg => "Display" => Output2 > 72{
                    print("Making secondary redundance check.")
                    ByteStaff.adg = 1;
                    checker;
                    checker;
                    checker;
                    checker;
                    checker;
                    checker;
                }
                shpee;
                RareDuope2.adg = "0x001";
                i = 3;
            }
            if KeybindD.adg => "Display" => Output2 > 72{
                if KeybindE.adg => "Display" => Output2 > 72{
                    print("Action continued from action one.");
                }
                if KeybindH.adg => "Display" => Output2 > 72{
                    print("Taking additional standard redundancy measures.")
                    ByteStaff.adg = 1;
                    checker;
                    checker;
                    checker;
                    checker;
                    checker;
                    checker;
                }
                shpee;
                if KeybindH.adg => "Display" => Output2 > 72{
                    print("Performing redundancy check.")
                    ByteStaff.adg = 1;
                    checker;
                    checker;
                    checker;
                    checker;
                    checker;
                    checker;
                }
                shpee;
                RareDuope2.adg = "00x001,00x010,00x100";
                i = 3;
            }
        }
        if RareDuope2.adg => "Display" => Output1 > 72{
            KeybindB.adg = "One";
            RareDuope2.adg = "00x100,00x010,00x001";
        }
        if RareDuope2.adg => "Display" => Output7 > 72{
            KeybindC.adg = "One,Two";
            RareDuope2.adg = "0x001";
        }
        if RareDuope2.adg => "Display" => Output8 > 72{
            RareDuope2.adg = "00x100,00x010,00x001,0x001";
        }
        B3.adg = "Wind";
    }
    if n = 8{
        B3.adg = "Wind";
        checker;
        checker;
        checker;
        checker;
        checker;
        checker;
        B3.adg = "Wind"
        o += 1;
    }
    if o = 3{
        B3.adg = "Wind";
        n = 0;
        o = 0;
        checker;
        checker;
        checker;
        checker;
        checker;
        checker;
        B3.adg = "Wind";
        if KICK9X9.adg => "KICK9X9" => Macro 3 > 72{
            checker;
        }
        KICK9X9.adg = "Device On";
        KICK9X9.adg = "Device On";
        if KICK9X9.adg => "KICK9X9" => Macro 5 > 72{
            checker;
            checker;
        }
        p += 1;
    }
}
func() earlyend{
    for 1 in 13{
        MoveForward();
    }
    TurnRight();
    ToggleSwitch();
    for 1 in 5{
        MoveForward();
        CollectGem;
    }
    TurnLeft();
    TurnLeft();
    for 1 in 5{
        MoveForward();
    }
    TurnLeft();
    for 1 in 12{
        MoveForward();
    }
    TurnRight();
    TurnRight();
    for 1 in 14{
        MoveForward();
    }
    TurnLeft();
    ToggleSwitch();
    for 1 in 5{
        MoveForward();
        CollectGem();
    }
    TurnLeft();
    TurnRight();
    TurnRight();
    for 1 in 5{
        MoveForward();
    }
    TurnRight();
    for 1 in 14{
        MoveForward();
    }
    TurnLeft();
    TurnLeft();
    for 1 in 15{
        MoveForward();
    }
    TurnRight();
    ToggleSiwtch();
    for 1 in 5{
        MoveForward();
        CollectGem();
    }
    TurnLeft();
    TurnLeft();
    for 1 in 5{
        MoveForward();
    }
    TurnRight();
    for 1 in 14{
        MoveForward();
    }
    TurnRight();
    TurnRight();
    for 1 in 15{
        MoveForward();
    }
    TurnRight();
    ToggleSwitch();
    for 1 in 5{
        MoveForward();
        CollectGem();
    }
    TurnLeft();
    TurnLeft();
    for 1 in 5{
        MoveForward();
    }
    TurnLeft();
    for 1 in 15{
        MoveForward();
    }
    TurnLeft();
    TurnLeft();
    for 1 in 16{
        MoveForward();
    }
    TurnLeft();
    ToggleSwitch();
    for 1 in 5{
        MoveForward();
        CollectGem();
    }
    TurnLeft();
    TurnLeft();
    for 1 in 5{
        MoveForward();
    }
    TurnRight();
    for 1 in 16{
        MoveForward();
    }
    TurnRight();
    TurnRight();
}
func() allisterbanner{
    ByteStaff.adg = 1;
    if ByteStaff.adg => "Display" => Output1 > 72{
        for 1 in 12{
            MoveForward();
        }
        TurnLeft();
        ToggleSwitch();
        ByteStaff.adg = 2;
    }
    if ByteStaff.adg => "Display" => Output2 > 72{
        MoveForward();
        for 1 in 3{
            MoveForward();
            CollectGem();
        }
        TurnLeft();
        TurnLeft();
        ByteStaff.adg = 3;
    }
    if ByteStaff.adg => "Display" => Output3 > 72{
        MoveForward();
        MoveForward();
        MoveForward();
    }
    ToggleSwitch();
    ToggleSwitch();
    MoveForward();
    MoveForward();
    TurnRight();
    for 1 in 12{
        MoveForward();
    }
    TurnRight();
    TurnRight();
    ByteStaff.adg = 1,2,3;
}
func() eleven{
    ByteStaff.adg = 1;
    if ByteStaff.adg => "Display" => Output1 > 72{
        for 1 in 11{
            MoveForward();
        }
        TurnRight();
        ToggleSwitch();
        MoveForward();
        for 1 in 3{
            MoveForward();
            CollectGem();
        }
        TurnLeft();
        TurnLeft();
        for 1 in 3{
            MoveForward();
        }
        ToggleSwitch();
        ToggleSwitch();
        MoveForward();
        MoveForward();
        TurnRight();
        for 1 in 11{
            MoveForward();
        }
        TurnLeft();
        TurnLeft();
    }
    if ByteStaff.adg => "Display" => Output1 > 72{
        ByteStaff.adg = 1;
    }
}
func() antipoleten{
    ByteStaff.adg = 7;
    if ByteStaff.adg => "Display" => Output1 > 72{
        for i in 10{
            MoveForward();
            if i = 10{
                ByteStaff.adg = 7,1;
            }
        }
    }
    if ByteStaff.adg => "Display" => Output1 > 72{
        TurnLeft();
    }
    ToggleSwitch();
    MoveForward();
    MoveForward();
    CollectGem();
    MoveForward();
    CollectGem();
    MoveForward();
    CollectGem();
    TurnLeft();
    TurnLeft();
    MoveForward();
    MoveForward();
    MoveForward();
    if ByteStaff.adg => "Display" => Output1 > 72{
        ByteStaff.adg = 1;
    }
    ToggleSwitch();
    while WhileToggleSwitch = true{
        MoveForward();
        ToggleSwitch();
    }
        while WhileToggleSwitch = false{
            MoveForward();
            ToggleSwitch();
        }
        else if WhileToggleSwitch = true{
            MoveForward();
            ToggleSwitch();
            if WhileToggleSwitch = false{
                MoveForward();
                ToggleSwitch();
            }
            else if WhileToggleSwitch = true{
                MoveForward();
                ToggleSwitch();
            }
        }
    TurnRight();
    for 1 in 10{
        MoveForward();
    }
    TurnLeft();
    TurnLeft();
}
func() built{
    ByteStaff.adg = 1;
    if ByteStaff.adg => "Display" => Output1 > 72{
        for 1 in 9{
            MoveForward();
        }
        TurnRight();
        ToggleSwitch();
        MoveForward();
        for 1 in 3{
            MoveForward();
            CollectGem();
        }
        TurnLeft();
        TurnLeft();
        for 1 in 3{
            MoveForward();
        }
        ToggleSwitch();
        while WhileToggleSwitch = true{
            ToggleSwitch();
            MoveForward();
            ToggleSwitch();
            if WhileToggleSwitch = false{
                MoveForward();
                ToggleSwitch();
            }
            else if WhileToggleSwitch = true{
                ToggleSwitch();
                if WhileToggleSwitch = true{
                    ToggleSwitch();
                }
                else if WhileToggleSwitch = false{
                    MoveForward();
                }
            }
        }
        if WhileToggleSwitch = true{
            ToggleSwitch();
            if WhileToggleSwitch = true{
                MoveForward();
                ToggleSwitch();
            }
        }
        TurnLeft();
        for 1 in 9{
            MoveForward();
        }
        TurnRight();
        TurnRight();
        }
    }
    ByteStaff.adg = 1;
}
func() doobly{
    if Sucrose3 => "MACRO7" > 72 && "Macro 8" = 0{
        for 1 in 8{
            MoveForward();
        }
        TurnLeft();
        ToggleSwitch();
        while WhileToggleSwitch = true{
            ToggleSwitch();
            MoveForward()
        }
        ToggleSwitch();
        if WhileToggleSwitch = false{
            for i in 3{
                MoveForward();
                CollectGem();
                if i = 3{
                    Sucrose3 = 1;
                }
            if Sucrose3 => "MACRO3" > 72{
                TurnLeft();
                TurnLeft();
                for 1 in 3{
                    MoveForward();
                }
                ToggleSwitch();
                while WhileToggleSwitch = true{
                    ToggleSwitch();
                    MoveForward();
                    ToggleSwitch();
                    MoveForward();
                }
                ToggleSwitch();
                if WhileToggleSwitch = true{
                    MoveForward();
                    ToggleSwitch();
                }
                else if WhileToggleSwitch = false{
                    TurnRight();
                    for 1 in 8{
                        MoveForward();
                    }
                    TurnLeft();
                    TurnLeft();
                }
            }
        }
    }
}
func() main2{
    AllylNitrate.adg => "TargetScript" = "One";
    if AllylNitrate.adg => "TargetScript" => "QuestC1" < 72{
        AllylNitrate.adg => "TargetScript" => "Two";
        }
    }
    if AllylNitrate.adg => "TargetScript" => "QuestC1" > 72{
        AllylNitrate.adg = "Three,Four";
    }
    if AllylNitrate.adg => "TargetScript" => "OneQues" > 72 && "TwoQues" > 72{
        AllylNitrate.adg = "One,Two,Three,Four";
        MoveForward();
        MoveForward();
        TurnLeft();
        ToggleSwitch();
        while WhileToggleSwitch = true{
            ToggleSwitch();
            MoveForward();
        }
        MoveForward();
        for 1 in 3{
            MoveForward();
            CollectGem();
        }
        TurnLeft();
        TurnLeft();
        for 1 in 3{
            MoveForward();
        }
        ToggleSwitch();
        while WhileToggleSwitch = true{
            ToggleSwitch();
            MoveForward();
        }
        ToggleSwitch();
        if WhileToggleSwitch = false{
            TurnRight();
            MoveForward();
            MoveForward();
        }
        TurnLeft();
        TurnLeft();
    }
    Sevenless.adg = "Uno";
    if Sevenless.adg => "Coke and Pepsi" => "Uno" > 72{
        Sevenless.adg = "Uno,Uno,Dos,Tres,Quatro"
        if Sevenless.adg => "Coke and Pepsi" => "Quatro" > 72{
            Sevenless.adg = "One,Two,Three,Four";
            if Sevenless.adg => "Reese Ulti" => "Four" > 72{
                Sevenless.adg = "Uno,Dos,Tres,Quatro,One,Two,Three,Four";
                MoveForward();
                TurnRight();
                ToggleSwitch();
                while WhileToggleSwitch = true{
                    ToggleSwitch();
                    MoveForward();
                }
                for i in 3{
                    MoveForward();
                    CollectGem();
                    if i = 1{
                        Sevenless.adg = "One";
                    }
                    if i = 2{
                        Sevenless.adg = "Two";
                    }
                    if i = 3{
                        Sevenless.adg = "Three";
                    }
                }
                if Sevenless.adg => "Reese Ulti" => "Three" > 72{
                    Sevenless.adg = "One,Two,Three";
                }
                TurnLeft();
                TurnLeft();
                for 1 in 5{
                    MoveForward();
                }
                TurnLeft();
                MoveForward();
                TurnRight();
                TurnLeft();
                TurnLeft();
                TurnLeft();
            }
        }
    }
    ChowMein.adg = "One";
    if ChowMein.adg => "ChowMein" => "Five" > 72{
        ChowMein.adg = "Three";
    }
    if ChowMein.adg => "ChowMein" => "Six" > 72{
        ChowMein.adg = "Two";
    }
    if ChowMein.adg => "ChowMein" => "Seven" > 72{
        ChowMein.adg = "Four";
    }
    if ChowMein.adg => "ChowMein" => "Eight" > 72{
        ChowMein.adg = "One,Two,Three,Four";
        for 1 in 3{
            MoveForward();
        }
        TurnRight();
        ToggleSwitch();
        while WhileToggleSwitch = true{
            ToggleSwitch();
            MoveForward();
        }
        ToggleSwitch()
        if WhileToggleSwitch = false{
            MoveForward();
        }
        CollectGem();
        for 1 in 2{
            CollectGem();
            MoveForward();
        }
        TurnRight();
        TurnRight();
        for 1 in 5{
            MoveForward();
        }
        TurnLeft();
        for 1 in 3{
            MoveForward();
        }
        TurnLeft();
        TurnLeft();
    }
    for 1 in 2{
        ByteStaff.adg = "One";
        if ByteStaff.adg => "Display" => Output2 > 72{
            ByteStaff.adg = "Two";
            for 1 in 5{
                MoveForward();
            }
            TurnRight();
            ToggleSwitch();
            for 1 in 7{
                MoveForward();
                CollectGem();
            }
            for 1 in 2{
                TurnLeft();
            }
            for 1 in 7{
                MoveForward();
            }
            TurnLeft();
            for 1 in 5{
                MoveForward();
            }
            for 1 in 2{
                TurnRight();
            }
        }
        if ByteStaff.adg => "Display" => Output1 > 72{
            ByteStaff.adg = "One,Two,Three";
        }
        if ByteStaff.adg => "Display" => Output2 > 72{
            ByteStaff.adg = "Three";
            for 1 in 4{
                MoveForward();
            }
            TurnLeft();
            ToggleSwitch();
            for 1 in 2{
                MoveForward();
            }
            for 1 in 3{
                CollectGem();
                MoveForward();
            }
            TurnLeft();
            TurnLeft();
            for 1 in 5{
                MoveForward();
            }
            TurnRight();
            for 1 in 4{
                MoveForward();
            }
            TurnLeft();
            TurnLeft();
        }
    }
    ByteStaff.adg = 2,3;
    BytePC.adg = 1,2;
    if BytePC.adg => "Display" => Output2 > 72{
        BytePC.adg = 3,4;
    }
    if BytePC.adg => "Display" => Output4 > 72{
        BytePC.adg = 5,6;
    }
    if BytePC.adg => "Display" => Output6 > 72{
        BytePC.adg = 7,8;
    }
    if BytePC.adg => "Display" => Output4 > 72 && Output8 > 72{
        BytePC.adg = 1,2,3,4,5,6,7,8;
        for 1 in 6{
            MoveForward();
        }
        TurnLeft();
        ToggleSwitch();
        MoveForward();
        MoveForward();
        for 1 in 3{
            CollectGem();
            MoveForward();
        }
        TurnLeft();
        TurnLeft();
        for 1 in 5{
            MoveForward();
        }
        TurnRight();
        for 1 in 6{
            MoveForward();
        }
        TurnRight();
        TurnRight();
    }
    Octal.adg = "Zero";
    if Octal.adg "Display1" => 1 > 72{
        Octal.adg = "Next Zero";
    }
    if Octal.adg "Display1" => 2 > 72{
        Octal.adg = "Zero";
    }
    if Octal.adg "Display1" => 1 > 72{
        Octal.adg = "One";
    }
    if Octal.adg "Display2" => 10 > 72{
        Octal.adg = "Next Zero,One";
        for 1 in 7{
            MoveForward();
        }
        TurnRight();
        ToggleSwitch();
        for 1 in 7{
            MoveForward();
            CollectGem();
        }
        TurnLeft();
        TurnLeft();
        for 1 in 7{
            MoveForward();
        }
        TurnLeft();
        for 1 in 7{
            MoveForward();
        }
        TurnRight();
        TurnRight();
    }
}
func() leeroyyoyo{
    Malliard.adg = 1;
    if Malliard.adg => "Display One" => Output1 > 72{
        for 1 in 16{
            MoveForward();
        }
        TurnRight();
        Malliard.adg = 2;
        if Malliard.adg => "Display One" => Output2 > 72{
            ToggleSwitch();
            if WhileToggleSwitch = false{
                MoveForward();
            }
            else if WhileToggleSwitch = true{
                ToggleSwitch();
                ToggleSwitch();
                if WhileToggleSwitch = false{
                    MoveFoward();
                }
                MoveForward();
            }
        }
        Malliard.adg = 3;
        if Malliard.adg => "Display One" => Output3 > 72{
            for i in 3{
                MoveForward();
                CollectGem();
                if i = 1 && WhileCollectGem = true{
                    Malliard.adg = 5;
                }
                if Malliard.adg => "Display One" => Output5 > 72 && i = 2{
                    Malliard.adg = 6;
                }
                if Malliard.adg => "Display One" => Output6 > 72 && i = 3{
                    Malliard.adg = 7;
                }
            }
            if Malliard.adg => "Display One" => Output7 > 72{
                Malliard.adg = 5,6,7;
                TurnRight();
                TurnRight();
                for 1 in 3{
                    MoveForward;
                }
                ToggleSwitch;
                if WhenToggleSwitch = false{
                    ToggleSwitch();
                    ToggleSwitch();
                    MoveFoward();
                }
                else if WhenToggleSwitch = true{
                    MoveForward();
                }
            }
            if Malliard.adg => "Display One" => Output5 < 72{
                if Malliard.adg => "Display One" => Output6 < 72{
                    if Malliard.adg => "Display One" => Output7 < 72{
                        TurnLeft();
                        TurnLeft();
                        MoveForward();
                        MoveForward();
                        MoveForward();
                        ToggleSwitch();
                        ToggleSwitch();
                        MoveForward;
                    }
                }
            }
            MoveFoward();
            TurnLeft();
            for 1 in 15{
                MoveForward();
            }
            if Malliard.adg => "Display One" => Output2 > 72{
                Malliard.adg = 1,2;
                TurnLeft();
                TurnLeft();
            }
            else if{
                TurnRight();
                TurnRight();
            }
        }
    }
}
func() alpha{
    BytePC.adg = "One,Five";
    if BytePC.adg => "Display" => Output1 > 72 && Output5 > 72{
        BytePC.adg = "Two,Three";
    }
    if BytePC.adg => "Display" => Output3 > 72{
        MoveForward();
        MoveForward();
        MoveForward():
        MoveForward();
        MoveForward();
        MoveForward():
        MoveForward();
        MoveForward();
        MoveForward():
        MoveForward();
        MoveForward();
        MoveForward():
        MoveForward();
        MoveForward();
        MoveForward():
        TurnLeft();
        ToggleSwitch();
        MoveFoward();
        for i in 3{
            MoveForward();
            CollectGem();
            if i = 1{
                BytePC.adg = "Six";
            }
            if i = 2{
                BytePC.adg = "Seven";
            }
            if i = 3{
                BytePC.adg = "Eight";
            }
        }
        if BytePC.adg => "Display" => Output8 > 72{
            BytePC.adg = "Five,Six,Seven,Eight"
            TurnLeft();
            TurnLeft();
        }
        if BytePC.adg => "Display" => Output3 > 72{
            BytePC.adg = "One,Two,Three";
            MoveForward();
            MoveForward();
            MoveForward();
            ToggleSwitch();
            ToggleSwitch();
            MoveFoward();
            TurnRight();
            for i in 15{
                MoveForward();
            }
            TurnLeft();
            TurnLeft();
        }
    }
}
ByteStaff.adg = 3;
func() kirtainer{
    if ByteStaff.adg => "Display" => Output1 > 72{
        MoveForward();
        MoveForward();
        MoveForward();
        MoveForward();
        MoveForward();
        MoveForward();
        MoveForward();
        MoveForward();
        MoveForward();
        MoveForward();
        MoveForward();
        MoveForward();
        MoveForward();
        MoveForward();
        TurnRight();
        ToggleSwitch();
        MoveForward();
        for i in 3{
            MoveForward();
            CollectGem();
            if i = 1{
                ByteStaff.adg = 1,2;
            }
            if i = 2{
                ByteStaff.adg = 4,5;
            }
            if i = 3{
                ByteStaff.adg = 6,7;
            }
        }
        if ByteStaff.adg => "Display" => Output7 > 72{
            ByteStaff.adg = 1,2,3,4,5,6,7;8
        }
        if ByteStaff.adg => "Display" => Output1 > 72{
            TurnLeft();
            TurnLeft();
            for 1 in 5{
                MoveForward();
            }
            TurnLeft();
            for 1 in 14{
                MoveForward();
            }
            TurnRight();
            TurnRight();
        }
    }
}
func() esse{
    ChowMein = "One";   
    if ChowMein => "Five" => "Five" > 72{
        ChowMein = "Two";
    }
    if ChowMein "Six" => "Six" > 72{
        for 1 in 13{
            MoveForward();
        }
        for 1 in 4{
            TurnLeft();
        }
        for 1 in 1{
            ToggleSwitch();
        }
        MoveForward();
        for i in 3{
            MoveForward();
            CollectGem();
            if i = 2{
                ChowMein = "Three";
            }
            if i = 3{
                ChowMein = "Four";
            }
        }
        if ChowMein => "Eight" => "Eight" > 72{
            ChowMein = 2,3,4;
            TurnLeft();
            TurnRight();
            TurnRight();
            TurnRight();
        }
        MoveForward();
        MoveForward();
        MoveForward();
        ToggleSwitch();
        while WhenToggleSwitch = true{
            ToggleSwitch();
            MoveForward();
        }
        else if WhenToggleSwitch = false{
            MoveForward();
            TurnRight();
        }
        if ChowMein => "Five" => "Five" > 72{
            ChowMein = 1;
        }
        for 1 in 13{
            MoveForward();
        }
        TurnLeft();
        TurnLeft();
    }
}
func() ninerr{
    ByteStaff.adg = 1;
    if ByteStaff.adg => "Display" => Output1 > 72{
        for 1 in 9{
            MoveForward();
        }
        TurnLeft();
        ToggleSwitch();
        MoveForward();
        for i in 3{
            MoveForward();
            CollectGem();
            if i = 1{
                ByteStaff.adg = 1;
            }
            if i = 2{
                ByteStaff.adg = 2;
            }
            if i = 3{
                ByteStaff.adg = 3
            }
        }
        if ByteStaff.adg => "Display" => Output3 > 72{
            TurnLeft();
            TurnLeft();
            MoveForward();
            MoveForward();
            MoveForward();
            MoveForward();
            MoveForward();
            TurnRight();
        }
        else if ByteStaff.adg => "Display" => Output3 < 72{
            TurnRight();
            TurnRight();
            for 1 in 5{
                MoveForward();
            }
            TurnRight();
        }
        for 1 in 9{
            MoveForward();
        }
        if ByteStaff.adg => "Display" => Output3 > 72{
            ByteStaff.adg = 1,2,3
            TurnRight();
            TurnRight();
        }
        else if ByteStaff.adg => "Display" => Output3 < 72{
            TurnLeft();
            TurnLeft();
        }
    }
}
func() twelverr{
    Isothiocyanate.adg => "Soul1" = 1,2,3,4;
    if Isothiocyanate.adg => "Display" => Output1 > 72 && Output2 > 72 && Output3 > 72 && Output4 > 72{
        Isothiocyanate.adg => "Soul2" => 3,4;
    }
    if Isothiocyanate.adg => "Display2" => Output2 > 72{
        for 1 in 12{
            MoveForward();
        }
        TurnRight()
        ToggleSwitch();
        MoveForward();
        for i in 3{
            MoveForward();
            CollectGem();
            if i = 1{
                Isothiocyanate.adg => "Soul2" = 1;
            }
            if i = 2{
                Isothiocyanate.adg => "Soul2" = 2;
            }
            if i = 3{
                Isothiocyanate.adg => "Soul1" = 7;
            }
        }
        if Isothiocyanate.adg => "Display2" => Output1 > 72{
            Isothiocyanate.adg => "Soul1" = 8;
        }
        else if Isothiocyanate.adg => "Display2" => Output1 > 72 && Output2 > 72 && Output3 > 72 && Output4 > 72{
            TurnLeft();
            TurnLeft();
            MoveForward();
            MoveForward();
            MoveForward();
            ToggleSwitch();
            ToggleSwitch();
            MoveForward();
            TurnLeft()
        }
        else if Isothiocyanate.adg => "Display2" => Output1 < 72{
            TurnRight();
            TurnRight();
            MoveForward();
            MoveForward();
            MoveForward();
            MoveForward();
            TurnLeft();
        }
        else if Isothiocyanate.adg => "Soul1" => 5,6 < 72{
            Isothiocyanate.adg => "Soul1" => 5,6;
            if Isothiocyanate.adg => "Display1" => Output4 > 72 && Output8 > 72{
                if Isothiocyanate.adg => "Display2" => Output4 > 72 && Output8 > 72{
                    for 1 in 12{
                        MoveForward{}
                    }
                    TurnLeft();
                    TurnLeft();
            }
        }
    }
}
func() lucky{
    ByteStaff.adg = 1;
    if ByteStaff.adg => "Display" => Output1 > 72{
        ByteStaff.adg = 2;
    }
    if ByteStaff.adg => "Display" => Output2 > 72{
        for 1 in 11{
            MoveForward();
        }
        TurnRight();
        ToggleSwitch();
        MoveForward();
        for i in 3{
            MoveForward();
            CollectGem;
            if i = 1{
                ByteStaff.adg = 5;
            }
            if i = 2{
                ByteStaff.adg = 6;
            }
            if i = 3{
                ByteStaff.adg = 7;
            }
        }
        if ByteStaff.adg => "Display" => Output7 > 72{
            TurnLeft();
            TurnLeft();
            MoveForward();
            MoveForward();
            MoveForward();
            ToggleSwitch()
            MoveForward();
            MoveForward();
            TurnRight();
        }
        else if ByteStaff.adg => "Display" => Output2 > 72{
            TurnRight();
            TurnRight();
            for 1 in 5{
                MoveForward();
            }
            TurnRight();
        }
        for i in 11{
            MoveForward();
            if i = 11{
                TurnRight();
                for i in 3{
                    TurnLeft();
                    if i = 3{
                        for i in 2{
                            TurnLeft();
                            if i = 2{
                                TurnRight();
                            } 
                        }
                    }
                }
            }
        }
    }
    if ByteStaff.adg => "Display" => Output2 > 72{
        ByteStaff.adg = 1;
    }
    if ByteStaff.adg => "Display" => Output1 > 72{
        ByteStaff.adg = 2;
    }
}
func() garlick{
    AllylNitrate.adg = "One";
    if AllylNitrate.adg => "TargetScript" => "QuestC1" < 72{
        for 1 in 10{
            MoveForward();
        }
        TurnLeft();
        ToggleSwitch();
        if WhileToggleSwitch = true{
            AllylNitrate.adg = "Two";
        }
        if AllylNitrate.adg => "WaltonScript" => "QuestC1" > 72{
            MoveForward();
            for 1 in 3{
                MoveForward();
                CollectGem();
            }
            TurnRight();
            TurnLeft();
            TurnLeft();
            TurnLeft();
            MoveForward();
            MoveForward();
            MoveForward();
            ToggleSwitch();
            MoveForward();
            MoveForward();
            TurnRight();
            for 1 in 10{
                MoveForward()
            }
            TurnRight();
            TurnLeft();
            TurnLeft();
            TurnLeft();
        }
    }
    if AllylNitrate.adg => "TargetScript" => "QuestC1" > 72{
        AllylNitrate.adg => "One,Two";
    }
}
func() checker{
    if ByteStaff.adg => 2,3,4,5,6,7,8 < 72 && Output1 > 72{
        ByteStaff.adg = 1;
    }
    if ByteStaff.adg => 1,3,4,5,6,7,8 < 72 && Output1 > 72{
        ByteStaff.adg = 2;
    }
    if ByteStaff.adg => 1,2,4,5,6,7,8 < 72 && Output1 > 72{
        ByteStaff.adg = 3;
    }
    if ByteStaff.adg => 2,3,1,5,6,7,8 < 72 && Output1 > 72{
        ByteStaff.adg = 4;
    }
    if ByteStaff.adg => 2,3,4,1,6,7,8 < 72 && Output1 > 72{
       ByteStaff.adg = 5;
    }
    if ByteStaff.adg => 2,3,4,5,1,7,8 < 72  && Output1 > 72{
        ByteStaff.adg = 6;
    }
    if ByteStaff.adg => 2,3,4,5,6,1,8 < 72 && Output1 > 72{
        ByteStaff.adg = 7;
    }
    if ByteStaff.adg => 2,3,4,5,6,7,1 < 72 && Output1 > 72{
        ByteStaff.adg = 8;
    }
    if ByteStaff.adg => 1,2,3,4,5,6 < 72 && Output2 > 72{
        ByteStaff.adg = 7,8;
    }
    if ByteStaff.adg => 1,2,3,4,5,7 < 72 && Output2 > 72{
        ByteStaff.adg = 6,8;
    }
    if ByteStaff.adg => 1,2,3,4,6,7 < 72 && Output2 > 72{
        ByteStaff.adg = 5,8;
    }
    if ByteStaff.adg => 1,2,3,5,6,7 < 72 && Output2 > 72{
        ByteStaff.adg = 4,8;
    }
    if ByteStaff.adg => 1,2,4,5,6,7 < 72 && Output2 > 72{
        ByteStaff.adg = 3,8;
    }
    if ByteStaff.adg => 1,3,4,5,6,7 < 72 && Output2 > 72{
        ByteStaff.adg = 2,8;
    }
    if ByteStaff.adg => 3,2,4,5,6,7 < 72 && Output2 > 72{
        ByteStaff.adg = 1,8;
    }
    if ByteStaff.adg => 2,3,4,5,6,8 < 72 && Output2 > 72{
        ByteStaff.adg = 1,7;
    }
    if ByteStaff.adg => 1,3,4,5,6,8 < 72 && Output2 > 72{
        ByteStaff.adg = 2,7;
    }
    if ByteStaff.adg 1,2,4,5,6,8 < 72 && => Output2 > 72{
        ByteStaff.adg = 3,7;
    }
    if ByteStaff.adg => 1,2,3,5,6,8 < 72 && Output2 > 72{
        ByteStaff.adg = 4,7;
    }
    if ByteStaff.adg => 1,2,3,4,6,8 < 72 && Output2 > 72{
        ByteStaff.adg = 5,7;
    }
    if ByteStaff.adg => 1,2,3,4,5,8 < 72 && Output2 > 72{
        ByteStaff.adg = 6,7;
    }
    if ByteStaff.adg => 1,2,3,4,7,8 < 72 && Output2 > 72{
        ByteStaff.adg = 6,5;
    }
    if ByteStaff.adg => 1,2,3,5,7,8 < 72 && Output2 > 72{
        ByteStaff.adg = 6,4;
    }
    if ByteStaff.adg => 1,2,4,5,7,8 < 72 && Output2 > 72{
        ByteStaff.adg = 6,3;
    }
    if ByteStaff.adg => 1,3,4,5,7,8 < 72 && Output2 > 72{
        ByteStaff.adg = 6,2;
    }
    if ByteStaff.adg => 2,3,4,5,7,8 < 72 && Output2 > 72{
        ByteStaff.adg = 6,1;
    }
    if ByteStaff.adg => 1,2,3,6,7,8 < 72 && Output2 > 72{
        ByteStaff.adg = 5,4;
    }
    if ByteStaff.adg => 1,2,4,6,7,8 < 72 && Output2 > 72{
        ByteStaff.adg = 5,3;
    }
    if ByteStaff.adg => 1,3,4,6,7,8 < 72 && Output2 > 72{
        ByteStaff.adg = 5,2;
    }
    if ByteStaff.adg => 2,3,4,6,7,8 < 72 && Output2 > 72{
        ByteStaff.adg = 5,1;
    }
    if ByteStaff.adg => 1,2,5,6,7,8 < 72 && Output2 > 72{
        ByteStaff.adg = 4,3;
    }
    if ByteStaff.adg => 1,2,5,6,7,8 < 72 && Output2 > 72{
        ByteStaff.adg = 4,2;
    }
    if ByteStaff.adg => 1,4,5,6,7,8 < 72 && Output2 > 72{
        ByteStaff.adg = 3,2;
    }
    if ByteStaff.adg => 2,4,5,6,7,8 < 72 && Output2 > 72{
        ByteStaff.adg = 3,1;
    }
    if ByteStaff.adg => 3,4,5,6,7,8 < 72 && Output2 > 72{
        ByteStaff.adg = 1,2;
    }
    if ByteStaff.adg => 4,5,6,7,8 < 72 && Output3 > 72{
        ByteStaff.adg = 1,2,3;
    }
    if ByteStaff.adg => 1,5,6,7,8 < 72 && Output3 > 72{
        ByteStaff.adg = 2,3,4; 
    }
    if ByteStaff.adg => 1,2,6,7,8 < 72 && Output3 > 72{
        ByteStaff.adg = 3,4,5;
    }
    if ByteStaff.adg => 1,2,3,7,8 < 72 && Output3 > 72{
        ByteStaff.adg = 4,5,6;
    }
    if ByteStaff.adg => 1,2,3,4,8 < 72 && Output3 > 72{
        ByteStaff.adg = 5,6,7
    }
    if ByteStaff.adg => 1,2,3,4,5 < 72 && Output3 > 72{
        ByteStaff.adg = 6,7,8
    }
    if ByteStaff.adg => 3,5,6,7,8 < 72 && Output3 > 72{
        ByteStaff.adg = 1,2,4
    }
    if ByteStaff.adg => 3,4,6,7,8 < 72 && Output3 > 72{
        ByteStaff.adg = 1,2,5;
    }
    if ByteStaff.adg => 3,4,5,7,8 < 72 && Output3 > 72{
        ByteStaff.adg = 1,2,6;
    }
    if ByteStaff.adg => 3,4,5,6,8 < 72 && Output3 > 72{
        ByteStaff.adg = 1,2,7;
    }
    if ByteStaff.adg => 2,3,4,5,6 < 72 && Output3 > 72{
        ByteStaff.adg = 1,2,8;
    }
    if ByteStaff.adg => 1,4,6,7,8 < 72 && Output3 > 72{
        ByteStaff.adg = 2,3,5;
    }
    if ByteStaff.adg => 1,4,5,7,8 < 72 && Output3 > 72{
        ByteStaff.adg = 2,3,6;
    }
    if ByteStaff.adg => 1,4,5,6,8 < 72 && Output3 > 72{
        ByteStaff.adg = 2,3,7;
    }
    if ByteStaff.adg => 1,4,5,6,7 < 72 && Output3 > 72{
        ByteStaff.adg = 2,3,8;
    }
    if ByteStaff.adg => 1,2,5,7,8 < 72 && Output3 > 72{
        ByteStaff.adg = 3,4,6;
    }
    if ByteStaff.adg => 1,2,5,6,8 < 72 && Output3 > 72{
        ByteStaff.adg = 3,4,7;
    }
    if ByteStaff.adg => 1,2,5,6,7 < 72 && Output3 > 72{
        ByteStaff.adg = 3,4,8
    }
    if ByteStaff.adg => 1,2,3,6,8 < 72 && Output3 > 72{
        ByteStaff.adg = 4,5,7;
    }
    if ByteStaff.adg => 1,2,3,6,7 < 72 && Output3 > 72{
        ByteStaff.adg = 4,5,8;
    }
    if ByteStaff.adg => 1,2,3,4,7 < 72 && Output3 > 72{
        ByteStaff.adg = 5,6,8;
    }
    if ByteStaff.adg => 5,6,7,8 < 72 && Output4 > 72{
        ByteStaff.adg = 1,2,3,4;
    }
    if ByteStaff.adg => 1,6,7,8 < 72 && Output4 > 72{
        ByteStaff.adg = 2,3,4,5;
    }
    if ByteStaff.adg => 1,2,7,8 < 72 && Output4 > 72{
        ByteStaff.adg = 3,4,5,6;
    }
    if ByteStaff.adg => 1,2,3,8 < 72 && Output4 > 72{
        ByteStaff.adg = 4,5,6,7;
    }
    if ByteStaff.adg => 5,6,7,1 < 72 && Output4 > 72{
        ByteStaff.adg = 2,3,4,8;
    }
    if ByteStaff.adg => 1,5,7,8 < 72 && Output4 > 72{
        ByteStaff.adg = 2,3,4,6;
    } 
    if ByteStaff.adg => 5,6,8,1 < 72 && Output4 > 72{
        ByteStaff.adg = 2,3,4,7;
    }
    if ByteStaff.adg => 5,6,7,1 < 72 && Output4 > 72{
        ByteStaff.adg = 2,3,4,8;
    }
    if ByteStaff.adg => 1,2,6,8 < 72 && Output4 > 72{
        ByteStaff.adg = 3,4,5,7;
    }
    if ByteStaff.adg => 1,2,6,7 < 72 && Output4 > 72{
        ByteStaff.adg = 3,4,5,8;
    }
    if ByteStaff.adg => 1,2,3,7 < 72 && Output4 > 72{
        ByteStaff.adg = 4,5,6,8;
    }
    if ByteStaff.adg => 1,2,3 < 72 && Output5 > 72{
        ByteStaff.adg = 4,5,6,7,8;
    }
    if ByteStaff.adg => 2,3,4 < 72 && Output5 > 72{
        ByteStaff.adg = 1,5,6,7,8;
    }
    if ByteStaff.adg => 3,4,5 < 72 && Output5 > 72{
        ByteStaff.adg = 1,2,6,7,8;
    }
    if ByteStaff.adg => 4,5,6 < 72 && Output5 > 72{
        ByteStaff.adg = 1,2,3,7,8;
    }
    if ByteStaff.adg => 5,6,7 < 72 && Output5 > 72{
        ByteStaff.adg = 1,2,3,4,8;
    }
    if ByteStaff.adg => 6,7,8 < 72 && Output5 > 72{
        ByteStaff.adg = 1,2,3,4,5;
    }
    if ByteStaff.adg => 1,2,4 < 72 && Output5 > 72{
        ByteStaff.adg = 3,5,6,7,8;
    }
    if ByteStaff.adg => 1,2,5 < 72 && Output5 > 72{
        ByteStaff.adg = 3,4,6,7,8;
    }
    if ByteStaff.adg => 1,2,6 < 72 && Output5 > 72{
        ByteStaff.adg = 3,4,5,7,8;
    }
    if ByteStaff.adg => 1,2,7 < 72 && Output5 > 72{
        ByteStaff.adg = 3,4,5,6,8;
    }
    if ByteStaff.adg => 1,2,8 < 72 && Output5 > 72{
        ByteStaff.adg = 3,4,5,6,7;
    }
    if ByteStaff.adg => 2,3,5 < 72 && Output5 > 72{
        ByteStaff.adg = 1,4,6,7,8;
    }
    if ByteStaff.adg => 2,3,6 < 72 && Output5 > 72{
        ByteStaff.adg = 1,4,5,7,8;
    }
    if ByteStaff.adg => 2,3,7 < 72 && Output5 > 72{
        ByteStaff.adg = 1,4,5,6,8;
    }
    if ByteStaff.adg => 2,4,8 < 72 && Output5 > 72{
        ByteStaff.adg = 1,4,5,6,7;
    }
    if ByteStaff.adg => 3,4,6 < 72 && Output5 > 72{
        ByteStaff.adg = 1,2,5,7,8;
    }
    if ByteStaff.adg => 3,4,7 < 72 && Output5 > 72{
        ByteStaff.adg = 1,2,5,6,8;
    }
    if ByteStaff.adg => 3,4,8 < 72 && Output5 > 72{
        ByteStaff.adg = 1,2,5,6,7;
    }
    if ByteStaff.adg => 4,5,7 < 72 && Output5 > 72{
        ByteStaff.adg = 1,2,3,6,8;
    }
    if ByteStaff.adg => 4,5,8 < 72 && Output5 > 72{
        ByteStaff.adg = 1,2,3,6,7;
    }
    if ByteStaff.adg => 5,6,8 < 72 && Output5 > 72{
        ByteStaff.adg = 1,2,3,4,7;
    }
    if ByteStaff.adg => 1,2 < 72 && Output6 > 72{
        ByteStaff.adg = 3,4,5,6,7,8;
    }
    if ByteStaff.adg => 2,3 < 72 && Output6 > 72{
        ByteStaff.adg = 1,4,5,6,7,8;
    }
    if ByteStaff.adg => 3,4 < 72 && Output6 > 72{
        ByteStaff.adg = 1,2,5,6,7,8;
    }
    if ByteStaff.adg => 4,5 < 72 && Output6 > 72{
        ByteStaff.adg = 1,2,3,6,7,8;
    }
    if ByteStaff.adg => 5,6 < 72 && Output6 > 72{
        ByteStaff.adg = 1,2,3,4,7,8;
    }
    if ByteStaff.adg => 6,7 < 72 && Output6 > 72{
        ByteStaff.adg = 1,2,3,4,5,8;
    }
    if ByteStaff.adg => 7,8 < 72 && Output6 > 72{
        ByteStaff.adg = 1,2,3,4,5,6;
    }
    if ByteStaff.adg => 1,3 < 72 && Output6 > 72{
        ByteStaff.adg = 2,4,5,6,7,8;
    }
    if ByteStaff.adg => 1,4 < 72 && Output6 > 72{
        ByteStaff.adg = 2,3,5,6,7,8;
    }
    if ByteStaff.adg => 1,5 < 72 && Output6 > 72{
        ByteStaff.adg = 2,3,4,6,7,8;
    }
    if ByteStaff.adg => 1,6 < 72 && Output6 > 72{
        ByteStaff.adg = 2,3,4,5,7,8;
    }
    if ByteStaff.adg => 1,7 < 72 && Output6 > 72{
        ByteStaff.adg = 2,3,4,5,6,8;
    }
    if ByteStaff.adg => 1,8 < 72 && Output6 > 72{
        ByteStaff.adg = 2,3,4,5,6,7;
    }
    if ByteStaff.adg => 2,4 < 72 && Output6 > 72{
        ByteStaff.adg = 1,3,5,6,7,8;
    }
    if ByteStaff.adg => 2,5 < 72 && Output6 > 72{
        ByteStaff.adg = 1,3,4,6,7,8;
    }
    if ByteStaff.adg => 2,6 < 72 && Output6 > 72{
        ByteStaff.adg = 1,3,4,5,7,8;
    }
    if ByteStaff.adg => 2,7 < 72 && Output6 > 72{
        ByteStaff.adg = 1,3,4,5,6,8;
    }
    if ByteStaff.adg => 2,8 < 72 && Output6 > 72{
        ByteStaff.adg = 1,3,4,5,6,7;
    }
    if ByteStaff.adg => 3,5 < 72 && Output6 > 72{
        ByteStaff.adg = 1,2,4,6,7,8;
    }
    if ByteStaff.adg => 3,6 < 72 && Output6 > 72{
        ByteStaff.adg = 1,2,4,5,7,8;
    }
    if ByteStaff.adg => 3,7 < 72 && Output6 > 72{
        ByteStaff.adg = 1,2,4,5,6,8;
    }
    if ByteStaff.adg => 3,8 < 72 && Output6 > 72{
        ByteStaff.adg = 1,2,4,5,6,7;
    }
    if ByteStaff.adg => 4,6 < 72 && Output6 > 72{
        ByteStaff.adg = 1,2,3,5,7,8;
    }
    if ByteStaff.adg => 4,7 < 72 && Output6 > 72{
        ByteStaff.adg = 1,2,3,5,6,8;
    }
    if ByteStaff.adg => 4,8 < 72 && Output6 > 72{
        ByteStaff.adg = 1,2,3,5,6,7;
    }
    if ByteStaff.adg => 5,7 < 72 && Output6 > 72{
        ByteStaff.adg = 1,2,3,4,6,8;
    }
    if ByteStaff.adg => 5,8 < 72 && Output6 > 72{
        ByteStaff.adg = 1,2,3,4,6,7;
    }
    if ByteStaff.adg => 6,8 < 72 && Output6 > 72{
        ByteStaff.adg = 1,2,3,4,5,7;
    }
}
func() shpebeji{
    Pentium4.adg = 1,5;
    if Pentium4.adg => "Display" => Output1 > 72 + Output5 > 72{
        Pentium4.adg = 5;
        if Pentium4.adg => Output1 > 72{
            Nibbler3.adg = "One,Two,Three";
            if Nibbler3.adg => "Display" => Output3 > 72{
                NibblerPC.adg = "One,Two,Three,Four,Five";
            }
        }
        Pentium4.adg = 1;
    }
    if Nibbler3.adg => Output3 > 72 && NibblerPC.adg => Output5 > 72{
        for 1 in 8{
            MoveForward();
        }
        TurnLeft();
    }
    ToggleSwitch();
    if WhileToggleSwitch = true{
        Pentium4.adg = 1;
    }
    else if WhileToggleSwitch = false{
        Pentium4.adg = 2,3;
        ToggleSwitch();
    }
    if Pentium4.adg => Output1 > 72{
        MoveForward();
    }
    else if Pentium4.adg => Output2 > 72{
        ToggleSwitch();
        MoveForward();
    }
    Pentium4.adg = 8;
    CollectGem();
    Pentium4.adg = 5;
    for i in 2{
        MoveForward();
        if i < 2{
            Pentium4.adg = 6;
        }
        else if i > 1{
            Pentium4.adg = 7;
        } 
        CollectGem();
    }
    if Pentium4.adg => Output8 > 72{
        TurnLeft();
        TurnLeft();
        MoveForward();
        MoveForward();
        MoveForward();
        ToggleSwitch();
        MoveFoward();
        MoveForward();
        TurnRight();
        for 1 in 8{
            MoveForward();
        }
        TurnRight();
        TurnRight();
    }
    else if Pentium4.adg => Output1 > 72{
        TurnRight();
        TurnRight();
        MoveForward();
        MoveForward();
        MoveForward();
        MoveForward();
        MoveForward();
        TurnRight();
        for 1 in 8{
            MoveForward();
        }
        TurnLeft();
        TurnLeft();
    }
}
func() sevenfarm{
    Octal.adg = "One";
    if Octal.adg => "9" > 72{
        for 1 in 7{
            MoveForward();
        }
        TurnRight();
        ToggleSwitch();
        MoveForward();
        MoveForward();
        for 1 in 2{
            CollectGem();
            MoveForward();
        }
        CollectGem();
        TurnRight();
        TurnRight();
        for 1 in 5{
            MoveForward();
        }
        TurnLeft();
        for 1 in 7{
            MoveForward();
        }
        TurnRight();
        TurnRight();
    }
    Octal.adg = "One";
}
func() pubcrawl{
    ByteStaff.adg = 1,2,3;
    if ByteStaff.adg => "Output3" > 72{
        MoveForward();
        ByteStaff.adg "One,Two,Three,Five";
        if ByteStaff.adg => "Output5" > 72{
            MoveForward();
            ByteStaff.adg = 5,1,3,4;
            if ByteStaff.adg => "Output3" > 72{
                MoveForward();
                ByteStaff.adg "One,Two,Four";
                if ByteStaff.adg => "Output5" > 72{
                    MoveForward();
                    ByteStaff.adg = 5;
                    MoveForward();
                    MoveForward();
                }
            }
        }  
    }
    TurnRight();
    ToggleSwitch();
    while WhileToggleSwitch = false{
        ToggleSwitch();
    }
    else if WhileToggleSwitch = true{
        MoveForward();
        MoveForward();
    }
    CollectGem();
    while ByteStaff.adg => Output4 < 72{
        CollectGem();
        ByteStaff.adg = 1;
        if ByteStaff.adg => Output1 > 72{
            MoveForward();
            CollectGem();
            ByteStaff.adg = 2;
            if ByteStaff.adg => Output2 > 72{
                MoveForward();
                CollectGem();
                ByteStaff.adg = 3
                if ByteStaff.adg => Output3 > 72{
                    MoveForward();
                    CollectGem();
                    ByteStaff.adg = 4
                }
            }
        }
    }
    ByteStaff.adg = 5;
    if ByteStaff.adg => "Output5" > 72{
        TurnRight();
        TurnRight();
        ByteStaff.adg = 6;
        if ByteStaff.adg => "Output4" > 72{
            MoveForward();
            MoveForward();
            MoveForward();
        }
        else if ByteStaff.adg => "Output6" > 72{
            ToggleSwitch();
            if WhileToggleSwitch = true{
                ByteStaff.adg = 7;
            }
        }
        if ByteStaff.adg => "Output6" > 72{
            ToggleSwitch();
        }
        else if ByteStaff.adg => "Output7" > 72{
            MoveForward();
            MoveForward();
            TurnLeft();
            MoveForward();
            MoveForward();
            MoveForward();
            MoveForward();
            TurnRight();
            TurnRight();
        }
        if ByteStaff.adg => "Output6" > 72{
            ToggleSwitch();
            MoveForward();
            TurnLeft();
            MoveForward();
            MoveForward();
            MoveForward();
            MoveForward();
            MoveForward();
            MoveForward();
            TurnRight();
            TurnRight();
        }
        else if ByteStaff.adg = "Output7" > 72{
            TurnRight();
            TurnRight();
            TurnRight();
            TurnRight();
        }
    }
}
func() omurice{
    MoveForward();
    MoveForward();
    MoveForward();
    MoveForward();
    MoveForward();
    TurnLeft();
    ToggleSwitch();
    while WhileToggleSwitch = false{
        ToggleSwitch();
    }
    else if WhileToggleSwitch = true{
        MoveForward();
    }
    CollectGem();
    if WhileCollectGem = true{
        Sucrose1.adg = "MACRO_1";
    }
    Sucrose1.adg => "Result1" > 72 => rut += 1;
    if rut > 0{
        MoveForward();
        CollectGem();
        if WhileCollectGem = true{
            Sucrose1.adg = "MACRO_2";
        }
    }
    Sucrose1.adg => "Result2" > 72 => kookin += 1;
    if kookin > 0{
        MoveForward();
        CollectGem();
        Sucrose2.adg => "MACRO_1,MACRO_2";
        Sucrose2.adg => "Result2" > 72 => kookin += 1 && rut += 1; 
    }
    if kookin = 2 && rut = 2{
        TurnLeft();
        TurnLeft();
        MoveForward();
        MoveForward();
        ToggleSwitch();
        if WhileToggleSwitch = false{
            MoveForward();
            ToggleSwitch();
            ToggleSwitch();
        }
        else if{
            ToggleSwitch();
        }
        MoveForward();
        MoveForward();
        TurnRight();
        MoveForward();
        MoveForward();
        MoveForward();
        MoveForward();
        MoveForward();
        TurnLeft();
        TurnLeft();
    }
}
func() bruh{
    Sevenless.adg "Uno,Dos,Quatro";
    if Sevenless.adg "Coke and Pepsi" => Results3 > 72{
        Sevenless.adg "Uno,Dos,Quatro,Cinco";
        MoveForward();
        TurnRight();
        ToggleSwitch();
        if WhileToggleSwitch = true{
            if Sevenless.adg "Coke and Pepsi" => Results1 > 72{
                Sevenless.adg "Uno,Dos,Tres,Quatro,Ses,Seite";
                if Sevenless.adg "Coke and Pepsi" => Results4 > 72{
                    Sevenless.adg "Seite,Ses,Cinco,Quatro,Tres,Dos,Uno";
                    MoveForward();
                    MoveForward();
                    CollectGem();
                    while WhileCollectGem = true{
                        CollectGem();
                        if Sevenless.adg "Coke and Pepsi" => Result8 > 72{
                            Sevenless.adg "Ocho,Seite,Ses,Cinco,Quatro,Tres,Dos,Uno";
                            if Sevenless.adg "Reese Ulti" => Output1 < 72{
                                if Sevenless.adg "Reese Ulti" => Output2 < 72{
                                    if Sevenless.adg "Reese Ulti" => Output3 < 72{
                                        if Sevenless.adg "Reese Ulti" => Output4 < 72{
                                            if Sevenless.adg "Reese Ulti" => Output5 < 72{
                                                if Sevenless.adg "Reese Ulti" => Output6 < 72{
                                                    if Sevenless.adg "Reese Ulti" => Output7 < 72{
                                                        if Sevenless.adg "Reese Ulti" => Output8 <72{        
                                                            Sevenless.adg "One";
                                                        }
                                                    }
                                                }
                                            }
                                        }
                                    }
                                }
                            }
                            if Sevenless.adg "Reese Ulti" => Output7 > 72{
                                Sevenless.adg "Eight,Seven,Six,Five,Four,Three,Two,One";
                            }
                            if Sevenless.adg "Reese Ulti" => Output6 > 72{
                                Sevenless.adg "Seven";
                            }
                            if Sevenless.adg "Reese Ulti" => Output5 > 72{
                                Sevenless.adg "Six";
                            }
                            if Sevenless.adg "Reese Ulti" => Output4 > 72{
                                Sevenless.adg "Five";
                            }
                            if Sevenless.adg "Reese Ulti" => Output3 > 72{
                                Sevenless.adg "Four";
                            }
                            if Sevenless.adg "Reese Ulti" => Output2 > 72{
                                Sevenless.adg "Three";
                            }
                            if Sevenless.adg "Reese Ulti" => Output1 > 72{
                                Sevenless.adg "Two";
                            }
                        }
                        if Sevenless.adg "Coke and Pepsi" => Results1 < 72{
                            if Sevenless.adg "Coke and Pepsi" => Results2 < 72{
                                if Sevenless.adg "Coke and Pepsi" => Results3 < 72 {
                                    if Sevenless.adg "Coke and Pepsi" => Results4 < 72{
                                        if Sevenless.adg "Coke and Pepsi" => Results5 < 72{
                                            if Sevenless.adg "Coke and Pepsi" => Results6 < 72{
                                                if Sevenless.adg "Coke and Pepsi" => Results7 < 72{
                                                    if Sevenless.adg "Coke and Pepsi" => Results8 < 72{
                                                        Sevenless.adg = "Uno";
                                                    }
                                                }
                                            }
                                        }
                                    }
                                }
                            }
                        }
                        if Sevenless.adg "Coke and Pepsi" => Results6 > 72{
                            Sevenless.adg "Seite, Ocho";
                        }
                        if Sevenless.adg "Coke and Pepsi" => Results5 > 72{
                            Sevenless.adg "Ses";
                        }
                        if Sevenless.adg "Coke and Pepsi" => Results4 > 72{
                            Sevenless.adg "Cinco";
                        }
                        if Sevenless.adg "Coke and Pepsi" => Results3 > 72{
                            Sevenless.adg "Quatro";
                        }
                        if Sevenless.adg "Coke And Pepsi" => Results2 > 72{
                            Sevenless.adg "Tres";
                        }
                        if Sevenless.adg "Coke and Pepsi" => Results1 > 72{
                            Sevenless.adg "Dos";
                        }
                    if Sevenless.adg "Coke and Pepsi" => Results8 > 72{
                        if Sevenless.adg "Reese Ulti" => Results8 > 72{     
                            TurnLeft();
                            TurnLeft();
                            MoveForward();
                            MoveForward()
                            TurnLeft();
                            MoveForward();
                            TurnLeft();
                            TurnLeft();
                        }
                    }
                }
            }
        }
    }
}
func() main{
    if a = 0 && b = 0 && c = 0{
        MoveForward();
        MoveForward();
        TurnLeft();
        ToggleSwitch();
        MoveForward();
        MoveForward();
        MoveForward();
        CollectGem();
    }
    if WhileCollectGem = true{
        GreenCube.adg = 1,2,3;
        GreenCube.adg => "Display" => Output3 > 72 => a = 1;
    }
    if a = 1{
        Core2Duo.adg = 1;
        Core2Duo.adg => "Display" => Output1 > 72 => b = 1;
    }
    if a = 1 && b = 1{
        Core2Duo.adg = 5;
        Core2Duo.adg => "Display" => Output5 > 72 => c = 1;
        if c = 1{;
            b += 1
        }
        else if a = 1 && b = 2 && c = 1{
            TurnLeft();
            TurnLeft();
            MoveForward();
            MoveForward();
            MoveForward();
            ToggleSwitch();
            if WhileToggleSwitch = true{;
                Core2Duo.adg = 1,1,1,5,5,5,1,2,3,4,5,6,7,8;
                Core2Duo.adg => "Display" => Output4 > 72 => c += 2;
                Core2Duo.adg => "Display" => Output8 > 72 => b -= 1;
        }
    }
    if a = 1 && b = 1 && c = 3{  
        if Core2Duo.adg => "Display" => Output4 > 72 && Core2Duo.adg => "Display" => Output8 > 72{
            Core2Duo.adg = 1,2,3,4,5,6,8;
            ToggleSwitch();
            if WhileToggleSwitch() = false{
               ToggleSwitch();
            }
            MoveForward();
            TurnRight();
            MoveForward();
            MoveForward();
            TurnLeft();
            TurnLeft();
            a = 0 && b = 0 && c = 0 && d = 0 && e = 0 && f = 0 && h = 0 && g = 0;
        if Core2Duo.adg => "Display" => Output5 < 72{
            MoveForward();
            TurnRight();
            MoveForward();
            MoveForward();
            TurnRight();
            TurnRight();
            Core2Duo.adg = 1,1,2,3,4,5,6,7,8;
            GreenCube.adg = 1,2,3,4;
            GreenCube.adg => "Display" => Output1 > 72 => c -= 3;
            GreenCube.adg = 4;
            Core2Duo.adg => "Display" => Output1 > 72 => b -= 1;
            Core2Duo.adg = 1;
            if b = 0 && c = 0{;
                a = 0;
            }
        }
    }
    if Core2Duo => "Display" => Output5 > 72{
        Core2Duo.adg = 7;
    };
    if a = 0 && b = 0 && c = 0{
        MoveForward();
        MoveForward();
        MoveForward();
        TurnRight();
        ToggleSwitch();
        if WhileToggleSwitch = true{
            MoveForward();
            GreenCube.adg = 1;
        }
        else if{;
            ToggleSwitch;
            GreenCube.adg => "Display" => Output1 > 72 => c += 1;
        }
        else if c = 1{
            CollectGem();
            if WhileCollectGem = true{;
                GreenCube.adg = 2;
                GreenCube.adg => "Display" => Output2 > 72 => b += 1;
            }
            if b = 1{
                TurnLeft();
                TurnLeft();
                ToggleSwitch();
                if WhileToggleSwitch = true{;
                    MoveForward();
                    Core2Duo.adg = 1;
                    Core2Duo.adg => "Display" => Output1 > 72 => a += 1;
                }
                else if WhileToggleSwitch = false && a != 1{;
                    ToggleSwitch();
                }
                else if a = 0{;
                    MoveForward();
                }
            }
            if WhileCollectGem = false{
                MoveForward();
                MoveForward();
                CollectGem();
                if WhileCollectGem = true{
                    TurnLeft();
                    TurnLeft();
                    MoveForward();
                    MoveForward();
                    ToggleSwitch();
                    if WhileToggleSwitch = true{
                        MoveForward();
                        Core2Duo.adg = 5;
                    }
                    else if WhileToggleSwitch = false{
                        ToggleSwitch();
                        Core2Duo.adg => "Display" => Output5 > 72 => d = 1;
                        Core2Duo.adg = 1,5;
                    }
                    else if d = 1{
                        TurnLeft();
                        MoveForward();
                        MoveForward();
                        MoveForward();
                        TurnRight();
                        TurnRight();
                    }
                }
            }
            if a >= 1{
                TurnLeft();
                MoveForward();
                MoveForward();
                MoveForward();
                TurnLeft();
                TurnLeft();
            }
        }
    }
    Core2Duo.adg = 3,7;
    Core2Duo.adg => "Display" => Output1 > 72 => e = 1;
    Core2Duo.adg => "Display" => Output5 > 72 => f = 1;
    Core2Duo.adg = 3,7;
    if e = 1 && f = 1{
        a = 0 && b = 0 && c = 0 && d = 0 && e = 0 && f = 0;
    }
}
func() word{
    MoveForward();
    MoveForward();
    MoveForward();
    MoveForward();
    TurnLeft();
    ToggleSwitch()
    if WhileToggleSwitch() = false{
        ToggleSwitch()
    }
    else if{
        MoveForward();
        CollectGem();
        MoveForward();
        CollectGem();
        MoveForward();
        CollectGem();
    GreenCube.adg = 1,2,3;
    GreenCube.adg => "Display" => Output3 > 72 => g = 3;
    GreenCube.adg = 1,2,3;
    if g = 3{
        TurnLeft();
        TurnLeft();
        MoveForward();
        MoveForward();
        MoveForward();
        ToggleSwitch();
        if WhileToggleSwitch = true{
            MoveForward()
        }
        else if WhileToggleSwitch = false{
            ToggleSwitch()
        }
        TurnRight();
        MoveForward();
        MoveForward();
        MoveForward();
        MoveForward();
        TurnLeft();
        TurnLeft();
        g = 0;
        Core2Duo.adg = 3,1,4,2,6;
        Core2Duo.adg => "Display" => Output4 > 72 => a = 4;
        Core2Duo.adg => "Display" => Output5 > 72 => a += 1;
        Core2Duo.adg = 1,2,3,4,6;
    }
    if g = 3{
        TurnLeft();
        TurnRight();
        TurnRight();
        TurnLeft();
    }
    if g = 5{
        TurnRight();
        TurnLeft();
        TurnLeft();
        TurnRight();
    }
}
func() homie{
    MoveForward();
    MoveForward();
    MoveForward();
    TurnRight();
    ToggleSwitch();
    CollectGem();
    MoveForward();
    MoveForward();
    CollectGem();
    MoveForward()
    CollectGem()
    MoveForward();
    CollectGem();
    GreenCube.adg = 1,2,3,4;
    GreenCube.adg => "Display" => Output4 > 72 => g += 4;
    if g > 5{
        TurnLeft();
        TurnRight();
    }
    if g > 7{
        TurnRight();
        TurnLeft();
    }
    if g > 9{
        CollectGem();
        if WhileCollectGem = true{
            for 1 in h{
                CollectGem();
                if WhileCollectGem = true{
                    if h < 36{
                        h += 1;
                        CollectGem();
                    }
                }
                else if h > 35{
                    h = 37;
                }
            }
        }
    }
    else if{
        MoveForward();
        MoveForward();
        MoveForward();
        ToggleSwitch();
        if WhileToggleSwitch = true{
            MoveForward();
            ToggleSwitch();
        }
        else if WhileToggleSwitch = false{
            TurnLeft();
            MoveForward();
            MoveForward();
            MoveForward();
            MoveForward();
            TurnLeft();
            TurnLeft();
        }
    }
}
func() shpee{
    for 1 in q{
        GreenCube.adg = 1,2,3,4,5;
        if GreenCube.adg => "Display" => Output5 > 72{
            h += 1 && g += 1 && q += 1;
        }
        GreenCube.adg = 1,2,3,4,5;
        for 1 in h{
            for 1 in g{
                while Sucrose4.adg => MACRO8 < 72{
                    D16.adg = "Macro 1";
                    D16.adg = "Macro 1";
                    lazy while D16.adg => "Splitter" => MACRO_1 < 72 && t = 0{
                        D16.adg = "Macro 1";
                        WAIT 250ms;
                        D16.adg = "Macro 1";
                        if D16.adg => "Splitter" => MACRO_1 > 72{
                            doobly;
                            t += 1;
                        }
                    lazy while D16.adg => "Splitter" => MACRO_2 < 72 && t = 1{
                        D16.adg = "Macro 1";
                        WAIT 250ms;
                        D16.adg = "Macro 1";
                        if D16.adg => "Splitter" => MACRO_2 > 72{
                            main2;
                            t += 1;
                        }
                    }
                    lazy while D16.adg => "Splitter" => MACRO_3 < 72 && t = 2{
                        D16.adg = "Macro 1";
                        WAIT 250ms;
                        D16.adg = "Macro 1";
                        if D16.adg => "Splitter" => MACRO_3 > 72{
                            shpebeji;
                            t += 1;
                        }
                    }
                    lazy while D16.adg => "Splitter" => MACRO_4 < 72 && t = 3{
                        D16.adg = "Macro 1";
                        WAIT 250ms;
                        D16.adg = "Macro 1";
                       if D16.adg => "Splitter" => MACRO_4 > 72{
                            bruh;
                            t += 1;
                        }
                    }
                    lazy while D16.adg => "Splitter" => MACRO_5 < 72 && t = 4{
                        D16.adg = "Macro 1";
                        WAIT 250ms;
                        D16.adg = "Macro 1";
                        if D16.adg => "Splitter" => MACRO_5 > 72{   
                            main;
                            t += 1;
                        }
                    }
                    lazy while D16.adg => "Splitter" => MACRO_6 < 72 && t = 5{
                        D16.adg = "Macro 1";
                        WAIT 250ms;
                        D16.adg = "Macro 1";
                        if D16.adg => "Splitter" => MACRO_6 > 72{
                            word;
                            t += 1;
                        }
                    }
                    lazy while D16.adg => "Splitter" => MACRO_7 < 72 && t = 6{
                        D16.adg = "Macro 1";
                        WAIT 250ms;
                        D16.adg = "Macro 1";
                        if D16.adg => "Splitter" => MACRO_7 > 72{
                            omurice;
                            t += 1;
                        }
                    }
                    lazy while D16.adg => "Splitter" => MACRO_8 < 72 && t = 7{
                        D16.adg = "Macro 1";
                        WAIT 250ms;
                        D16.adg = "Macro 1";
                        if D16.adg => "Splitter" => MACRO_8 > 72{
                            homie;
                            t += 1;
                        }
                    }
                    lazy while D16.adg => "Hi End Chord" => MACRO_9 < 72 && t = 8{
                        D16.adg = "Macro 1";
                        WAIT 250ms;
                        D16.adg = "Macro 1";
                        if D16.adg => "Hi End Chord" => MACRO_9 > 72{
                            pubcrawl;
                            t += 1;
                        }
                    }
                    lazy while D16.adg => "Hi End Chord" => MACRO_10 < 72 && t = 9{
                        D16.adg = "Macro 1";
                        WAIT 250ms;
                        D16.adg = "Macro 1";
                        if D16.adg => "Hi End Chord" => MACRO_10 > 72{
                            sevenfarm;
                            t += 1;
                        }
                    }
                    lazy while D16.adg => "Hi End Chord" => MACRO_11 < 72 && u = 0{
                        D16.adg = "Macro 1";
                        WAIT 250ms;
                        D16.adg = "Macro 1";
                        if D16.adg => "Hi End Chord" => MACRO_11 > 72{    
                            garlick;
                            u += 1;
                        }
                    }
                    lazy while D16.adg => "Hi End Chord" => MACRO_12 < 72 && u = 1{
                        D16.adg = "Macro 1";
                        WAIT 250ms;
                        D16.adg = "Macro 1";
                        if D16.adg => "Hi End Chord" => MACRO_12 > 72{
                            twelverr;
                            u += 1;
                        }
                    }
                    lazy while D16.adg => "Hi End Chord" => MACRO_13 < 72 && u = 2{
                        D16.adg = "Macro 1";
                        WAIT 250ms;
                        D16.adg = "Macro 1";
                        if D16.adg => "Hi End Chord" => MACRO_13 < 72{
                            esse;
                            u += 1;
                        }
                    }
                    lazy while D16.adg => "Hi End Chord" => MACRO_14 < 72 && u = 3{
                        D16.adg = "Macro 1";
                        WAIT 250ms;
                        D16.adg = "Macro 1";
                        if D16.adg => "Hi End Chord" => MACRO_14 > 72{
                            kirtainer;
                            u += 1;
                        }
                    }
                    lazy while D16.adg => "Hi End Chord" => MACRO_15 < 72 && u = 4{
                        D16.adg = "Macro 1";
                        WAIT 250ms;
                        D16.adg = "Macro 1";
                        if D16.adg => "Hi End Chord" => MACRO_15 > 72{
                            alpha;
                            u + = 1
                        }
                    }
                    lazy while D16.adg => "Hi End Chord" => MACRO_16 < 72 && u = 5{
                        D16.adg = "Macro 1";
                        WAIT 250ms;
                        D16.adg = "Macro 1";
                        if D16.adg => "Hi End Chord" => MACRO_16 > 72{ 
                            leeroyyoyo;
                            u += 1;
                        }
                    }
                    t += -1;
                    t += -1;
                    t += -1;
                    t += -1;
                    t += -1;
                    t += -1;
                    t += -1;
                    t += -1;
                    t += -1;
                    s += -1;
                    s += -1;
                    s += -1;
                    s += -1;
                    s += -1;
                    while MACVSOG.adg => "Scout Sniper" => Collectiv 1 > 72{
                        MACVSOG.adg = "Roll Dice Pyramid";
                        MACVSOG.adg = "Roll Dice Pyramid";
                        if MACVSOG.adg => "This Alins" => Up One' > 72{
                            Sucrose4.adg = 1,2;
                        }
                        else if MACVSOG.adg => "This Alins" => Up One' < 72{
                            while MACVSOG.adg => "This Alins" => Up One' < 72{
                                MACVSOG.adg = "Roll Dice Pyramid";
                                MACVSOG.adg = "Roll Dice Pyramid";
                            }
                            if MACVSOG.adg => "This Alins" => Up One' > 72{
                                if Sucrose4.adg => MACRO1 < 72 && MACRO2 < 72{
                                    Sucrose4.adg = 1,2;
                                }
                            }
                        }
                        MACVSOG.adg = "Waves Debug";
                    }
                }
                if ByteStaff.adg => "Display" => Output7 > 72{
                    ByteStaff.adg = 1;
                }
                checker;
                checker;
                checker;
                checker;
                checker;
                checker;
                lucky;
                checker;
                checker;
                checker;
                checker;
                ninerr;
                checker;
                built;
                checker;
                antipoleten;
                checker;
                eleven;
                checker;
                allisterbanner;
                checker;
                checker;
                checker;
                earlyend;
                checker;
                checker;
                checker;
                checker;
                checker;
                checker;
                antiseventeen;
                byte;
                maccadonaldz;
            }
            h = 1;
            g = 1;
            q = 1;
        }
    }
}
`