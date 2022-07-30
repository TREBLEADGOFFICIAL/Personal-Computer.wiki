# Tavern

**Description**

This is the wiki for the tavern which can be assembled with some effects.

`lookup if Sucrose5.adg => Macro 7 > 72{`

`|    import Sucrose5;`

`}`

`if Sucrose5.adg => Macro 7 > 72{`

`|    var c = 1;`

`|    if Sucrose5.adg => Macro 7 > 72{`

`|    |    Sucrose5.adg = 1;`

`|    }`

`}`

`var 3 == MIDICC3 = 1 && MIDICC4 = 2 && MIDICC5 = 3 && MIDICC6 = 4;`

`var C:\GnomeraganAllegiance1 = C:\GnomeraganAllegiance'c+=1'`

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