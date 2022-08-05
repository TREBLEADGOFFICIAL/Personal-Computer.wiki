`zipy-import Dun Murogh C:\Christmas Event;`

`Device Off Dun Murogh.zip;`

`Device On C:\Christmas Event\Dun Murogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\The Great Forge\Burbik's Supplies\;`

`Device On C:\Christmas Event\Dun Murogh\Kharanos\Thunderbrew Distillery;`

`C:\Christmas Event\Dun Murogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\The Great Forge\Burbik's Supplies\Table\;`

`import Sliced Bread (1) && Rename Sliced Bread (1) AIR1 && Save AIR1;`

`import AIR1 && Rename AIR1 AIR2;`

`Save AIR2;`

`import AIR1 && Rename AIR1 AIR3;`

`Save AIR3;`

`import AIR1 && Rename AIR1 AIR4;`

`Save AIR4;`

`import AIR1 && Rename AIR1 AIR5;`

`Save AIR5;`

`import AIR1 && Rename AIR1 AIR6;`

`Save AIR6;`

`import AIR1 && Rename AIR1 AIR7;`

`Save AIR7;`

`import AIR1 && Rename AIR1 AIR8;`

`Save AIR8;`

`import AIR1 && Rename AIR1 AIR9;`

`Save AIR9;`

`import AIR1 && Rename AIR1 AIR10;`

`Save AIR10;`

`import AIR1 && Rename AIR1 AIR11;`

`Save AIR11;`

`import AIR1 && Rename AIR1 AIR12;`

`Save AIR12;`

`import AIR1 && Rename AIR1 AIR13;`

`Save AIR13;`

`import AIR1 && Tag AIR1 AIR2A;`

`import AIR2 && Tag AIR2 AIR1A;`

`import AIR3 && Tag AIR3 AIR3A;`

`import AIR4 && Tag AIR4 AIR5A;`

`import AIR5 && Tag AIR5 AIR7A;`

`import AIR6 && Tag AIR6 AIR1B;`

`import AIR7 && Tag AIR7 AIR4A;`

`import AIR8 && Tag AIR8 AIR6A;`

`import AIR9 && Tag AIR9 AIR1D;`

`import AIR10 && Tag AIR10 AIR1E;`

`import AIR11 && Tag AIR11 AIR1C;`

`import AIR12 && Tag AIR12 AIR2C;`

`import AIR13 && Tag Air13 AIR2B`

`DROP AIR2 C:\Christmas Event\Dun Murogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\The Great Forge\Burbik's Supplies\Smuggling Compartment\Bottle Pipe.adg POST;`

`DUPE-DROP AIR1 - 2A C:\Christmas Event\Dun Murogh\Kharanos\Thunderbrew Distillery\Main Room\Empty Set Of Blunderbuss.adg Redcurrant 1.1.adg PRE && Redcurrant 2.adg PRE && Redcurrant 3.adg PRE;`

`DUPE-DROP AIR2 - AIR1A > "Air1" Redcurrant 1.1.adg POST && Redcurrant 2.adg POST && Redcurrant 3.adg POST;`

`//this will try to set communication between burbik supplies bottle and the tavern with communication passing to the tavern and back at second bread i will now slowly turn on the effect in the below code and set up comms;`

`Device On C:\Christmas Event\Dun Murogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\Zee Mystic Ward\Maeva's Mystical Apparel;`

`CD Go Upstairs;`

`DROP AIR2 - AIR1A - Air2 Wooden Chair (1).adg PRE;`

`DROP AIR3 Wooden Chair (1) POST`

`DUPE-DROP AIR3 - AIR3A > "Air 1" C:\Christmas Event\Dun Murogh\Kharanos\Thunderbrew Distillery\Main Room\Set of Blunderbuss Redcurrant 1.1.adg PRE && Redcurrant 2.adg PRE && Redcurrant 3.adg PRE;`

`//this adds another chat line between the houses akin to a very basic 8 single-char mail;`

`C:\Christmas Event\Dun Murogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\Zee Mystic Ward\Maeva's Mystical Apparel\Go Upstairs;`

`DROP AIR4 - AIR 5A Wooden Chair (2) PRE;`

`Device On C:\Christmas Event\Dun Murogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\The Commons\The Stonefire Tavern\;`

`CD Da Bar\Up Smuggler\Left && DROP AIR4 - AIR5A - AIR1 Fine Wine - Copy.adg PRE && DROP AIR6 - AIR1B Fine Wine POST;`

`DROP AIR5 - 7A Fine Wine - Copy PRE && Fine Wine - Copy = 1,7;`

`//This will attempt to send the effect to the grill as well opening just a little bit of ironforge out of the box by this point, 3 channels of extra comm given by the numeral chat a la a warlock`

`Device On C:\Christmas Event\Dun Murogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\The Commons\Jarven's House;`

`DROP AIR5 - 7A - AIR1 Lantern PRE;`

`//finally some lights! this turns on the lights warble animation at 6db with the wine bottle and also activates the wine psy;`

`Device On C:\Christmas Event\Dun Murogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\The Military Ward\Barleybrew's Pub;`

`CD The Beer Bar\Right Smuggler;`

`DROP AIR6 - AIR1B - AIR1 Fine Wine - Copy (2) PRE;`

`//this tries to put the command only between the taverns of the ironforge proper without keeping the signal from outside;`

`Device On C:\Christmas Event\Dun Murogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\Hall of Explorers\Fredricc's House;`

`zipy-import Jah;`

`DROP AIR7 - AIR4A Redcurrant 1.1.adg POST;`

`CD C:\Christmas Event\Dun Murogh\Kharanos;`

`zipy-import Jah;`

`DROP AIR7 - AIR4A > "AIR1" Redcurrant 1.1.adg PRE;`

`//this tries to put godly communication for the mountaineers;`

`Device On C:\Christmas Event\Dun Murogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\The Great Forge\Cask 'n' Anvil;`

`CD Stonefire Grill Table;`

`DUPE-DROP AIR8 - AIR6A > "Air1" Chair (1).adg PRE && Chair (2).adg PRE && Chair (3).adg PRE && Chair (4).adg PRE;`

`DROP AIR8 - AIR6A C:\Christmas Event\Dun Murogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\The Military Ward\Barleybrew's Pub\The Beer Bar\Right Smuggler\Fine Wine - Copy.adg PRE;`

`DROP AIR9 - AIR1D C:\Christmas Event\Dun Murogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\The Military Ward\Barleybrew's Pub\The Beer Bar\Right Smuggler\Fine Wine - Copy.adg POST;`

`Device On C:\Users\feyde\Music\Dun Murogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\The Great Forge\The Bronze Kettle\ && CD Go Downstairs\Smuggling COMPARTMENT && DROP AIR8 - 1D Sliced Bread (1) PRE;`

`Tag Sliced Bread (1) Unitary Bread;`

`Device On C:\Christmas Event\Dun Murogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\Zee Mystic Ward\Longberry's Reagents;`

`DROP Sliced Bread (1) - Unitary Bread - AIR1 Fine Wine - Copy.adg PRE;`

`DROP AIR11 Fine Wine.adg PRE;`

`DROP AIR10 - AIR1E Fine Wine - Copy POST;`

`Device On C:\Christmas Event\Dun Murogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\The Commons\Fizzlespinner's General Goods;`

`CD Table;`

`DROP AIR10 - AIR1E > "AIR1" Redcurrant 2.adg PRE;`

`//WoW this does a lot, it sets up most of the standard gryffindor areas like the inns and such so to speak. but saves so much power!;`

`Device On C:\Users\feyde\Music\Dun Murogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\Zee Mystic Ward\Johnson and Johnson;`

`DROP AIR11 - AIR1C Dwarven High Back Chair.adg - Copy PRE;`

`DROP AIR12 - AIR1F Dwarven High Back Chair.adg PRE;`

`DROP AIR12 - AIR2C Dwarven High Back Chair.adg POST;`

`DROP AIR13 - AIR2B Dwarven High Back Chair - Copy POST;`

`Device On C:\Christmas Event\Dun Murogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\Zee Mystic Ward\Sarah Karmoody's House;`

`CD Downstairs\Blunderbuss Rack\;`

`DUPE-DROP AIR11 - AIR1C > "AIR1" Redcurrant 1.adg && Redcurrant 2.adg;`

`Device On C:\Christmas Event\Music\Dun Murogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\Zee Mystic Ward\Talvash's House;`

`CD Smuggling Compartment && DROP AIR13 - AIR2B Fine Wine - Copy PRE;`

`Device On C:\Christmas Event\Dun Murogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\Zee Mystic Ward\Zanis' House;`

`CD Go Downstairs\Food Table\`

`Tag Sliced Bread (1) My Bread;`

`Tag Sliced Bread (2) The Bread;`

`CD UP;`

`DROP The Bread Blunderbuss (1) PRE;`

`DROP AIR3 C:\Christmas Event\Music\Dun Murogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\Zee Mystic Ward\Talvash's House\Smuggling Compartment\Fine Wine - Copy POST && CD C:\Christmas Event\Dun Murogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\Zee Mystic Ward\Zanis' House;`

`Device On C:\Christmas Event\Dun Murogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\Zee Mystic Ward\To the Great Forge\Bong Room && NULLIFY TARGETING 0S;`

`CD UP;`

`CD To the Great Forge;`

`CD Bong Room;`

`CD Table;`

`DROP My Bread Medical Flagon PRE;`

`DROP My Bread > "Air1" C:\Christmas Event\Music\Dun Murogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\Zee Mystic Ward\Talvash's House\Smuggling Compartment\Fine Wine - Copy (4).adg && CD C:\Christmas Event\Dun Murogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\Zee Mystic Ward\To the Great Forge\Bong Room\To Downstairs;`

`CD End Table;`

`Tag Sliced Bread Das Bred;`

`CD UP;`

`CD Smuggling Rack;`

`DROP Das Bred > "Air1" Fine Wine.adg;`

`Device On C:\Christmas Event\Dun Murogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\Zee Mystic Ward\To the Great Forge\Resting Room;`

`DROP Das Bred \Table\Flagon.adg PRE;`

`Tag Sliced Bread The Breado;`

`DROP The Breado Flagon.adg POST;`

`Device On C:\Christmas Event\Dun Murogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\The Commons\Barim's Reagent Shoppe;`

`DUPE-DROP The Breado > "Air2" \Go Upstairs\Farther Upstairs\Lantern - Copy.adg && Lantern.adg;`

`CD UP UP UP && Device On C:\Christmas Event\Dun Murogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\The Commons\Flinthammers Armor;`

`DROP The Breado - Air2 \Upstairs\Go Upstairs\Lantern;`

`Device On C:\Christmas Event\Dun Murogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\The Commons\Flinthammer's Home;`

`CD Half Blunderbuss Rack`

`DUPE-DROP The Breado > "Air3" Redcurrant 1.1 PRE && Redcurrant 1.adg PRE;`

`Device On C:\Christmas Event\Dun Murogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\The Commons\Ironforge Visitor's Center;`

`CD \Go Downstairs\Side Table\;`

`Tag Sliced Bread My Edibles;`

`DUPE-DROP My Edibles - Air1 Fine Wine.adg PRE && C:\Christmas Event\Dun Murogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\The Commons\Flinthammers Armor\Upstairs\Go Upstairs\Lantern POST && CD C:\Christmas Event\Dun Murogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\The Commons\Ironforge Visitor's Center;`

`Device On C:\Christmas Event\Dun Murogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\The Commons\Larkin Thunderbrew's House;`

`CD Blunderbuss Rack (2.3) && DROP My Edibles Short Blunderbuss.adg PRE;`

`CD UP && Table;`

`Tag Sliced Bread My Breadd;`

`DROP My Breadd UP && Blunderbuss Rack (2.3) Short Blunderbuss.adg POST;`

`Device On C:\Christmas Event\Dun Murogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\The Commons\Masonry Headquarters;`

`CD Go Downstairs;`

`DROP My Breadd > "Air1" Lantern.adg PRE;`

`//this turns on substantially more of ironforge's comms`