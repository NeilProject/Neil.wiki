These functions are all built into Neil and can be used by default. Please note they are likely reliant on underlying APIs provided by Lua itself, and if they are not all loaded some functions can malfunction. All of them are declared as constant and can thus not be overwritten.


# delegate Each(table tab)

Can be used to iterate array based tables, just like ipairs. However unlike ipairs the index numbers are not returned. Only the values.

# void COut(...)

Outputs all parameters to the console screen.

# string ExtractExt(string file)

Returns the extension of a file

# (bool,...) Invoke(delegate func,...)

If func is a function it will execute this function and return true along with the function's regular return values. If func is 'nil' then it will return false. This function can be a safe way to call variable delegates.

# string Left(string str, int size)

Returns the prefix of a string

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

# delegate RIPairs(table tab)

Same as IPairs but in reversed order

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

# string Trim(string str)

Removes all whitespace characters prefixing and suffixing a string

# string Type(arg)

Will return the type of 'arg' as a string. Please note, this function just calls Lua's built-in function for this, and overwriting will change the effect of this function too, and deleting this function will cause this function to malfunction.

