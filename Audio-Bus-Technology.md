# Audio Mixer For Voice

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