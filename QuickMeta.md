There are moments that the built in class system of Neil may not suffice to meet your needs, and also where just using the "setmetatable" command can also be a bit bothersome and produce ugly code.... That is where the "QuickMeta" keyword comes in....

The code below was used to test QuickMeta in QuickNeil

~~~
// Test for Quickmeta

QuickMeta QM

        index
                plua a = Lua.math.random(1,40)
                return "A value for "..key.."! what could it be? "..a.." maybe?"
        end

        newindex
                print("I was to define value '"..tostring(value).."' of type "..type(value).." to "..key)
        end

        len
                return math.random(1,100)
        end

end


Init
        defer Print("End of test\n\n")
        QM.Test1 = "Test1"
        QM.Test2 = 123
        QM.Test3 = true
        Print(QM.Test1)
        Print(QM.Test2)
        Print(QM.Test3)
        Print(#QM)

End
~~~

So technically you set up the same event names as you would in real lua code without the two underscores (all meta events start with that, so that was easy to add). A full explanation on them can be found [in the Lua Manual](http://lua-users.org/wiki/MetatableEvents).

All supported events have "self" for the first parameter. "index" and "newindex" have "key" as second parameter and new newindex has "value" as third. 
The "call" event has "self" for the first parameter and "..." (for which Neil uses the keyword "Infinity") for all the other parameters.

All supported events in the "Mathematic Operators", "Bitwise Operators" and "Equivalence Comparison Operators" have "self" as first and "other" as second parameter.

All parameters are declared as "plua" so completely manipulable as Lua allows that. 

Please note that QuickMeta may never be a full replacement for all your metatable needs, but when it comes to quick setups (as the name of this feature implies) it can take away a lot of trouble.