Most operators are the same as they are in Lua, however some of them are not.

Below I mention the operators that are different in Neil

//, /\* \*/ 
Used for comments, just like in C

*div*
Used to divide and round down to an integer. This keyword was implemented as Lua uses "//" for this.
Please note that this operator requires Lua 5.4 or later.


'
Cannot be used for strings. This is planned to be used for character translation (A bit similar to the difference between "A" and 'A' in C).

"
So only this for strings

\[\[ \]\]
This is for multiline strings, just as in regular Lua. One warning though... Although Neil has been set up to make the translated lines in Lua have the same line number as their Neil equivalents as much as possible... Multiline strings easily mess things up.

!=
Is not... I recommend to use this in stead of ~=, although in the Lua version of Neil ~= is supported, but I don't guarantee the same for Neil versions working on other targets (if they ever get created).

!, ||, &&
These can optionally be used in stead of the keywords "not", "or" and "and", although these keywords do still work in Neil.

infinity
This replaces "...", and is therefore used for an unlimited amount of parameters in a function definition. This was a bit of a leftover of things that conflicted to easily in NIL (on which Neil is based) and something that would in Neil be too complicated to properly deal with as well.

++
Non-existent in Lua. Just an incrementor in C-style

--
Non-existent in Lua. Just an decrementor in C-style

+=
Non-existent in Lua. Can be used in C-style to get some various effects.
Type | Example | Lua equivalent
-----|---------|-----------
number | A += 1 | A = A + 1
string | A += "Hello World" | A = A .. "Hello World"
table | A += "Hello World" | A[#A+1] = "Hello World"
class | A += "Hello World" | A = A.__Add("Hello World")

-=
Similar to += but then in the negative form
Type | Example | Lua equivalent
-----|---------|-----------
number | A -= 1 | A = A - 1
table | A -= "Hello World" | Removes all entries in table A containing the string "Hello World"
class | A -= "Hello World" | A = A.__Subtract("Hello World") 

