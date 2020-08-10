Some methods are reserved for special use in Neil. By default these methods are prefixed with two underscores. 
For this reason I also recommend against using two underscores yourself, as your code may conflict with future versions of Neil.

# __NumberIndex

This method is called when a called class or object gets a number for an index in stead of a member name. The function can be of any type (except plua, and I recommend against "void") It is given one parameter which is the number of the index given. 

# __NumberNewIndex

And this is for when a value is assigned to a numberic index in stead of a member name. The function gets two paramters. The number of the index, and the actual value assigned.

(NOTE! I know you'd like this to be possible with strings too, but this cannot be done due to the way Lua has been set up. Lua does not see the difference between Obj.Index and Obj["Index"], and since Neil needs these strings in order call the right members, properties and methods, we got a problem there).


# __Length

Will be used when the Lua length request is done. Like "Print(#MyObject)". Please note that this only works in Lua 5.2 or later. In any older version the result will always be 0, no matter if this method is present or not. Neil does not give any parameters to __Length, and the result Lua should receive should just be returned as a value.

# __Inc
Will be called when an object is used with ++. Please note that the variable used with ++ will be redefined, so never used "void" for this type. I recommend to declare the function as "var" and to always put in "return self" when it has to end, so you can be sure this will not turn the object variable back to nil.

# __Dec
Will be called when an object is used with --. Please note that the variable used with -- will be redefined, so never used "void" for this type. I recommend to declare the function as "var" and to always put in "return self" when it has to end, so you can be sure this will not turn the object variable back to nil.