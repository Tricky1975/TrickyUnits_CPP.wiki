# GINIE Is Not Ini Either

GINIE is nothing more but a quick configuration library, never meant to be anything special, but it helps me on many things.
This document merely explains GINIE itself and not really how the C++ library is used in C++ code (that can be added later if desired).

~~~ini
# Just an example
[cat1]
a=Hello
b=Bye
*list:summary
   a
   b
   c
*end
[cat2]
c = Hoi
d = Tot ziens
[cat3]
e = Salut
f = Au revoir
~~~
Basically GINIE uses uses categories and simple variables to be defined. The list feature allows you to list things up.
Actually not much to explain about. What should be noticed is that GINIE doesn't care about upper and lower case so "A=Hello"  and "a=Hello" will be deemed the same, and the same goes for list names and category names.

Important to note, GINIE only supports ASCII characters, and BOM will likely have even more crazy effects.

The bytecode GINIE can generate is a tag based format
The first 6 bytes should contain GENIE and then the escape code (hex 1b).
Then a 8-bit byte is used for tagging and after the tag it expects a value.
1 = category. Data 1 string containing the category name
2 = Basic var. Data 2 strings. The keyname and the value
3 = List. Data 1 string containing the name of the list. One 64bit unsinged integer containing the number of entries, and then all entries as strings
255 (or 0) = The end, stop reading. (EOF should have the same effect, however using 255 or 0 is the safer way to go. 255 is default).

A string in GINIE byte code is saved as first a 64bit unsigned integer for the string's length and next all the characters (stored as 8-bit bytes each. NON-ASCII codes strongly NOT recommended to use). Please note, GINIE does NOT use a null-character to terminate the string, and only contains exactly the same amount of bytes stated in the 64bit uint and not a single byte more.

One final note, all multi-byte integers are LITTLE ENDIAN.