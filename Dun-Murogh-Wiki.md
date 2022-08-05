`zipy-import Dun Murogh C:\Christmas Event;`

`Global Device Off Dun Murogh.zip;`

`Device On Dun Murogh.zip;`

`//doesn't work until individually turned on now hehe`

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

`DROP The Bread > "AIR3" C:\Christmas Event\Music\Dun Murogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\Zee Mystic Ward\Talvash's House\Smuggling Compartment\Fine Wine - Copy POST && CD C:\Christmas Event\Dun Murogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\Zee Mystic Ward\Zanis' House;`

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

`Device On C:\Christmas Event\Dun Murogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\The Commons\Pella's Barbershop;`

`DROP My Bredd > "Air3" Dwarven Highback Chair.adg PRE;`

`Device On C:\Christmas Event\Dun Murogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\The Commons\Pella's House;`

`CD \Go Upstairs\Table && Tag Sliced Bread My Breading;`

`CD UP && CD Smuggling Compartment && DROP My Breading Bottle Pipe.adg PRE;`

`Device On C:\Christmas Event\Dun Murogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\The Commons\Steelfury Weapon Shop;`

`CD Blunderbuss DUPE-DROP My Breading > "Air2" Redcurrant 1.1.adg PRE && Redcurrant 2.adg PRE && Redcurrant 3.adg PRE;`

`Device On C:\Christmas Event\Dun Murogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\The Commons\Vault Of Ironforge;`

`Device On C:\Christmas Event\Dun Murogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\The Commons\Auction House;`

`DUPE-DROP My Breading > "Air3" Cutoff Blunderbuss Rack\Micro D.adg PRE && Micro A.adg PRE && Mid SR PRE;`

`Device On C:\Christmas Event\Dun Murogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\The Military Ward\Craghelm's House;`

`CD Table`

`Tag Sliced Bread Our Bread!;`

`CD UP && CD Blunderbuss Table && DROP Our Bread! Redcurrant 2.adg PRE && DROP OUR BREAD > "Air1" C:\Christmas Event\Dun Murogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\The Commons\Pella's House\Smuggling Compartment\Dwarven Highback Chair.adg POST && CD C:\Christmas Event\Dun Murogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\The Military Ward\Craghelm's House;`

`Device On C:\Christmas Event\Dun Murogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\The Military Ward\Craghelm's Plate and Chain;`

`CD \Go Upstairs\Blunderbuss Table\ && DROP Our Bread! > "Air2" Blunderbuss PRE;`

`Device On C:\Christmas Event\Dun Murogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\The Military Ward\Goldfury's Hunting Supplies;`

`DUPE-DROP Our Bread! > "Air3" Rack Of Blunderbuss\Redcurrant 1.1.adg PRE && Redcurrant 1.adg PRE && Redcurrant 2.adg PRE;`

`Device On C:\Christmas Event\Dun Murogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\The Military Ward\Hall of Arms;`

`DUPE-DROP The Bread > "Air1" \Left Short Blunderbuss\Redcurrant 1.1.adg PRE && Redcurrant 1.adg PRE && Redcurrant 2.adg PRE;`

`Device On C:\Christmas Event\Dun Murogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\The Military Ward\Timberline Arms;`

`DROP The Bread > "AIR2" \Cutoff Blunderbuss Rack\Micro D.adg PRE && Micro A.adg PRE && Mid SR.adg PRE;`

`Device On C:\Christmas Event\Dun Murogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\The Military Ward\To the Great Forge\Supply Room;`

`CD \Go Downstairs\Back Table\ && Tag Sliced Bread (1) Woot Bread && Tag Sliced Bread (2) Whose Bread;`

`UP && CD Table && Drop Woot Bread Flagon.adg PRE && DUPE-DROP Woot Bread > "Air1" C:\Christmas Event\Dun Murogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\The Military Ward\Hall of Arms\Left Short Blunderbuss\Redcurrant 1.1.adg POST && Redcurrant 1 POST && Redcurrant 2 POST; && CD C:\Christmas Event\Dun Murogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\The Military Ward\To the Great Forge\Supply Room;`

`Device On C:\Christmas Event\Dun Murogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\The Great Forge\Deathklok House;`

`DUPE-DROP Whose Bread > "Air1" Blunderbuss (1).adg PRE && Blunderbuss (2).adg PRE && Blunderbuss (3).adg; PRE`

`DUPE-DROP Whose Bread C:\Christmas Event\Dun Murogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\The Military Ward\Timberline Arms\Cutoff Blunderbuss Rack\Micro D.adg POST && Micro A.adg POST && Mid SR.adg POST;`

`CD C:\Christmas Event\Dun Murogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\The Great Forge\Deathklok House\Table;`

`Tag Cut Bread Best Bread;`

`CD UP && DUPE-DROP Best Bread Blunderbuss (1).adg POST && Blunderbuss (2).adg POST && Blunderbuss (3).adg POST;`

`//Substantially Improved!;`

`Device On C:\Christmas Event\Dun Murogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\The Great Forge\Deepmountain Mining And Jewelcrafting;`

`CD \Go Downstairs\Globe Table && DROP Best Bread > "Air1" Dwarven High Back Chair.adg PRE;`

`Device On C:\Users\feyde\Music\Dun Murogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\The Great Forge\Finespindle's Leather Goods;`

`DUPE-DROP Best Bread > "Air2 \Go Downstairs\Table\Blunderbuss Rack\Redcurrant 1.1.adg PRE && Redcurrant 2.adg PRE && Redcurrant 1.adg PRE;`

`Device On C:\Christmas Event\Dun Murogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\The Great Forge\Haberdashers'`

`DROP Best Bread > "Air3" Lantern - Copy (2) - Copy.adg PRE;`

`Device On C:\Users\feyde\Music\Dun Murogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\The Great Forge\Ironforge Physician;`

`CD Go Upstairs && DROP Whose Bread > "Air2" Fine Wine.adg PRE;`

`Device On C:\Christmas Event\Dun Murogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\The Great Forge\Jobi Beatnik's House;`

`CD Empty Blunderbuss Rack && DUPE-DROP Whose Bread > "Air3" Redcurrant 1.adg && Redcurrant 2.adg;`

`Device On C:\Christmas Event\Dun Murogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\The Great Forge\Seer Davay's (David's) Seer Shoppe;`

`DUPE-DROP Das Bred > "Air2" Lantern - Copy - Copy.adg PRE;`

`Device On C:\Christmas Event\Dun Murogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\The Great Forge\Stonebrow's Clothier;`

`DROP Das Bred > "Air3" Lantern - Copy - Copy - Copy PRE;`

`Device On C:\Christmas Event\Dun Murogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\The Great Forge\The High Seat;`

`Device On C:\Christmas Event\Dun Murogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\The Great Forge\Thistlefuzz Arcanery;`

`DUPE-DROP AIR11 - AIR1C > "Air2" > Lantern - Copy - Copy;`

`Device On C:\Users\feyde\Music\Dun Murogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\Hall of Explorers\Reagulus' House;`

`CD Wheelbarow;`

`DUPE-DROP AIR1 - AIR2A - "Air3" Mid SR.adg PRE;`

`Device On C:\Christmas Event\Dun Murogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\Hall of Explorers\The Library;`

`Device On C:\Christmas Event\Dun Murogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\Hall of Explorers\Fishing Clan;`

`CD Go Downstairs;`

`CD Table;`

`DUPE-DROP AIR2 - AIR1A > "Air3" Medical Flagon.adg PRE;`

`//Improved Further!`

`Device On C:\Christmas Event\Dun Murogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\Zee ZForlorn Cavern\Lil Arby's House;`

`DUPE-DROP AIR4 - AIR5A > "Air3" Wooden Chair.adg PRE;`

`Device On C:\Christmas Event\Dun Murogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\Zee ZForlorn Cavern\Mad Hatter's Painting;`

`DUPE-DROP AIR5 - AIR7A > "Air3" Lantern.adg PRE;`

`Device On C:\Christmas Event\Dun Murogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\Zee ZForlorn Cavern\Stoneblade's`

`CD \Go Downstairs\Side Table 2\ && DROP AIR6 - AIR1B Blunderbuss.adg PRE;`

`Device On C:\Christmas Event\Dun Murogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\Zee ZForlorn Cavern\Traveling Fisherman;`

`DUPE-DROP AIR6 - AIR1B > "Air3" Lantern - Copy.adg PRE;`

`Device On C:\Christmas Event\Dun Murogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\Zee ZForlorn Cavern\Tynus Venomsprout's House;`

`DUPE-DROP AIR7 - AIR4A > "Air3" Lantern - Copy.adg PRE;`

`CD \Go Downstairs\Smuggling Compartment\;`

`Tag Freshly Baked Bread Ice Cold Milk;`

`CD UP;`

`DROP Ice Cold Milk > "Air1" Lantern - Copy.adg POST;`

`Device On C:\Christmas Event\Music\Dun Murogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\Tinker Town;`

`Device On C:\Christmas Event\Dun Murogh\Kharanos\Bingy Featherwhistle's Camp;`

`CD Baldwin Mountain House && CD Entrance && CD Blunderbuss Rack && DUPE-DROP Ice Cold Milk > "Air2" Redcurrant 1.1.adg PRE && Redcurrant 2.adg PRE && Redcurrant 1.adg PRE;`

`CD UP && CD UP && CD UP && CD UP && CD Beldin's Dacha;`

`CD Entrance && CD Hidden Blunderbuss && DROP Ice Cold Milk Redcurrant 2.adg;`

`Device On C:\Christmas Event\Dun Murogh\Kharanos\Leper Gnome Experiments;`

`CD C:\Christmas Event\Dun Murogh\Kharanos\Leper Gnome Experiments\Inside, Puppy\Second Smuggler && DROP AIR8 - AIR6A > "Air3" Fine Wine.adg PRE;`

`Device On C:\Christmas Event\Dun Murogh\Kharanos\Coldridge Pass\Coldridge Valley\Anvilmar;`

`DUPE-DROP AIR8 - AIR6A > "Air3" C:\Christmas Event\Dun Murogh\Kharanos\Coldridge Pass\Coldridge Valley\Anvilmar\Go Left\Set of Blunderbuss\Redcurrant 1.1.adg PRE && Redcurrant 2.adg PRE && Redcurrant 1.adg PRE;`

`CD C:\Christmas Event\Dun Murogh\Kharanos\Thunderbrew Distillery\Main Room\Side Table && Tag Unsliced Bread Sliced Bread (3);`