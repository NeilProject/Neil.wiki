These identifiers are set by default in Neil, and can also not be overwritten.
This is list is not complete

# String Chr(int value)
Returns character based on the character's code

# Table Lua
A table variable containing all Lua globals (basically the _G table in Lua)

# Const String TranslationTarget
Always contains "Lua". If Neil ever gets able to be used to translate to other languages this string contains the name of that language

# Bool Assert(var Condition, string errormessage)
If the condition is not seen as true, an error of your making is thrown

# Void COut(Infinity)
Will output all given values to the console. This is a very rough output routine, only meant for debugging purposes.

# Void Print(Infinity)
Will just call Lua's version of Print

# Void PrintF(String format,Infinity)
Like C's printf()

# String SPrintF(String format,Infinity)
Formats a string in accordance of C-string formatting and returns the created string

# String Trim(String str)
Returns a string trimmed from whitespace characters

# String Left(String Str, Int Length=1)
Returns the first 'Length' characters of a string.

# String Right(String Str, Int Length=1)
Returns the last 'Length' characters of a string

# String Mid(String Str, Int Pos=1, Int Length=1)
Returns in the middle of the string

(NOTE: You can still use the :sub method on strings)

# Bool Prefixed(String Str, String Prefixed)
Returns true if the string is the requested prefix

# Bool Suffixed(String Str, String Suffix)
Returns true if the string ahs the requested suffix

# Delegate SPairs(Table Tab,Delegate Order)
Can be used in stead of pairs, and all the keys will be sorted (by default alphabetically)

