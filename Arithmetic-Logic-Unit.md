# Arithmetic Logic Unit

**Introduction**

The arithmetic logic unit counts numbers. It takes the count of the number of knobs that are high.

FOR EXAMPLE: `ByteStaff.adg = 1,2,3;` returns a true if we then call `if ByteStaff.adg => "Display" => Output3 > 72`.

More advanced, we can use the byte staff to increment and count for a for loop triggered by the single microprocessor.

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