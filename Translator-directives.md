Neil supports a directive system similar to C, however a bit more primitive, I must admit. Still it does have its functionality.

As a basic rule directives are not bound to scopes, so use them with care.


Here are the directives Neil supports


## #macro <macroname> <substitute>

This is playing with fire. The #macro directive will create words that will always be substituted prior to the actual translation of the rest of the code. The macro definitions are always taken before any other action (even the pre-lexing sequnece) is taken. Macro makes no bones about its replacements and even keywords can be substituted. It does not have the full power as it has in C where macros also can have parameters, yet macros can still be a real asset when used properly. 

~~~
#macro HW Hello World
Init
   COut("HW\n")
End
~~~
Will be substited by to 
~~~
Init
   COut("Hello World\n")
End
~~~

Macros are like most of the rest of the features Neil provides CASE INSENSITIVE.... so in the example above "hw" and "HW" will have the same effect. Macros are not tied to scopes, and will no matter where in the code they are placed always take effect. Macros prefixed with a "@" will be considered local, but that means they only take effect on the code chunk where they are defined, and will thus have no effect when scripts are called in externally by #use or something, well at least not on the script calling them... I hope I got it clear, as this is a bit hard to explain.


## #alwaysplua

AlwaysPlua can be turned "off" or "on". See the "plua" page for the pros and cons about using pluas in stead of normal identifiers. #alwaysplua will turn any variable that plua supports into a plua. This can be handy for debugging or release versions of the code... Do you need more performance, or more error checking... that's a bit of the deal.

The #alwaysplua directive ONLY affects the script in which it is used. External scripts can have their own setups.

## #localplua

On global variables or variables declared in the ground scope the performance winnings can be minimal, yet the chance something goes wrong with those variables in the sense of type mismatches (the idea behind TypeScript over JavaScript for example) and other things is significantly bigger. Inside small functions, and especially scopes inside those, performance loss can be an issue, and error checking only be needed occasionally. That is where localplua can be an option. Like alwaysplua the parameters "ON" and "OFF" are taken

## #region and #endregion

All Neil does with those is checking if each #region is properly closed with #endregion and throw an error if that is not the case. #region is only meant for very sophisticated IDE programs which can open and collapse code, and use the regions as pinpoints to do so. The system a bit similar to the #region/#endregion system in C#. It's only meant to keep your code well-organized.

## #pluaprefix

Will prefix all plua variables. This can be a nice way to prevent any conflicts with Lua's own system variables. 

## #pure

Can be used to inline pure Lua code into your Neil scripts! Use with care! [Click here for more details](https://github.com/NeilProject/Neil/wiki/The-%23pure-directive)

## #if, #elseif/#elif, #else, #endif/#fi, #define, #undef

See [Conditional Compiling](https://github.com/NeilProject/Neil/wiki/Conditional-compiling) for more information about these.