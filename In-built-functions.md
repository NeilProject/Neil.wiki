These functions are all built into Neil and can be used by default. Please note they are likely reliant on underlying APIs provided by Lua itself, and if they are not all loaded some functions can malfunction. All of them are declared as constant and can thus not be overwritten.

# string Chr(int asciivalue)

Returns character of the corresponding ASCII value. It actually just quicklinks to Lua's string.char

# void COut(...)

Outputs all parameters to the console screen.

# delegate Each(table tab)

Can be used to iterate array based tables, just like ipairs. However unlike ipairs the index numbers are not returned. Only the values.

# (...) Expand(table/string array) 

Breaks up a table and a string and returns all values.
~~~C
// Example
a,b,c,d = Expand({1,2,3,4}) // a will be 1, b will be 2, c will be 3 and d will be 4
~~~


# string ExtractExt(string file)

Returns the extension of a file

# bool GlobalExists(string globname)

Will return "true" if a Neil global exists. This will not check for Lua globals, only the ones declared through Neil and with case insensitivity in order.

# (bool,...) Invoke(delegate func,...)

If func is a function it will execute this function and return true along with the function's regular return values. If func is 'nil' then it will return false. This function can be a safe way to call variable delegates.

# string Left(string str, int size)

Returns the prefix of a string

# table Lua

A table containing all Lua globals. (Actually just links to Lua's _G table). This is just a constant variable and not a function.
Please note that this table is likely only to exist on Neil versions translating to Lua. If you have a Neil version translating to other targets an other table or approach may exist to grant the same functionality.

# string LuaVersion()

Returns a string containing the underlying Lua version.
(If you have a Neil translating to other languages, this function should be replaced with the equivalent of the target language).

# string Mid(string str,int position,int size=1)

Returns a substring. Position starts with 1.

# bool Prefixed(string str,string pre)

Returns "true" if the string is prefixed with the desired prefix

# void Print(...)

Outputs on the regular output. Simiar to Lua's print.

# void PrintF(string format,...)

Prints a C-Formatted string (similar to how "printf" works in C).

# string Replace(string str, string ori, string subst)

Replaces substrings inside a string

# string Right(string str, int size=1)

Returns suffix of a string

# void RemoveFromArray(table array,value)

Removes a value from an array and reorders all indexes.

# delegate RIPairs(table tab)

Same as IPairs but in reversed order

# int Round(int num)

Returns a number rounded to an integer


# delegate SPairs(table tab)

Can be used to iterate map based tables, just like pairs, however SPairs will sort the keys.

# string SPrintF(string format,...)

Returns a C-Formatted string. Look in the C manual to see how string formatting works.

# bool Suffixed(string str,string suf)

Returns 'true' if a string is suffixed with the desired suffix

# string SOut(...)

Returns all parameters merged into a string

# table Split(string str, string separator)

Splits a string up as a table, based on the given separator

# string TableTypeChain(table tab)

Makes a string of all types found in an array based table. This function was a bit of a cover-up for the non-existance of function overloading in Neil, but at least this way parameters can be evaluated trough a switch statement.

# string TRANSLATION_TARGET

Contains the name your version of Neil translates to. Normally that should be "Lua", however it's not yet been said other targets may or may not be supported in the future. (Please note, this is a standard constant and not a function)


# string Trim(string str)

Removes all whitespace characters prefixing and suffixing a string

# string Type(arg)

Will return the type of 'arg' as a string. Please note, this function just calls Lua's built-in function for this, and overwriting will change the effect of this function too, and deleting this function will cause this function to malfunction.

