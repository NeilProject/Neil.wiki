These functions are all built into Neil and can be used by default. Please note they are likely reliant on underlying APIs provided by Lua itself, and if they are not all loaded some functions can malfunction. All of them are declared as constant and can thus not be overwritten.

# (bool,...) Invoke(delegate func,...)

If func is a function it will execute this function and return true along with the function's regular return values. If func is 'nil' then it will return false. This function can be a safe way to call variable delegates.

# delegate Each(table tab)

Can be used to iterate array based tables, just like ipairs. However unlike ipairs the index numbers are not returned. Only the values.

# string ExtractExt(string file)

Returns the extension of a file

# bool Prefixed(string str,string pre)

Returns "true" if the string is prefixed with the desired prefix

# delegate SPairs(table tab)

Can be used to iterate map based tables, just like pairs, however SPairs will sort the keys.

# bool Suffixed(string str,string suf)

Returns 'true' if a string is suffixed with the desired suffix

# table Split(string str, string separator)

Splits a string up as a table, based on the given separator

# string TableTypeChain(table tab)

Makes a string of all types found in an array based table. This function was a bit of a cover-up for the non-existance of function overloading in Neil, but at least this way parameters can be evaluated trough a switch statement.

# string Type(arg)

Will return the type of 'arg' as a string. Please note, this function just calls Lua's built-in function for this, and overwriting will change the effect of this function too, and deleting this function will cause this function to malfunction.

