# Remote Sampling Utility

**Introduction**

The remote sampling utility adds crosstalk between tracks at drop points. To use, drop internal rack where there are no feedback point availible.

FOR EXAMPLE: you might use the utility as following to add some crosstalk between points for example, to allow for a voice chat between tracks.

`DROP AIR2 AUDIO3 POST;`

`DROP IT HOLDER MIDI1 POST;`

`DROP IT SQUEEZER MIDI2 POST;`

`DROP IT TOUCHER AUDIO4 POST;`

This will mix between the four tracks allowing for voice communication, unfourtonately it is a little dangerous with degree of possible feedback!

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

For Sub-Drop, drop unlabeled AER one to stealth sample. Tp kill signal drop AER two, also samples. For mute send or mix send drop compressor 2/3!