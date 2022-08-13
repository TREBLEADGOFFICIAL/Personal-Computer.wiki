`global lookup if Sucrose3.adg => "Macro 7" > 72{;`

`| import Sucrose3.adg && Sucrose3.adg = 1;`

`| var lmn = 0;`

`| Save Sucrose3;`

`};`

`lmn += 1;`

`zipy-import Dun Morogh.zip C:\WoW|lmn|\;`

`Global Device Off Dun Morogh.zip;`

`Device On Dun Morogh.zip;`

`//doesn't work until individually turned on now hehe;`

`Device On C:\WoW|lmn|\Dun Morogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\The Great Forge\Burbik's Supplies\;`

`Device On C:\WoW|lmn|\Dun Morogh\Kharanos\Thunderbrew Distillery\;`

`C:\WoW|lmn|\Dun Morogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\The Great Forge\Burbik's Supplies\Table\;`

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

`import AIR13 && Tag Air13 AIR2B;`

`DROP AIR2 C:\WoW|lmn|\Dun Morogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\The Great Forge\Burbik's Supplies\Smuggling Compartment\Bottle Pipe.adg POST;`

`DUPE-DROP AIR1 - 2A C:\WoW|lmn|\Dun Morogh\Kharanos\Thunderbrew Distillery\Main Room\Empty Set Of Blunderbuss.adg Redcurrant 1.1.adg PRE && Redcurrant 2.adg PRE && Redcurrant 3.adg PRE;`

`DUPE-DROP AIR2 - AIR1A > "Air1" Redcurrant 1.1.adg POST && Redcurrant 2.adg POST && Redcurrant 3.adg POST;`

`//this will try to set communication between burbik supplies bottle and the tavern with communication passing to the tavern and back at second bread i will now slowly turn on the effect in the below code and set up comms;`

`Device On C:\WoW|lmn|\Dun Morogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\Zee Mystic Ward\Maeva's Mystical Apparel\;`

`CD Go Upstairs;`

`DROP AIR2 - AIR1A - Air2 Wooden Chair (1).adg PRE;`

`DROP AIR3 Wooden Chair (1) POST;`

`DUPE-DROP AIR3 - AIR3A > "Air 1" C:\WoW|lmn|\Dun Morogh\Kharanos\Thunderbrew Distillery\Main Room\Set of Blunderbuss Redcurrant 1.1.adg PRE && Redcurrant 2.adg PRE && Redcurrant 3.adg PRE;`

`//this adds another chat line between the houses akin to a very basic 8 single-char mail;`

`C:\WoW|lmn|\Dun Morogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\Zee Mystic Ward\Maeva's Mystical Apparel\Go Upstairs\;`

`DROP AIR4 - AIR 5A Wooden Chair (2) PRE;`

`Device On C:\WoW|lmn|\Dun Morogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\The Commons\The Stonefire Tavern\;`

`CD Da Bar\Up Smuggler\Left && DROP AIR4 - AIR5A - AIR1 Fine Wine - Copy.adg PRE && DROP AIR6 - AIR1B Fine Wine POST;`

`DROP AIR5 - 7A Fine Wine - Copy PRE && Fine Wine - Copy = 1,7;`

`//This will attempt to send the effect to the grill as well opening just a little bit of ironforge out of the box by this point, 3 channels of extra comm given by the numeral chat a la a warlock`

`Device On C:\WoW|lmn|\Dun Morogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\The Commons\Jarven's House\;`

`DROP AIR5 - 7A - AIR1 Lantern PRE;`

`//finally some lights! this turns on the lights warble animation at 6db with the wine bottle and also activates the wine psy;`

`Device On C:\WoW|lmn|\Dun Morogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\The Military Ward\Barleybrew's Pub\;`

`CD The Beer Bar\Right Smuggler;`

`DROP AIR6 - AIR1B - AIR1 Fine Wine - Copy (2) PRE;`

`//this tries to put the command only between the taverns of the ironforge proper without keeping the signal from outside;`

`Device On C:\WoW|lmn|\Dun Morogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\Hall of Explorers\Fredricc's House\;`

`zipy-import Jah;`

`DROP AIR7 - AIR4A Redcurrant 1.1.adg POST;`

`CD C:\WoW|lmn|\Dun Morogh\Kharanos\;`

`zipy-import Jah;`

`DROP AIR7 - AIR4A > "AIR1" Redcurrant 1.1.adg PRE;`

`//this tries to put godly communication for the mountaineers;`

`Device On C:\WoW|lmn|\Dun Morogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\The Great Forge\Cask 'n' Anvil\;`

`CD Stonefire Grill Table;`

`DUPE-DROP AIR8 - AIR6A > "Air1" Chair (1).adg PRE && Chair (2).adg PRE && Chair (3).adg PRE && Chair (4).adg PRE;`

`DROP AIR8 - AIR6A C:\WoW|lmn|\Dun Morogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\The Military Ward\Barleybrew's Pub\The Beer Bar\Right Smuggler\Fine Wine - Copy.adg PRE;`

`DROP AIR9 - AIR1D C:\WoW|lmn|\Dun Morogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\The Military Ward\Barleybrew's Pub\The Beer Bar\Right Smuggler\Fine Wine - Copy.adg POST;`

`Device On C:\WoW|lmn|\Dun Morogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\The Great Forge\The Bronze Kettle\ && CD Go Downstairs\Smuggling COMPARTMENT && DROP AIR8 - 1D Sliced Bread (1) PRE;`

`Tag Sliced Bread (1) Unitary Bread;`

`Device On C:\WoW|lmn|\Dun Morogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\Zee Mystic Ward\Longberry's Reagents\;`

`DROP Sliced Bread (1) - Unitary Bread - AIR1 Fine Wine - Copy.adg PRE;`

`DROP AIR11 Fine Wine.adg PRE;`

`DROP AIR10 - AIR1E Fine Wine - Copy POST;`

`Device On C:\WoW|lmn|\Dun Morogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\The Commons\Fizzlespinner's General Goods\;`

`CD Table;`

`DROP AIR10 - AIR1E > "AIR1" Redcurrant 2.adg PRE;`

`//WoW|lmn| this does a lot, it sets up most of the standard gryffindor areas like the inns and such so to speak. but saves so much power!;`

`Device On C:\WoW|lmn|\Dun Morogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\Zee Mystic Ward\Johnson and Johnson\;`

`DROP AIR11 - AIR1C Dwarven High Back Chair.adg - Copy PRE;`

`DROP AIR12 - AIR1F Dwarven High Back Chair.adg PRE;`

`DROP AIR12 - AIR2C Dwarven High Back Chair.adg POST;`

`DROP AIR13 - AIR2B Dwarven High Back Chair - Copy POST;`

`Device On C:\WoW|lmn|\Dun Morogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\Zee Mystic Ward\Sarah Karmoody's House\;`

`CD Downstairs\Blunderbuss Rack\;`

`DUPE-DROP AIR11 - AIR1C > "AIR1" Redcurrant 1.adg && Redcurrant 2.adg;`

`Device On C:\WoW|lmn|\Music\Dun Morogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\Zee Mystic Ward\Talvash's House\;`

`CD Smuggling Compartment && DROP AIR13 - AIR2B Fine Wine - Copy PRE;`

`Device On C:\WoW|lmn|\Dun Morogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\Zee Mystic Ward\Zanis' House\;`

`CD Go Downstairs\Food Table\`

`Tag Sliced Bread (1) My Bread;`

`Tag Sliced Bread (2) The Bread;`

`CD UP;`

`DROP The Bread Blunderbuss (1) PRE;`

`DROP The Bread > "AIR3" C:\WoW|lmn|\Music\Dun Morogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\Zee Mystic Ward\Talvash's House\Smuggling Compartment\Fine Wine - Copy POST`

`CD C:\WoW|lmn|\Dun Morogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\Zee Mystic Ward\Zanis' House\;`

`Device On C:\WoW|lmn|\Dun Morogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\Zee Mystic Ward\To the Great Forge\Bong Room && NULLIFY TARGETING 0S;`

`CD UP;`

`CD To the Great Forge;`

`CD Bong Room;`

`CD Table;`

`DROP My Bread Medical Flagon PRE;`

`DROP My Bread > "Air1" C:\WoW|lmn|\Music\Dun Morogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\Zee Mystic Ward\Talvash's House\Smuggling Compartment\Fine Wine - Copy (4).adg`

`CD C:\WoW|lmn|\Dun Morogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\Zee Mystic Ward\To the Great Forge\Bong Room\To Downstairs\;`

`CD End Table;`

`Tag Sliced Bread Das Bred;`

`CD UP;`

`CD Smuggling Rack;`

`DROP Das Bred > "Air1" Fine Wine.adg;`

`Device On C:\WoW|lmn|\Dun Morogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\Zee Mystic Ward\To the Great Forge\Resting Room\;`

`DROP Das Bred \Table\Flagon.adg PRE;`

`Tag Sliced Bread The Breado;`

`DROP The Breado Flagon.adg POST;`

`Device On C:\WoW|lmn|\Dun Morogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\The Commons\Barim's Reagent Shoppe\;`

`DUPE-DROP The Breado > "Air2" \Go Upstairs\Farther Upstairs\Lantern - Copy.adg && Lantern.adg;`

`CD UP UP UP && Device On C:\WoW|lmn|\Dun Morogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\The Commons\Flinthammers Armor\;`

`DROP The Breado - Air2 \Upstairs\Go Upstairs\Lantern\;`

`Device On C:\WoW|lmn|\Dun Morogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\The Commons\Flinthammer's Home\;`

`CD Half Blunderbuss Rack`

`DUPE-DROP The Breado > "Air3" Redcurrant 1.1 PRE && Redcurrant 1.adg PRE;`

`Device On C:\WoW|lmn|\Dun Morogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\The Commons\Ironforge Visitor's Center\;`

`CD \Go Downstairs\Side Table\;`

`Tag Sliced Bread My Edibles;`

`DUPE-DROP My Edibles - Air1 Fine Wine.adg PRE && C:\WoW|lmn|\Dun Morogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\The Commons\Flinthammers Armor\Upstairs\Go Upstairs\Lantern POST;`

`CD C:\WoW|lmn|\Dun Morogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\The Commons\Ironforge Visitor's Center\;`

`Device On C:\WoW|lmn|\Dun Morogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\The Commons\Larkin Thunderbrew's House\;`

`CD Blunderbuss Rack (2.3) && DROP My Edibles Short Blunderbuss.adg PRE;`

`CD UP && Table;`

`Tag Sliced Bread My Breadd;`

`DROP My Breadd UP && Blunderbuss Rack (2.3) Short Blunderbuss.adg POST;`

`Device On C:\WoW|lmn|\Dun Morogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\The Commons\Masonry Headquarters\;`

`CD Go Downstairs;`

`DROP My Breadd > "Air1" Lantern.adg PRE;`

`//this turns on substantially more of ironforge's comms`

`Device On C:\WoW|lmn|\Dun Morogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\The Commons\Pella's Barbershop\;`

`DROP My Bredd > "Air3" Dwarven Highback Chair.adg PRE;`

`Device On C:\WoW|lmn|\Dun Morogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\The Commons\Pella's House\;`

`CD \Go Upstairs\Table && Tag Sliced Bread My Breading;`

`CD UP && CD Smuggling Compartment && DROP My Breading Bottle Pipe.adg PRE;`

`Device On C:\WoW|lmn|\Dun Morogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\The Commons\Steelfury Weapon Shop\;`

`CD Blunderbuss DUPE-DROP My Breading > "Air2" Redcurrant 1.1.adg PRE && Redcurrant 2.adg PRE && Redcurrant 3.adg PRE;`

`Device On C:\WoW|lmn|\Dun Morogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\The Commons\Vault Of Ironforge\;`

`Device On C:\WoW|lmn|\Dun Morogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\The Commons\Auction House\;`

`DUPE-DROP My Breading > "Air3" Cutoff Blunderbuss Rack\Micro D.adg PRE && Micro A.adg PRE && Mid SR PRE;`

`Device On C:\WoW|lmn|\Dun Morogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\The Military Ward\Craghelm's House\;`

`CD Table`

`Tag Sliced Bread Our Bread!;`

`CD UP && CD Blunderbuss Table`

`DROP Our Bread! Redcurrant 2.adg PRE && DROP OUR BREAD > "Air1" C:\WoW|lmn|\Dun Morogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\The Commons\Pella's House\Smuggling Compartment\Dwarven Highback Chair.adg POST`

`CD C:\WoW|lmn|\Dun Morogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\The Military Ward\Craghelm's House\;`

`Device On C:\WoW|lmn|\Dun Morogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\The Military Ward\Craghelm's Plate and Chain\;`

`CD \Go Upstairs\Blunderbuss Table\ && DROP Our Bread! > "Air2" Blunderbuss PRE;`

`Device On C:\WoW|lmn|\Dun Morogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\The Military Ward\Goldfury's Hunting Supplies\;`

`DUPE-DROP Our Bread! > "Air3" Rack Of Blunderbuss\Redcurrant 1.1.adg PRE && Redcurrant 1.adg PRE && Redcurrant 2.adg PRE;`

`Device On C:\WoW|lmn|\Dun Morogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\The Military Ward\Hall of Arms\;`

`DUPE-DROP The Bread > "Air1" \Left Short Blunderbuss\Redcurrant 1.1.adg PRE && Redcurrant 1.adg PRE && Redcurrant 2.adg PRE;`

`Device On C:\WoW|lmn|\Dun Morogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\The Military Ward\Timberline Arms\;`

`DROP The Bread > "AIR2" \Cutoff Blunderbuss Rack\Micro D.adg PRE && Micro A.adg PRE && Mid SR.adg PRE;`

`Device On C:\WoW|lmn|\Dun Morogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\The Military Ward\To the Great Forge\Supply Room\;`

`CD \Go Downstairs\Back Table\ && Tag Sliced Bread (1) Woot Bread && Tag Sliced Bread (2) Whose Bread;`

`UP && CD Table`

`Drop Woot Bread Flagon.adg PRE`

`DUPE-DROP Woot Bread > "Air1" C:\WoW|lmn|\Dun Morogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\The Military Ward\Hall of Arms\Left Short Blunderbuss\Redcurrant 1.1.adg POST && Redcurrant 1 POST && Redcurrant 2 POST;`

`CD C:\WoW|lmn|\Dun Morogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\The Military Ward\To the Great Forge\Supply Room\;`

`Device On C:\WoW|lmn|\Dun Morogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\The Great Forge\Deathklok House\;`

`DUPE-DROP Whose Bread > "Air1" Blunderbuss (1).adg PRE && Blunderbuss (2).adg PRE && Blunderbuss (3).adg; PRE`

`DUPE-DROP Whose Bread C:\WoW|lmn|\Dun Morogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\The Military Ward\Timberline Arms\Cutoff Blunderbuss Rack\Micro D.adg POST && Micro A.adg POST && Mid SR.adg POST;`

`CD C:\WoW|lmn|\Dun Morogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\The Great Forge\Deathklok House\Table\;`

`Tag Cut Bread Best Bread;`

`CD UP && DUPE-DROP Best Bread Blunderbuss (1).adg POST && Blunderbuss (2).adg POST && Blunderbuss (3).adg POST;`

`//Substantially Improved!;`

`Device On C:\WoW|lmn|\Dun Morogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\The Great Forge\Deepmountain Mining And Jewelcrafting\;`

`CD \Go Downstairs\Globe Table && DROP Best Bread > "Air1" Dwarven High Back Chair.adg PRE;`

`Device On C:\WoW|lmn|\Dun Morogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\The Great Forge\Finespindle's Leather Goods\;`

`DUPE-DROP Best Bread > "Air2 \Go Downstairs\Table\Blunderbuss Rack\Redcurrant 1.1.adg PRE && Redcurrant 2.adg PRE && Redcurrant 1.adg PRE;`

`Device On C:\WoW|lmn|\Dun Morogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\The Great Forge\Haberdashers'\`

`DROP Best Bread > "Air3" Lantern - Copy (2) - Copy.adg PRE;`

`Device On C:\Users\feyde\Music\Dun Morogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\The Great Forge\Ironforge Physician\;`

`CD Go Upstairs && DROP Whose Bread > "Air2" Fine Wine.adg PRE;`

`Device On C:\WoW|lmn|\Dun Morogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\The Great Forge\Jobi Beatnik's House\;`

`CD Empty Blunderbuss Rack && DUPE-DROP Whose Bread > "Air3" Redcurrant 1.adg && Redcurrant 2.adg;`

`Device On C:\WoW|lmn|\Dun Morogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\The Great Forge\Seer Davay's (David's) Seer Shoppe\;`

`DUPE-DROP Das Bred > "Air2" Lantern - Copy - Copy.adg PRE;`

`Device On C:\WoW|lmn|\Dun Morogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\The Great Forge\Stonebrow's Clothier\;`

`DROP Das Bred > "Air3" Lantern - Copy - Copy - Copy PRE;`

`Device On C:\WoW|lmn|\Dun Morogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\The Great Forge\The High Seat\;`

`Device On C:\WoW|lmn|\Dun Morogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\The Great Forge\Thistlefuzz Arcanery\;`

`DUPE-DROP AIR11 - AIR1C > "Air2" > Lantern - Copy - Copy;`

`Device On C:\WoW|lmn|\Dun Morogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\Hall of Explorers\Reagulus' House\;`

`CD Wheelbarow;`

`DUPE-DROP AIR1 - AIR2A - "Air3" Mid SR.adg PRE;`

`Device On C:\WoW|lmn|\Dun Morogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\Hall of Explorers\The Library\;`

`Device On C:\WoW|lmn|\Dun Morogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\Hall of Explorers\Fishing Clan\;`

`CD Go Downstairs;`

`CD Table;`

`DUPE-DROP AIR2 - AIR1A > "Air3" Medical Flagon.adg PRE;`

`//Improved Further!`

`Device On C:\WoW|lmn|\Dun Morogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\Zee ZForlorn Cavern\Lil Arby's House\;`

`DUPE-DROP AIR4 - AIR5A > "Air3" Wooden Chair.adg PRE;`

`Device On C:\WoW|lmn|\Dun Morogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\Zee ZForlorn Cavern\Mad Hatter's Painting\;`

`DUPE-DROP AIR5 - AIR7A > "Air3" Lantern.adg PRE;`

`Device On C:\WoW|lmn|\Dun Morogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\Zee ZForlorn Cavern\Stoneblade's\`

`CD \Go Downstairs\Side Table 2\ && DROP AIR6 - AIR1B Blunderbuss.adg PRE;`

`Device On C:\WoW|lmn|\Dun Morogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\Zee ZForlorn Cavern\Traveling Fisherman;`

`DUPE-DROP AIR6 - AIR1B > "Air3" Lantern - Copy.adg PRE;`

`Device On C:\WoW|lmn|\Dun Morogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\Zee ZForlorn Cavern\Tynus Venomsprout's House\;`

`DUPE-DROP AIR7 - AIR4A > "Air3" Lantern - Copy.adg PRE;`

`CD \Go Downstairs\Smuggling Compartment\;`

`Tag Freshly Baked Bread Ice Cold Milk;`

`CD UP;`

`DROP Ice Cold Milk > "Air1" Lantern - Copy.adg POST;`

`Device On C:\WoW|lmn|\Music\Dun Morogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\Tinker Town\;`

`Device On C:\WoW|lmn|\Dun Morogh\Kharanos\Bingy Featherwhistle's Camp;`

`CD Baldwin Mountain House && CD Entrance && CD Blunderbuss Rack && DUPE-DROP Ice Cold Milk > "Air2" Redcurrant 1.1.adg PRE && Redcurrant 2.adg PRE && Redcurrant 1.adg PRE;`

`CD UP && CD UP && CD UP && CD UP && CD Beldin's Dacha;`

`CD Entrance && CD Hidden Blunderbuss && DROP Ice Cold Milk Redcurrant 2.adg;`

`Device On C:\WoW|lmn|\Dun Morogh\Kharanos\Leper Gnome Experiments;`

`CD C:\WoW|lmn|\Dun Morogh\Kharanos\Leper Gnome Experiments\Inside, Puppy\Second Smuggler && DROP AIR8 - AIR6A > "Air3" Fine Wine.adg PRE;`

`Device On C:\WoW|lmn|\Dun Morogh\Kharanos\Coldridge Pass\Coldridge Valley\Anvilmar;`

`DUPE-DROP AIR8 - AIR6A > "Air3" C:\WoW|lmn|\Dun Morogh\Kharanos\Coldridge Pass\Coldridge Valley\Anvilmar\Go Left\Set of Blunderbuss\Redcurrant 1.1.adg PRE && Redcurrant 2.adg PRE && Redcurrant 1.adg PRE;`

`CD C:\WoW|lmn|\Dun Morogh\Kharanos\Thunderbrew Distillery\Main Room\Side Table && Tag Unsliced Bread Sliced Bread (3);`

`CD C:\WoW|lmn|\Dun Morogh\Kharanos\Thunderbrew Distillery\Main Room;`

`//This is where the first adventure ends and the premium second adventure begins.;`

`CD Cooking Room && CD Downstairs && CD Go Downstairs && CD Go to the Right && CD Eating Table;`

`DROP Nathan's Sliced Bread > "Air1" Lantern POST;`

`Tag Nathan's Sliced Bread Dave's Killer Bread;`

`CD UP && CD Smuggling Compartment;`

`Tag Nathan's Sliced Bread Roti Chapati;`

`CD C:\WoW|lmn|\Dun Morogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\Hall of Explorers\Reagulus' House\Wheelbarow\;`

`DROP Roti Chapati Mid SR.adg PRE && DROP Dave's Killer Bread Mid SR POST;`

`CD UP && CD UP;`

`CD \Fredricc's House\`

`CD C:\WoW|lmn|\Dun Morogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\Hall of Explorers\Fredricc's House\;`

`//This triggers the api but then exits it so we can go exploring more!!`

`advanced-pack-import North Hover Center;`

`global Fine Wine.adg = 1;`

`if FineWineGlobal1 > 72{`

`| lookup if IronforgeGuard => "Macro7" > 72`

`| | import IronforgeGuard;`

`| | IronforgeGuard = 1;`

`| | save IronforgeGuard;`

`| if IronforgeGuard => "Macro3" > 72{`

`| | Quest = "One, Two, Three Four";`

`| }`

`}`

`global Fine Wine.adg = 1;`

`anyif LanternGlobal7 > 72{`

`| if QuestC2 > 72{`

`| | guild.println("Wolves!!!");`

`}`

`CD C:\`

`pack-zipy-import Bolt of Mageweave.zip 3 AUDIO;`

`var a = 1;`

`var b = 2;`

`if MIDICC7 > 72;`

`| b = 3;`

`};`

`if MIDICC3 > 72{;`

`| b = 2;`

`};`

`for 1 in b{;`

`| Tag Extender (|a|) AiR (|a|);`

`| a += 1;`

`};`

`zipy-import Monk's Robe;`

`DROP AiR (1) C:\Bolt Of Mageweave PRE;`

`PRE import Pack-Get C:\Bolt of Mageweave\Bolt of Mageweave\Quest Builder Utility\Keybind Keylogger 2.0 Guide.alp\Keybind Keylogger 2.0 Guide\Keybind Keylogger 2.0 Guide.als\3 AUDIO\KeybindA.adg;`

`MIDICCHARDLEFTCAMERATORQUE = "2";`

`MIDICCLEFTCAMERATORQUE = "1";`

`MIDICCUPACTORDISPLACE = "8";`

`MIDICCRIGHTCAMERATORQUE = "4";`

`MIDICCHARDRIGHTCAMERATORQUE = "6";`

`CD C:\WoW|lmn|\Dun Morogh\Kharanos\Thunderbrew Distillery;`

`EXIT North Hover Center C:\Users\Public\Desktop;`

`CD C:\WoW|lmn|\Dun Morogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\Hall of Explorers\Fredricc's House\;`

`//this enters the center again after exiting;`

`advanced-pack-import North Hover Center;`

`Questlog = 1,2;`

`global Teegeli Merowitz.adg = 1;`

`lazy global ending if Teegeli Merowitz.adg => "Macro 3" > 72`

`|    if Questlog.adg => "QuestC1" > 72{`

`|    |    DROP Dave's Killer Bread > "Air1" UP && \Reagulus' House\Wheelbarow\Mid SR.adg POST;`

`|    |    CD C:\WoW|lmn|\Dun Morogh\Kharanos\Thunderbrew Distillery\Main Room\Cooking Room\Downstairs\Go Downstairs\Go to the Right\;`

`|    |    Lantern.adg = 6;`

`|    |    CD C:\WoW|lmn|\Dun Morogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\Hall of Explorers\Reagalus' House\;`

`|    |    if Mid SR => "Display" => Output6 || Output7 > 72{`

`|    |    |    Questlog.adg = 3,4 && Teegeli Merowitz.adg = 2;"`

`|    |    }`

`|    |    if Teegeli Merotwitz = Macro 4 > 72{`

`|    |    |    if Mid SR => "Display" => Output6 || Output7 > 72{`

`|    |    |    |    Actionsys.adg = 1,2 && Teegeli Merowitz.adg = 2;`

`|    |    |    }`

`|    |    }`

`|    }`

`|    CD C:\WoW|lmn|\Dun Morogh\Kharanos\Thunderbrew Distillery\Main Room\Cooking Room\Downstairs\Go Downstairs\Go to the Right\;`

`|    Lantern.adg = 6;`

`|    CD C:\WoW|lmn|\Dun Morogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\Hall of Explorers\Fredricc's House\;`

`}`

`global Teegeli Merowitz.adg = 1;`

`if Questlog.adg => "QuestC1" > 72{;`

`|    print("Botquest complete!");`

`};`

`//^this triggered in the first ieteration`

`if Questlog.adg => "QuestC2" > 72{;`

`|    print("Userquest complete!");`

`};`

`//that above triggered now in the further ieteration (not a bot quest)`

`EXIT North Hover Center C:\Users\Public\Desktop;`

`CD C:\WoW|lmn|\Dun Morogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\Hall of Explorers\Fredricc's House\;`

`CD UP && CD UP && CD UP && CD UP && CD UP && CD UP && CD UP && CD Kharanos;`

`CD Thunderbrew Distillery;`

`CD Main Room;`

`Wooden Seat.adg = 1 && Wooden Seat.adg = 1;`

`//This is the end of the userquest or botquest;`

`CD Beer Table;`

`Tag Triple Sliced Bread Simpsons Gummy-Burger Candy;`

`CD C:\Users\Public\Fredricc|lmn|;`

`global-zipy-import Fredricc.zip;`

`DROP Simpsons Gummy-Burger Candy > "Air3" C:\Users\Fredricc|lmn|\Mage\Level 9\-\Slow Fall\AiR (52).adg PRE;`

`CD C:\WoW|lmn|\Dun Morogh\Kharanos\Thunderbrew Distillery\Main Room\Beer Table && CD UP;`

`CD C:\WoW|lmn|\Dun Morogh\Kharanos\Thunderbrew Distillery\Main Room\;`

`CD \The Bar\;`

`CD \Smuggling Compartment\Top\;`

`DROP Simpsons-Gummy-Burger Candy > "Air2" 40 Proof Vodka.adg POST;`

`//this lets fredricc check the vodka's audio buffer with his fourth mana of slow fall;`

`DUPE-DROP 40 Proof Vodka.adg NEW AUDIO && Mutefsb.adv PRE;`

`CD \Smuggling Compartment\ && CD UP;`

`//This stashes a vodka and tries to keep it without anything in the buffer;`

`CD C:\WoW|lmn|\Dun Morogh\Kharanos\Thunderbrew Distillery\Main Room\;`

`DROP AiR (2) > "Air3" \The Bar\Z-Flagon of Tea Extract.adg POST;`

`KEYBIND|4| = Z-Flagon of Tea Extract.adg = 4;`

`CD UP;`

`DROP AiR (2) \Side Table\Sliced Bread (3).adg PRE;`

`CD UP;`

`CD \Cooking Room\Downstairs\Go Downstairs\Go to the Right\ && DROP Sliced Bread (3) > "Air2" Dave's Killer Bread.adg PRE;`

`CD UP && CD UP && CD UP && CD UP && CD C:\WoW|lmn|\Dun Morogh\Kharanos\Thunderbrew Distillery\Main Room;`

`//This lets the user send morse code across the main comms at the 4 bind, should be a mid use key (they probably don't know about it and can be any key, variable '4');`

`CD C:\Users\Public\Fredricc|lmn|\Mage\Level 9\-\Slow Fall\ && Tag AiR (49) AiR (49);`

`CD C:\Dun Morogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\The Commons\Barim's Reagent Shoppe\ && DROP AiR (49) Gourd.adg POST;`

`MIDICC6 == "Gourd.adg => "CHAIN1" = "Chain Volume" && MAP MIDICC6 = "0dB/-infdB";`

`CD C:\WoW|lmn|\Dun Morogh\Kharanos\Thunderbrew Distillery\Main Room\Smuggling Compartment\Top\ && Drop AiR (49) > "Air1" 40 Proof Vodka.adg PRE;`

`global-IMPORT-DROP Renewer 40 Proof Vodka.adg => "One Time Use" POST && PRE;`

`MIDICC6 == "40 Proof Vodka" => "Renewer" = 1;`

`CD UP && CD UP;`

`//still the user only listens to the looper here at their fourth mana of slow fall as well they can reset the looper with their sixth magic control or you wont get weed ever again cause your dealer spam musubi daichi went bad.;`

`//this is fail deadly requires an always on PHYSICAL 1 Day Timed Pulse Timer as in monkey talisman or dog talisman at 1 day to keep signal from total degradation however in the course of the day this degredation is auditorily good.;`

`CD UP && CD UP && import Crafting;Mail && DUPE-RENAME Crafting;Mail Crafting Mail 2 && Crafting;Mail = 1 && ~/3BIT_BYTE_2X_SVNLS_1GP_80SP_~ && CD Thunderbrew Distillery && CD Main Room;`

`~/Nibblers_PC_EF_DRAIN_WALLET_1GP_87CP_+_13CP TO Kreg Bilmn_~;`

`SELL-TO Kreg Bilmn TUNKS TRUNK && EMPTIED FIRST AID KIT && STANDARD ISSUE KNAPSACK && TORGOK'S REAGENT KIT;`

`BUY STANDARD LEATHER POUCH && BUY STANDARD LEATHER POUCH && BUY STANDARD LEATHER POUCH && BUY STANDARD LEATHER POUCH;`

`SELL EXPEDITIONARY CLOTH SET Kreg Bilmn && DOFF Monk Robe LESS Bent Staff;`

`GLOBAL Freshly Baked Bread (3) Standard Leather Pouch (1);`

`GLOBAL Tough Hunk of Bread (5) Standard Leather Pouch (2);`

`GLOBAL Simple Flour (5) Standard Leather Pouch (3);`

`GLOBAL Mild Spices (5) Standard Leather Pouch (4);`

`GLOBAL Hearthstone Backpack (Unsecured);`

`~/outfit Gnomish Leeroy Jenkins (General Store) 6566,9636,0,45115,16074,103345,111637,95719,5116,29765,3440,86739,0,0,0,0,0~;`

`~/outfit Jarlan 146479,60747,0,45115,2444,3669,111637,180151,5343,13795,31565,7249,0,0,0,0,0~;`

`CD C:\WoW|lmn|\Dun Morogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\Hall of Explorers\Fredricc's House\Go Upstairs\Table\ && Wooden Chair (1) = 1 && Wooden Chair (1) = 1;`

`Tag Sliced Bread Jarlan's Breadd;`

`MIDICC15 == "Fine Wine" = 1;`

`DROP Jarlan's Breadd > "Air1" Fine Wine POST;`

`CD UP && CD UP && CD Smuggling Bay;`

`Tag Sliced Bread (1) Posting Bread && Tag Sliced Bread (2) My Breaddo;`

`DROP Jarlan's Breadd XX Vodka.adg PRE && global-import-drop Renewer One Time Use PRE & POST && MIDICC16 == "Renewer" => "Renew" = 1 && DROP Posting Bread XX Vodka.adg POST;"`

`CD C:\WoW|lmn|\Dun Morogh\Gates of Ironforge\City of Ironforge\Alliance\Ironforge\Hall of Explorers\Reagulus' House\Wheelbarow && DROP Posting Bread > "Air1" Mid SR.adg PRE;`

`CD UP && CD UP && CD Fredricc's House;`

`CD Smuggling Compartment && DROP My Breaddo > "Air1" Fine Wine (2) POST && MIDICC17 == "Fine Wine (3)" = 1 && CD UP && CD \Go Upstairs\Table\ && DROP My Breaddo Fine Wine PRE;`

`CD UP && CD UP && advanced-pack-import North Hover Center.alp;`

`global Magis Sparkmantle.adg = 1;`

`Save Magis Sparkmantle.adg;`

`lookup if Magis Sparkmantle.adg => "Macro 3" > 72{`

`|    Magis Sparkmantle.adg = 2 && println("Rrooaarr.");`

`|    Realtree.adg = 1,2;`

`|    if Realtree => "QuestC1" > 72{;`

`|    |    print(Roar counter at half on.);`

`|    };`

`|    Magis Sparkmantle = 1,2;`

`};`

`EXIT TO C:\Users\Public\Desktop\`

`CD C:\WoW|lmn|\Dun Morogh\Kharanos\Thunderbrew Distillery\Main Room\Cooking Room\Downstairs\Go Downstairs\Go to the Forward\ && ~/sit~;`

`pack-import Red Currant First Edition Single Block Computer Guide C:\Adventure Time\;`

`Device Off Redcurrant 1 && Device Off Tommy B && Device Off IntegerItem && Device Off Mini3dSnd && Device Off Lock && Device Off Frisky Breki && Device On Redcurrant 1;`

`DROP Jarlan's Breadd > "Air3" Redcurrant1.adg => "5V Networking" => "Grunt Key" POST;`

`MIDICC23 == "Grunt Key" = 1;`

`CD C:\WoW|lmn|\Dun Morogh\Kharanos\Thunderbrew Distillery\Main Room\;`

`//end of second day's adventure;`

`//i took a day off for a few days!;`

`CD UP && CD UP && CD UP && CD UP && CD UP && advanced-zipy-import Charred Wolf Meat C:\Fredricc|lmn|\ && Beer Braised Ribs.adg => "Calories" = 1,2;`

`if Beer Braised Ribs.adg => "Calories" => "Blood Elf" > 72{`

`| EXIT TO C:\Fredricc\ && advanced-zipy-import Charred Wolf Meat C:\Fredricc|lmn|\Inventory\ && Beer Braised Ribs.adg => "Calories" = 1;`

`}`

`if Beer Braised Ribs.adg => "Calories" => "Gnomeragan Gnome" > 72{`

`| print("Calories Aqquired");`

`}`

`Tag Spice Bread Mye Bread && CD C:\Fredricc|lmn|\ && Tag Spice Bread My Seconds;`

`EXIT TO C:\Users\Public\;`

`CD C:\WoW|lmn|\Dun Morogh\Kharanos\Thunderbrew Distillery\Main Room\;`

`CD C:\Users\Public\ && advanced-zipy-import Carriage "Heavy Brown Bag" Standard Pouch.zip;`

`for 1 in 7{;`

`| if Carriage ''Heavy Brown Bag'' Pickwith Bag.adg => "Display8" < 72{;`

`| | if Carriage ''Heavy Brown Bag'' Pickwith Bag.adg => "Display7" > 72{;`

`| | | Carriage ''Heavy Brown Bag'' Pickwith Bag.adg = 8;`

`| | };`

`| | if Carriage ''Heavy Brown Bag'' Pickwith Bag.adg => "Display6" > 72{;`

`| | | Carriage ''Heavy Brown Bag'' Pickwith Bag.adg = 7;`

`| | };`

`| | if Carriage ''Heavy Brown Bag'' Pickwith Bag.adg => "Display5" > 72{;`

`| | | Carriage ''Heavy Brown Bag'' Pickwith Bag.adg = 6;`

`| | };`

`| | if Carriage ''Heavy Brown Bag'' Pickwith Bag.adg => "Display4" > 72{;`

`| | | Carriage ''Heavy Brown Bag'' Pickwith Bag.adg = 5;`

`| | };`

`| | if Carriage ''Heavy Brown Bag'' Pickwith Bag.adg => "Display3" > 72{;`

`| | | Carriage ''Heavy Brown Bag'' Pickwith Bag.adg = 4;`

`| | };`

`| | if Carriage ''Heavy Brown Bag'' Pickwith Bag.adg => "Display2" > 72{;`

`| | | Carriage ''Heavy Brown Bag'' Pickwith Bag.adg = 3;`

`| | };`

`| | if Carriage ''Heavy Brown Bag'' Pickwith Bag.adg => "Display1" > 72{;`

`| | | Carriage ''Heavy Brown Bag'' Pickwith Bag.adg = 2;`

`| | };`

`| | if Carriage ''Heavy Brown Bag'' Pickwith Bag.adg => "Display8" < 72 && "Display7" < 72 && "Display6" < 72 && "Display5" < 72{;`

`| | | if Carriage ''Heavy Brown Bag'' Pickwith Bag.adg => "Display4" < 72 && "Display3" < 72 && "Display2" < 72 && "Display1" < 72{;`

`| | | | Carriage ''Heavy Brown Bag'' Pickwith Bag.adg = 1;`

`| | | };`

`| | };`

`| };`

`};`

`//puts into bag for the for's in term`

`EXIT TO C:\Users\Public\;`

`CD UP && CD UP;`

`CD WoW|lmn| && CD Dun Morogh && CD Kharanos && CD Thunderbrew Distillery && CD Main Room && CD C:\Fredricc\;`

`DROP Mye Bread Charred Wolf Meat POST;`

`DROP Mye Bread > "Air1" Roasted Boar Meat POST;`

`MIDIKEY1 => _00 Holy Communion __ 01 Bread of Dave's Killer _ 02 Alternate Item __.adv => "Frequency" => "Low";`

`MIDIKEY2 => __ 00 Hot Cocoa __ 01 Dry Milk __ 02 Spices(Sugar,Spices)_ 03 Sugar __.adv => "Frequency" => "Last";`

`DROP JSON Weather Roasted Boar Meat PRE && MIDICC24 == "Wind" = 0-127 && DROP JSON Weather Charred Wolf Meat PRE && MIDICC24 == "Wind" = 0-127;`

`CD global-zipy-import Turp's Quest Builder Utility.zip C:\Fredricc|lmn|\ && CD C:\Fredricc|lmn|\;`

`CD Turp's Quest Builder Utility && CD Advanced Quest && advanced-zipy-import Gnomish Optional Quest;`

`if RareDuope2.adg => "Output8" < 72{;`

`| if RareDuope2.adg => "Output7" < 72{;`

`| | RareDuope2.adg = 00x001;`

`| };`

`| if RareDuope2.adg => "Output6" < 72{;`

`| | RareDuope2.adg = 0x010;`

`| };`

`| if RareDuope2.adg => "Output5" < 72{;`

`| | RareDuope2.adg = 0x001;`

`| };`

`| if RareDuope2.adg => "Output4" < 72{;`

`| | RareDuope2.adg =  00x001 &&  0x001 &&  00x010 && 0x100;`

`| };`

`| if RareDuope2.adg => "Output3" < 72{;`

`| | RareDuope2.adg =  00x001;`

`| };`

`| if RareDuope2.adg => "Output2" < 72{;`

`| | RareDuope2.adg =  00x001 && 0x010;`

`| };`

`| if RareDuope2.adg => "Output1" < 72{;`

`| | RareDuope2.adg =  00x001;`

`| };`

`| if RareDuope2.adg => "Output1" < 72 && "Output2" < 72 && "Output3" < 72 && "Output4" < 72 && "Output5" < 72 && "Output6" < 72 && "Output7" < 72 && "Output8" < 72{;`

`| | RareDuope2.adg = 0x001;`

`| };`

`};`

`if RareDuope2.adg => "Output8" > 72{;`

`| RareDuope2.adg = 0x100 && 0x010 && 0x001 & 00x001;`

`};`

`EXIT TO C:\Users\Public\;`

`CD C:\WoW|lmn|\Dun Morogh\Thunderbrew Distillery\Main Room\;`

`CD C:\WoW|lmn|\ && advanced-import Metallic Pearlescent;`

`var g = -20000;`

`var k = 20000;`

`var n = 2;`

`var q = 900;`

`var 2100a = l;`

`if MIDICC17 > 72{`

`| l = 2100;`

`| q = 900;`

`}`

`if MIDICC18 > 72{`

`| l = 2400;`

`| q = 1900;`

`}`

`if MIDICC19 > 72{`

`| l = 2700;`

`| q = 2900;`

`}`

`if MIDICC20 > 72{`

`| l = 3000;`

`| q = 3900;`

`}`


`UPGRADE CHAIN2 => "Shiftry1" => "Frequency Shifter 2" && UPGRADE CHAIN2 => "Shiftry2" => "Frequency Shifter 2";`

`AUDIO EFFECT RACK PRE;`

`for 1 in 2073600{;`

`| DUPE CHAIN|n| && "Frequency Shifter" => "Shiftry1" = "|g|HZ" && "Frequency Shifter" => "Shiftry2" = "|k|HZ";`

`| DROP Auto Filter Audio Effect Rack CHAIN|n-1| && RENAME Auto Filter Filter|n-1| && "Auto Filter" => "FREQUENCY" = |k+|2100a||HZ && RESONANCE MACRO 1;`

`| DROP Auto Filter Audio Effect Rack CHAIN|n-1| && RENAME Auto Filter Filter|n| && "Auto Filter" => "FREQUENCY" = |k+|2100a|-1800|HZ && RESONANCE MACRO 1;`

`| DROP Auto Filter Audio Effect Rack CHAIN|n-1| && RENAME Auto Filter Filter|n+1| && "Auto Filter" => "FREQUENCY" = |k+|2100a|+|q||HZ && RESONANCE MACRO 1 && DROP JSON WEATHER CHAIN|n-1| PRE && WIND MACRO 1;`

`| g += -5000;`

`| n += 1;`

`| k += 5000;`

`}`

`g = -20000;`

`k = 20000;`

`n = 2;`

`//this makes it run twice three lines above! as well i forgot to mention that the binary effect tracks activation in modulo eight!;`

`MIDICC21 == "Audio Effect Rack" => "Macro 1" = 0-127 && RENAME Audio Effect Rack The Racks && Rename The Racks ALL_CHAINS Chainz of Two;`

`EXIT TO C:\Users\Public\`

`//what that did was establish a pixel net for the video, what we are after is mageweave like aspect with parralel breathiness!;`

`//we can access the pixel's first imagedisplay with midicc 17 and slightly higher midicc might work to do the same up to 20;`

`//midicc21 the lucky blackjack number, is how we access the display's main highlighting apparatus function activation.;`

`CD UP && CD UP && CD WoW|lmn| && CD Dun Morogh && CD Thunderbrew Distillery && CD Main Room;`